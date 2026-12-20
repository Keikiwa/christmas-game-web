# christmas-game-web
这一枝还有位置 · A Bough for Two | Godot 网页版发布包

在[圣诞贺卡](https://sherlockyzz.github.io/christmas-wishes/)中打开来信，点击「游戏」。电脑使用方向键移动、空格跳跃、E 互动；手机横屏使用触摸按键。

完整的静态网站包见 [Releases](https://github.com/Keikiwa/christmas-game-web/releases)。下载 ZIP、解压后使用静态 HTTP 服务打开 `index.html`，需要支持 WebGL 2 和 DecompressionStream 的浏览器。

从 v1.1.0 起，仓库内的 `.bin` 为游戏引擎和游戏资源的压缩分片，用于主线路加载缓慢时的备用下载。文件名是内容的 SHA-256；浏览器验证通过后才解压、加载并缓存。Godot 和字体许可见 `licenses.txt`。
