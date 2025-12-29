  Pipe连接需要有两个默认文件（v24.12.0的Node.js，browser-launch-pipe.js）作为桥接，将 Java 与 Chrome 连接起来。这两个文件默认复制到项目下的命名为 .pipe-resources-jvppeteer版本号 的文件夹下，假如jvppeteer的版本号是3.6.0，那存放这两个文件的文件夹名字为 .pipe-resources-3.6.0
# 一、手动配置.pipe-resources-xx文件夹
  如果你不想将上述两个文件存放在项目根目录下，可以自己配置。
```java
  System.setProperty(Constant.JVPPETEER_PIPE_LAUNCH_RESOURCE_DIR,"your path");
```
# 二、发生 Node.js x86 architecture is not supported,xxx错误，怎么办
  v24.12.0不支持32位的服务器，使用jdk8会把64位的电脑识别成32位，要么把jdk升级，要么自己下载 Node.js 压缩包，然后解压在.pipe-resources-xx文件下
# 三、使用Pipe连接，很难使用Puppeteer.Connect()方法