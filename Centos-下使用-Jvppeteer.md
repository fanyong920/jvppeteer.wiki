#### Chromium下载

```java
 BrowserFetcher.downloadIfNotExist(null);
```

> 也可以指定版本，  BrowserFetcher.downloadIfNotExist("768783")
>
> 所有的平台（Win,Win_x64,Mac,Linux_x64）的所有 Chromium 版本可以在 https://npm.taobao.org/mirrors/chromium-browser-snapshots 查看

#### 依赖安装（必须）

当出现 `error while loading shared libraries:xx.so.0: cannot open shared object file: No such file or directory` 错误时，说明缺少依赖，一般来说，执行以下命令可以解决。
debian
```linux
  apt install -y ca-certificates fonts-liberation libasound2 libatk-bridge2.0-0 libatk1.0-0 libc6 libcairo2 libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgbm1 libgcc1 libglib2.0-0 libgtk-3-0 libnspr4 libnss3 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxss1 libxtst6 lsb-release wget xdg-utils
```
centos
```linux
  yum install -y alsa-lib.x86_64 atk.x86_64 cups-libs.x86_64 gtk3.x86_64 ipa-gothic-fonts libXcomposite.x86_64 libXcursor.x86_64 libXdamage.x86_64 libXext.x86_64 libXi.x86_64 libXrandr.x86_64 libXScrnSaver.x86_64 libXtst.x86_64 pango.x86_64 xorg-x11-fonts-100dpi xorg-x11-fonts-75dpi xorg-x11-fonts-cyrillic xorg-x11-fonts-misc xorg-x11-fonts-Type1 xorg-x11-utils
```
linux 上截图 或者 PDF 出现乱码时，说明缺少字体，一般来说，执行以下命令可以解决,有可能需要重启。

```linux
yum install ipa-gothic-fonts xorg-x11-fonts-100dpi xorg-x11-fonts-75dpi xorg-x11-utils xorg-x11-fonts-cyrillic xorg-x11-fonts-Type1 xorg-x11-fonts-misc -y
```