# 16 — Networking (Retrofit & OkHttp)

OkHttp + Retrofit is the de-facto networking stack on Android. OkHttp is a low-level HTTP client; Retrofit adds type-safe API declarations on top.

## The layers

```
Your code ──► Retrofit (interface → HTTP)
                   │
                   ▼
                OkHttp (HTTP/2, connection pool, cache, interceptors)
                   │
                   ▼
                 Sockets / TLS
```

## Retrofit — API as a Kotlin interface

```kotlin
interface UserApi {
    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: String): User

    @GET("users")
    suspend fun searchUsers(@Query("q") query: String): List<User>

    @POST("users")
    suspend fun createUser(@Body user: User): User

    @Multipart @POST("users/{id}/avatar")
    suspend fun uploadAvatar(
        @Path("id") id: String,
        @Part avatar: MultipartBody.Part,
    ): Response<Unit>
}
```

### Build a Retrofit instance

```kotlin
val okHttp = OkHttpClient.Builder()
    .addInterceptor(HttpLoggingInterceptor().apply { level = HttpLoggingInterceptor.Level.BODY })
    .addInterceptor(AuthInterceptor(tokenProvider))
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(10, TimeUnit.SECONDS)
    .cache(Cache(appContext.cacheDir, 10L * 1024 * 1024))
    .build()

val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .client(okHttp)
    .addConverterFactory(MoshiConverterFactory.create())
    .build()

val api: UserApi = retrofit.create()
```

> Create **one** `OkHttpClient` per app (connection pools, threads). Pass the same instance to multiple `Retrofit` builders when you have multiple APIs.

## Return types

Retrofit adapts the response type via **call adapters**:

- `suspend fun foo(): Foo` — coroutine-native (built-in).
- `suspend fun foo(): Response<Foo>` — get the HTTP envelope too.
- `Call<Foo>` — classic blocking/async callback.
- `Flow<Foo>` — with `@Streaming` or third-party adapters.
- `Deferred<Foo>` — with `CoroutineCallAdapterFactory` (optional).

## Converters

- **Moshi** — fast, Kotlin-friendly, built-in codegen via `kotlin-kapt`/KSP. **Recommended.**
- **Kotlinx Serialization** — multiplatform, all-Kotlin.
- **Gson** — older; quirks around Kotlin nullability.
- **Protobuf** — binary, schema-first.

Enable Kotlin nullability-aware parsing (Moshi):
```kotlin
val moshi = Moshi.Builder().add(KotlinJsonAdapterFactory()).build()
```

## OkHttp essentials

### Interceptors — pluggable middleware

```kotlin
class AuthInterceptor(private val tokens: TokenProvider) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer ${tokens.current()}")
            .build()
        return chain.proceed(request)
    }
}
```

#### Application vs Network interceptors — what's the difference?

OkHttp has two interceptor slots, and they sit at different points in the request pipeline:

```
                      ┌─────────────────────┐
  Your code  ◀──────▶ │ Application         │
                      │ interceptors        │  addInterceptor()
                      └──────────┬──────────┘
                                 │
                       ┌─────────▼─────────┐
                       │  Cache lookup     │   (may short-circuit here)
                       └─────────┬─────────┘
                                 │
                       ┌─────────▼─────────┐
                       │  Redirect /       │
                       │  retry logic      │
                       └─────────┬─────────┘
                                 │
                      ┌──────────▼──────────┐
                      │ Network             │
                      │ interceptors        │  addNetworkInterceptor()
                      └──────────┬──────────┘
                                 │
                            ▼ actual socket
```

**Application interceptors** (`addInterceptor`)
- Called **once** per logical call, regardless of retries or redirects.
- Invoked **even if the response comes from the cache** (never hits the network).
- See the original URL the app requested, before redirects.
- Can't see intermediate responses (e.g., a 302 redirect).
- **Use for**: adding auth headers, injecting app-wide headers, transforming requests/responses, stripping PII from logs.

**Network interceptors** (`addNetworkInterceptor`)
- Called **every time** the network is actually hit — once per retry, once per redirect hop.
- Skipped when the response is served from cache.
- See on-the-wire URLs and headers (including ones OkHttp adds: `Accept-Encoding: gzip`, `Connection: Keep-Alive`, etc.).
- **Use for**: inspecting raw network traffic, conditional header logic based on redirects, measuring network timing.

#### Interceptor order matters — a worked example

Interceptors form a chain; they run top-to-bottom on the request and bottom-to-top on the response. **Order changes behavior.**

```kotlin
OkHttpClient.Builder()
    .addInterceptor(LoggingInterceptor())    // 1st
    .addInterceptor(AuthInterceptor(tokens)) // 2nd
    .build()
```

- Request: `Logging → Auth → network`. Logging sees the request **without** the auth header (Auth hasn't added it yet).
- Response: `network → Auth → Logging`. Logging sees the response after Auth already processed it.

Flip the order:
```kotlin
.addInterceptor(AuthInterceptor(tokens))  // 1st
.addInterceptor(LoggingInterceptor())     // 2nd — now logs the authed request
```

Now Logging sees the outgoing request **with** the auth header. That's usually what you want during debugging.

**Rule of thumb**: put cross-cutting interceptors (auth, analytics, retry) **before** logging so logs reflect the actual wire request.

#### Skeletons for the common interceptors

```kotlin
class AuthInterceptor(private val tokens: TokenProvider) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val original = chain.request()
        if (original.header("Authorization") != null) return chain.proceed(original)

        val authed = original.newBuilder()
            .addHeader("Authorization", "Bearer ${tokens.current()}")
            .build()
        return chain.proceed(authed)
    }
}

class UserAgentInterceptor(private val userAgent: String) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response = chain.proceed(
        chain.request().newBuilder()
            .header("User-Agent", userAgent)
            .build()
    )
}

class TimingInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val start = System.nanoTime()
        val response = chain.proceed(chain.request())
        val tookMs = (System.nanoTime() - start) / 1_000_000
        Timber.d("${response.request.url} took ${tookMs}ms")
        return response
    }
}
```

**Logging at the network layer** is useful when you want to see redirect/retry traffic:
```kotlin
OkHttpClient.Builder()
    .addNetworkInterceptor(HttpLoggingInterceptor().apply {
        level = HttpLoggingInterceptor.Level.HEADERS  // body is rarely worth logging on network layer
    })
    .build()
```

### Further reading on OkHttp interceptors
- [OkHttp Interceptors — official docs](https://square.github.io/okhttp/features/interceptors/)
- [A deep dive into OkHttp interceptors (Abdellah Ibn El Azraq, Medium)](https://bbluecoder.medium.com/a-deep-dive-into-okhttp-interceptors-8fd8d79869ec)
- [OkHttp Logging and Order of Interceptors (Herman Cheung, Medium)](https://medium.com/@hkhcheung/okhttp-logging-and-order-of-interceptors-52e4faebfbb6)
- [Why use Network interceptors (Azfar Siddiqui, Medium)](https://medium.com/@azfarsiddiqui/why-use-network-interceptors-6927e448c90b)
- [OkHttp Interceptors in Android (Anna, Medium)](https://medium.com/@anna972606/okhttp-interceptor-in-android-cf63675482af)

### Token refresh — `Authenticator`

Do **not** try to refresh tokens inside an interceptor on every call. Use an `Authenticator`, which OkHttp invokes only on 401:
```kotlin
class TokenAuthenticator(private val service: RefreshService) : Authenticator {
    override fun authenticate(route: Route?, response: Response): Request? {
        val newToken = runBlocking { service.refresh() } ?: return null
        return response.request.newBuilder()
            .header("Authorization", "Bearer $newToken")
            .build()
    }
}
```

### Caching

```kotlin
OkHttpClient.Builder().cache(Cache(appContext.cacheDir, 10 * 1024 * 1024))
```
OkHttp obeys HTTP cache semantics (`Cache-Control`, `ETag`, `Last-Modified`). To force use the cache when offline:
```kotlin
.addInterceptor { chain ->
    val request = if (!isOnline()) {
        chain.request().newBuilder()
            .cacheControl(CacheControl.FORCE_CACHE)
            .build()
    } else chain.request()
    chain.proceed(request)
}
```

### Connection pooling & HTTP/2
OkHttp reuses connections and speaks HTTP/2 automatically when the server supports it. Prefer a **single shared client**.

## Error handling

```kotlin
sealed interface ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>
    data class Error(val code: Int, val message: String) : ApiResult<Nothing>
    data class Exception(val cause: Throwable) : ApiResult<Nothing>
}

suspend fun <T> safeApi(call: suspend () -> Response<T>): ApiResult<T> = try {
    val response = call()
    if (response.isSuccessful) ApiResult.Success(response.body()!!)
    else ApiResult.Error(response.code(), response.message())
} catch (io: IOException) {
    ApiResult.Exception(io)
} catch (http: HttpException) {
    ApiResult.Error(http.code(), http.message())
}
```

Key distinctions:
- **IOException** = network trouble (DNS, disconnect, timeout).
- **HTTPException** / non-2xx code = server said no.
- Never catch `CancellationException` here — rethrow, otherwise you break coroutine cancellation.

## Network security config

Don't hardcode `http://` in prod; since API 28 cleartext is disabled by default. Configure explicitly:

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors><certificates src="system"/></trust-anchors>
    </base-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">localhost</domain>
    </domain-config>
</network-security-config>
```

```xml
<application android:networkSecurityConfig="@xml/network_security_config" ...>
```

### Certificate pinning
```kotlin
val pinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .build()

OkHttpClient.Builder().certificatePinner(pinner).build()
```
**Plan for rotation** — pin at least two certs (current + backup).

## WebSockets (OkHttp)

```kotlin
val request = Request.Builder().url("wss://example.com/ws").build()
val webSocket = okHttp.newWebSocket(request, object : WebSocketListener() {
    override fun onMessage(webSocket: WebSocket, text: String) { /* ... */ }
})
webSocket.send("ping")
```

Common higher-level choices: **Scarlet** or **Ktor client** (multiplatform).

## Observability

- **`HttpLoggingInterceptor`** — dev-only; log body contents.
- **Chucker** (library) — in-app traffic inspector. Great during development.
- **Timber** + custom tree for redacting PII from logs.

## Offline-first pattern

Repository returns `Flow<Data>` from Room; a separate coroutine refreshes from the network and writes into Room. The UI only talks to the repository. See also Paging 3's `RemoteMediator`.

## Common pitfalls

- Creating a new `OkHttpClient` per request — drains connections + memory.
- Doing token refresh inside an interceptor — causes recursion and duplicate refreshes. Use `Authenticator`.
- Treating non-2xx as `IOException` — it's a successful HTTP exchange with a non-success status.
- Blocking the main thread by calling `.execute()` on a `Call`.
- Forgetting cleartext/HTTPS rules on API 28+.
- Retrying on POSTs without idempotency keys.
- Over-pinning → users can't connect after cert rotation; always include a backup pin.

## Interview questions

- What's the relationship between Retrofit and OkHttp?
- Difference between `addInterceptor` and `addNetworkInterceptor`.
- How do you implement token refresh correctly?
- Explain OkHttp's caching. What does `Cache-Control` do client-side?
- When would you pin certificates? What's the rotation risk?
- `IOException` vs `HttpException` in Retrofit — how do they differ?
- How would you build an offline-first repository?
- Why one `OkHttpClient` per app?

## Sources

- Retrofit documentation: https://square.github.io/retrofit/
- OkHttp documentation: https://square.github.io/okhttp/
- OkHttp interceptors: https://square.github.io/okhttp/features/interceptors/
- OkHttp caching: https://square.github.io/okhttp/features/caching/
- OkHttp HTTPS & pinning: https://square.github.io/okhttp/features/https/
- Network security config: https://developer.android.com/privacy-and-security/security-config
- Moshi: https://github.com/square/moshi
- Connect to the network (Android guide): https://developer.android.com/develop/connectivity/network-ops/connecting
