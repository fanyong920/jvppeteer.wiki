有时候，在 headless 模式下发生错误，无法排查，这时候 chrome 本身的错误日志或许就起作用了。下面的方式可以开启 chrome 的错误日志记录。

在启动参数上增加以下设置：
```java
     List<String> args = new ArrayList<>();
     //开启错误日志记录
     args.add("--enable-logging=stderr --v=2");
     //日志文件的位置
     args.add("-log-file=D:\\chrome_debug.log");
     launchOptions.setArgs(args);
```
更多的 chrome 日志记录信息请查看 [chrome-flags-for-tools](https://github.com/GoogleChrome/chrome-launcher/blob/main/docs/chrome-flags-for-tools.md)
