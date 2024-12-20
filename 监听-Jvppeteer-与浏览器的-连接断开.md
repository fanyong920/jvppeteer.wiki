#  监听 Jvppeteer 与浏览器的 连接断开
```java
 browser.on(BrowserEvents.Disconnected, target -> System.out.println("disconnected: "));
```

如果不是主动断开，那么监听到浏览器断开，可以做一些事情。

调用 Browser.disconnect() 或 Browser.close() 会主动断开。