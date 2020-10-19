#### Chromium下载

```java
 BrowserFetcher.downloadIfNotExist(null);
```

> 也可以指定版本，  BrowserFetcher.downloadIfNotExist("768783")
>
> 所有的平台（Win,Win_x64,Mac,Linux_x64）的所有 Chromium 版本可以在 https://npm.taobao.org/mirrors/chromium-browser-snapshots 查看

#### 依赖安装（必须）

当出现 `error while loading shared libraries:xx.so.0: cannot open shared object file: No such file or directory` 错误时，说明缺少依赖，一般来说，执行以下命令可以解决。

```linux
yum install pango.x86_64 libXcomposite.x86_64 libXcursor.x86_64 libXdamage.x86_64 libXext.x86_64 libXi.x86_64 libXtst.x86_64 cups-libs.x86_64 libXScrnSaver.x86_64 libXrandr.x86_64 GConf2.x86_64 alsa-lib.x86_64 atk.x86_64 gtk3.x86_64 -y
```

linux 上截图 或者 PDF 出现乱码时，说明缺少字体，一般来说，执行以下命令可以解决,有可能需要重启。

```linux
yum install ipa-gothic-fonts xorg-x11-fonts-100dpi xorg-x11-fonts-75dpi xorg-x11-utils xorg-x11-fonts-cyrillic xorg-x11-fonts-Type1 xorg-x11-fonts-misc -y
```