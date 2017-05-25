HTTP客户端的工作就是发送请求、接受响应，但是这个看上去很简单的工作实际很复杂。

#### [请求(Requests)](http://square.github.io/okhttp/3.x/okhttp/okhttp3/Request.html)

每个HTTP请求都包含一个URL、一个方法描述（类似`GET` or `POST`）、一个请求头列表。请求还可能包含一个请求体(body):一个指定内容类型数据流。


#### [响应(Responses)](http://square.github.io/okhttp/3.x/okhttp/okhttp3/Response.html)

HTTP响应通过一个状态码(比如200表示成功，404表示请求资源不存在)用来响应HTTP请求，HTTP响应还包括响应头列表(headers)、响应体(body)

#### 重写请求

当你通过OkHttp发送一个HTTP请求时，你的描述可能非常简单，像:"用某些请求头向某个URL发送请求并获得数据"。为了正确高效的获取结果，OkHttp会在发送请求前对请求进行重写。

OkHttp可能会向请求头列表中增加一些缺失的,如`Content-Length`、`Transfer-Encoding`、`User-Agent`、`Host`、`Connection`和 `Content-Type`。如果没有设置`Accept-Encoding`头,OkHttp会给请求增加`Accept-Encoding`头以获得
压缩后的响应。如果之前发送的HTTP请求的响应中设置了Cookie，则OkHttp也会在请求头中增加`Cookie`头。

某些请求可能存在本缓存了的响应。当缓存的响应过期时，OkHttp会执行一个 _满足某些条件的GET_ 以获取比当前缓存的响应更新的缓存。更新缓存的触发条件是如果在请求头列表中设置了 `If-Modified-Since` 和 `If-None-Match` 

#### 重写响应

如果启用了压缩功能，OkHttp会丢弃响应头列表中的 `Content-Encoding` 和 `Content-Length` ，因为他们并不适用于解压缩后的响应体。

如果条件触发的GET响应成功，OkHttp会根据规范合并网络获取的响应和缓存中的响应。
If a conditional GET was successful, responses from the network and cache are merged as directed by the spec.

#### 贯彻到底的请求(这个还不知道咋翻译呢..Follow-up Requests)

如果你请求的URL已经更换了，对应url的web服务会返回一个类似 `302` 的状态码以指向新的URL。OkHttp自己会重定向一直到获取到最终的响应。


以下没看懂</br>
If the response issues an authorization challenge, OkHttp will ask the [`Authenticator`](http://square.github.io/okhttp/3.x/okhttp/okhttp3/Authenticator.html) (if one is configured) to satisfy the challenge. If the authenticator supplies a credential, the request is retried with that credential included.

#### 请求重试

有时连接会失败，如:连接池的中的对应连接过期并断开了，或者无法访问到服务了。当某个连接有效试OkHttp会通过其他途径(a different route是什么意思？路由么？后面看源码再修改)重试请求。</br>
Sometimes connections fail: either a pooled connection was stale and disconnected, or the webserver itself couldn’t be reached. OkHttp will retry the request with a different route if one is available.

#### [Calls](http://square.github.io/okhttp/3.x/okhttp/okhttp3/Call.html)

因为OkHttp会自动重写、重定向、追踪和重试，一个简单的请求可能会衍生出很多请求和响应。OkHttp使用 `Call` 这个模型以对应每个请求任务。通常来说请求和响应不会特别多，但你还是有必要知道在重定向URL或者在切换到备用IP时，你的代码会继续执行。(这段也有大把问题,Call到底是对应什么的？you failover to an alternate IP address是什么意思？)
With rewrites, redirects, follow-ups and retries, your simple request may yield many requests and responses. OkHttp uses `Call` to model the task of satisfying your request through however many intermediate requests and responses are necessary. Typically this isn’t many! But it’s comforting to know that your code will continue to work if your URLs are redirected or if you failover to an alternate IP address.

用两种方式执行Calls
Calls are executed in one of two ways:

* **同步执行:** 当前线程会被阻塞直到响应可读。
* **异步执行:** 将请求放入某个线程队列中，当请求可读时在另个线程中回调 [called back](http://square.github.io/okhttp/3.x/okhttp/okhttp3/Callback.html) 

在任何线程中都可以取消Calls。如果一个Call还没有完成
Calls can be canceled from any thread. This will fail the call if it hasn’t yet completed! Code that is writing the request body or reading the response body will suffer an `IOException` when its call is canceled.

#### Dispatch

For synchronous calls, you bring your own thread and are responsible for managing how many simultaneous requests you make. Too many simultaneous connections wastes resources; too few harms latency.

For asynchronous calls, [`Dispatcher`](http://square.github.io/okhttp/3.x/okhttp/okhttp3/Dispatcher.html) implements policy for maximum simultaneous requests. You can set maximums per-webserver (default is 5), and overall (default is 64).
