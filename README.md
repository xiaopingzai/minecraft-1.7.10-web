# Minecraft 1.7.10 网页版

Minecraft Java Edition 1.7.10 的非官方网页移植，提供 JavaScript 兼容版和 WebAssembly 加速版。

## 在线访问

- 网站首页：https://xiaopingzai.github.io/minecraft-1.7.10-web/
- WASM 版：https://xiaopingzai.github.io/minecraft-1.7.10-web/wasm/
- JS 版：https://xiaopingzai.github.io/minecraft-1.7.10-web/js/

推荐使用最新版 Chrome / Edge 并开启硬件加速。WASM 版需要浏览器支持 WebAssembly GC / JSPI；不支持时请使用 JS 版。

## 本地运行

```bash
python3 -m http.server 8080
```

然后打开 http://localhost:8080/ 。网站版需要通过 HTTP/HTTPS 访问，不要直接双击 `js/index.html` 或 `wasm/index.html`。

## 目录说明

- `index.html`：版本选择首页
- `js/`：JavaScript 版本，包含 `classes.js` 与 `assets.epk`
- `wasm/`：WebAssembly 版本，包含 `bootstrap.js` 与 `assets.epw`
- `lang/`：语言文件
- `_headers`、`.htaccess`、`web.config`：静态托管缓存与 MIME 配置

## 存档说明

世界和设置保存在浏览器 IndexedDB 中。清理站点数据、使用隐私窗口或更换域名前，请先备份存档。

## 版权说明

本项目基于 EaglercraftX / q13x 社区移植构建。Minecraft 及相关素材版权归 Mojang / Microsoft 所有；请仅在拥有合法使用权的前提下使用。
