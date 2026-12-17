# 第三方组件声明 · Third-Party Notices

Minteus 本身是专有软件（Copyright (c) 2026 YUSUHAO，保留所有权利），见 [LICENSE](LICENSE)。下面这些第三方组件按各自的许可提供；它们的许可赋予你的权利优先于 Minteus 许可协议里的限制。

Minteus itself is proprietary software; see [LICENSE](LICENSE). The third-party components below are provided under their own licences.

## 主要组件 · Main components

| 组件 | 版本 | 许可 | 用途 |
|---|---|---|---|
| [Electron](https://github.com/electron/electron) | 33.4.11 | MIT | 桌面程序外壳。Chromium 及其依赖的许可全文随程序附带（程序文件夹里的 `LICENSE.electron.txt` 和 `LICENSES.chromium.html`） |
| [Mint Camera](https://github.com/webcamoid/akvirtualcamera)（akvirtualcamera 9.1.3 修改版） | 9.1.3-mint.3 | GPL-3.0-or-later | 虚拟摄像头组件 `mint-camera-setup.exe`。Copyright (C) Gonzalo Exequiel Pedone。改动说明见安装目录的 `NOTICE.txt`，完整对应源代码 `mint-camera-9.1.3-mint.3-source.zip` 随每个发行版本发布 |
| [MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe) | 1.1.1 | Apache-2.0 | 免费模式的人脸检测和人脸关键点（含 `face_landmarker.task`、`face_detector.tflite` 模型和 wasm 运行库） |
| [React](https://github.com/facebook/react) | 18.3.1 | MIT | 界面 |
| [Express](https://github.com/expressjs/express) | 4.22.3 | MIT | 只给本程序窗口用的本机后端 |
| [node-qrcode](https://github.com/soldair/node-qrcode) | 1.5.4 | MIT | 手机当摄像头的配对二维码 |
| [selfsigned](https://github.com/jfromaniello/selfsigned) | 5.5.0 | MIT | 手机当摄像头的局域网 HTTPS 证书 |
| 云端换脸服务 Web SDK | 1.1.5 | MIT | 实时换脸的连接和画面传输；它再用到下表里的 Agora、TRTC、火山引擎 RTC 和腾讯云 COS 的 Web SDK |

## 全部打包进程序的 npm 依赖 · All bundled npm packages

由打包清单自动列出，许可以各包 `package.json` 里声明的为准。Generated from the production dependency tree; licences as declared in each package.

| 包 | 版本 | 许可 |
|---|---|---|
| [@agora-js/media](https://github.com/AgoraIO/agora-rtc-web) | 4.24.8 | MIT |
| [@agora-js/protocol](https://github.com/AgoraIO/agora-rtc-web) | 4.24.8 | MIT |
| [@agora-js/report](https://github.com/AgoraIO/agora-rtc-web) | 4.24.8 | MIT |
| [@agora-js/shared](https://github.com/AgoraIO/agora-rtc-web) | 4.24.8 | MIT |
| [@bufbuild/protobuf](https://github.com/bufbuild/protobuf-es) | 2.10.1 | (Apache-2.0 AND BSD-3-Clause) |
| [@mediapipe/tasks-vision](http://mediapipe.dev) | 1.1.1 | Apache-2.0 |
| [@noble/hashes](https://github.com/paulmillr/noble-hashes) | 1.8.0 | MIT |
| [@peculiar/asn1-cms](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-csr](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-ecc](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-pfx](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-pkcs8](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-pkcs9](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-rsa](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-schema](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-x509](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/asn1-x509-attr](https://github.com/PeculiarVentures/asn1-schema) | 2.11.1 | MIT |
| [@peculiar/utils](https://github.com/PeculiarVentures/pvtsutils) | 2.0.3 | MIT |
| [@peculiar/x509](https://github.com/PeculiarVentures/x509) | 1.14.3 | MIT |
| [@types/pako](https://github.com/DefinitelyTyped/DefinitelyTyped) | 2.0.4 | MIT |
| @volcengine/rtc | 4.69.3 | BSD-3-Clause |
| [accepts](https://github.com/jshttp/accepts) | 1.3.8 | MIT |
| [agent-base](https://github.com/TooTallNate/node-agent-base) | 6.0.2 | MIT |
| agora-extension-beauty-effect | 1.1.1 | 未声明 |
| [agora-rtc-sdk-ng](https://github.com/AgoraIO/agora-rtc-web) | 4.24.8 | MIT |
| agora-rte-extension | 1.2.4 | ISC |
| [agora-rte-extension-ng](https://github.com/AgoraIO/agora-rtc-web) | 1.0.3 | MIT |
| [ansi-regex](https://github.com/chalk/ansi-regex) | 5.0.1 | MIT |
| [ansi-styles](https://github.com/chalk/ansi-styles) | 4.3.0 | MIT |
| [array-flatten](https://github.com/blakeembrey/array-flatten) | 1.1.1 | MIT |
| [asn1js](https://github.com/PeculiarVentures/ASN1.js) | 3.1.0 | BSD-3-Clause |
| [asynckit](https://github.com/alexindigo/asynckit) | 0.4.0 | MIT |
| [axios](https://github.com/axios/axios) | 1.21.0 | MIT |
| [body-parser](https://github.com/expressjs/body-parser) | 1.20.9 | MIT |
| [bytes](https://github.com/visionmedia/bytes.js) | 3.1.2 | MIT |
| [bytestreamjs](https://github.com/PeculiarVentures/ByteStream.js) | 2.0.1 | BSD-3-Clause |
| [call-bind-apply-helpers](https://github.com/ljharb/call-bind-apply-helpers) | 1.0.2 | MIT |
| [call-bound](https://github.com/ljharb/call-bound) | 1.0.4 | MIT |
| [camelcase](https://github.com/sindresorhus/camelcase) | 5.3.1 | MIT |
| [cliui](http://github.com/yargs/cliui) | 6.0.0 | ISC |
| [color-convert](https://github.com/Qix-/color-convert) | 2.0.1 | MIT |
| [color-name](git@github.com:colorjs/color-name) | 1.1.4 | MIT |
| [combined-stream](https://github.com/felixge/node-combined-stream) | 1.0.8 | MIT |
| [content-disposition](https://github.com/jshttp/content-disposition) | 0.5.4 | MIT |
| [content-type](https://github.com/jshttp/content-type) | 1.0.5 | MIT |
| [cookie](https://github.com/jshttp/cookie) | 0.7.1 | MIT |
| [cookie-signature](https://github.com/visionmedia/node-cookie-signature) | 1.0.6 | MIT |
| [cos-js-sdk-v5](https://github.com/tencentyun/cos-js-sdk-v5) | 1.10.1 | ISC |
| [debug](https://github.com/debug-js/debug) | 4.4.3 | MIT |
| [debug](https://github.com/debug-js/debug) | 4.4.3 | MIT |
| [debug](https://github.com/visionmedia/debug) | 2.6.9 | MIT |
| [decamelize](https://github.com/sindresorhus/decamelize) | 1.2.0 | MIT |
| [delayed-stream](https://github.com/felixge/node-delayed-stream) | 1.0.0 | MIT |
| [depd](https://github.com/dougwilson/nodejs-depd) | 2.0.0 | MIT |
| [destroy](https://github.com/stream-utils/destroy) | 1.2.0 | MIT |
| [dijkstrajs](https://github.com/tcort/dijkstrajs) | 1.0.3 | MIT |
| [dunder-proto](https://github.com/es-shims/dunder-proto) | 1.0.1 | MIT |
| [ee-first](https://github.com/jonathanong/ee-first) | 1.1.1 | MIT |
| [emoji-regex](https://github.com/mathiasbynens/emoji-regex) | 8.0.0 | MIT |
| [encodeurl](https://github.com/pillarjs/encodeurl) | 2.0.1 | MIT |
| [encodeurl](https://github.com/pillarjs/encodeurl) | 1.0.2 | MIT |
| [es-define-property](https://github.com/ljharb/es-define-property) | 1.0.1 | MIT |
| [es-errors](https://github.com/ljharb/es-errors) | 1.3.0 | MIT |
| [es-object-atoms](https://github.com/ljharb/es-object-atoms) | 1.1.2 | MIT |
| [es-set-tostringtag](https://github.com/es-shims/es-set-tostringtag) | 2.1.0 | MIT |
| [escape-html](https://github.com/component/escape-html) | 1.0.3 | MIT |
| [etag](https://github.com/jshttp/etag) | 1.8.1 | MIT |
| [eventemitter3](https://github.com/primus/eventemitter3) | 4.0.7 | MIT |
| [express](https://github.com/expressjs/express) | 4.22.3 | MIT |
| [fast-xml-parser](https://github.com/NaturalIntelligence/fast-xml-parser) | 4.5.0 | MIT |
| [fetch-blob](https://github.com/node-fetch/fetch-blob) | 3.2.0 | MIT |
| [finalhandler](https://github.com/pillarjs/finalhandler) | 1.3.1 | MIT |
| [find-up](https://github.com/sindresorhus/find-up) | 4.1.0 | MIT |
| [follow-redirects](ssh://git@github.com/follow-redirects/follow-redirects) | 1.16.2 | MIT |
| [form-data](https://github.com/form-data/form-data) | 4.0.6 | MIT |
| [formdata-polyfill](https://jimmywarting@github.com/jimmywarting/FormData) | 4.0.10 | MIT |
| [forwarded](https://github.com/jshttp/forwarded) | 0.2.0 | MIT |
| [fresh](https://github.com/jshttp/fresh) | 0.5.2 | MIT |
| [function-bind](https://github.com/Raynos/function-bind) | 1.1.2 | MIT |
| [get-caller-file](https://github.com/stefanpenner/get-caller-file) | 2.0.5 | ISC |
| [get-intrinsic](https://github.com/ljharb/get-intrinsic) | 1.3.0 | MIT |
| [get-proto](https://github.com/ljharb/get-proto) | 1.0.1 | MIT |
| [gopd](https://github.com/ljharb/gopd) | 1.2.0 | MIT |
| [has-symbols](https://github.com/inspect-js/has-symbols) | 1.1.0 | MIT |
| [has-tostringtag](https://github.com/inspect-js/has-tostringtag) | 1.0.2 | MIT |
| [hasown](https://github.com/inspect-js/hasOwn) | 2.0.4 | MIT |
| [http-errors](https://github.com/jshttp/http-errors) | 2.0.0、2.0.1 | MIT |
| [https-proxy-agent](https://github.com/TooTallNate/node-https-proxy-agent) | 5.0.1 | MIT |
| [iconv-lite](https://github.com/ashtuchkin/iconv-lite) | 0.4.24 | MIT |
| [inherits](https://github.com/isaacs/inherits) | 2.0.4 | ISC |
| [ipaddr.js](https://github.com/whitequark/ipaddr.js) | 1.9.1 | MIT |
| [is-fullwidth-code-point](https://github.com/sindresorhus/is-fullwidth-code-point) | 3.0.0 | MIT |
| [js-tokens](https://github.com/lydell/js-tokens) | 4.0.0 | MIT |
| [locate-path](https://github.com/sindresorhus/locate-path) | 5.0.0 | MIT |
| [loose-envify](https://github.com/zertosh/loose-envify) | 1.4.0 | MIT |
| [math-intrinsics](https://github.com/es-shims/math-intrinsics) | 1.1.0 | MIT |
| [media-typer](https://github.com/jshttp/media-typer) | 0.3.0 | MIT |
| [merge-descriptors](https://github.com/sindresorhus/merge-descriptors) | 1.0.3 | MIT |
| [methods](https://github.com/jshttp/methods) | 1.1.2 | MIT |
| [mime](https://github.com/broofa/node-mime) | 1.6.0 | MIT |
| [mime-db](https://github.com/jshttp/mime-db) | 1.52.0 | MIT |
| [mime-types](https://github.com/jshttp/mime-types) | 2.1.35 | MIT |
| [ms](https://github.com/vercel/ms) | 2.1.3 | MIT |
| [ms](https://github.com/vercel/ms) | 2.1.3 | MIT |
| [ms](https://github.com/zeit/ms) | 2.0.0 | MIT |
| [ms](https://github.com/vercel/ms) | 2.1.3 | MIT |
| [negotiator](https://github.com/jshttp/negotiator) | 0.6.3 | MIT |
| [node-domexception](https://github.com/jimmywarting/node-domexception) | 1.0.0 | MIT |
| [object-inspect](https://github.com/inspect-js/object-inspect) | 1.14.0 | MIT |
| [on-finished](https://github.com/jshttp/on-finished) | 2.4.1 | MIT |
| [p-limit](https://github.com/sindresorhus/p-limit) | 2.3.0 | MIT |
| [p-locate](https://github.com/sindresorhus/p-locate) | 4.1.0 | MIT |
| [p-try](https://github.com/sindresorhus/p-try) | 2.2.0 | MIT |
| [pako](https://github.com/nodeca/pako) | 2.2.0 | (MIT AND Zlib) |
| [parseurl](https://github.com/pillarjs/parseurl) | 1.3.3 | MIT |
| [path-exists](https://github.com/sindresorhus/path-exists) | 4.0.0 | MIT |
| [path-to-regexp](https://github.com/pillarjs/path-to-regexp) | 0.1.13 | MIT |
| [pkijs](https://github.com/PeculiarVentures/PKI.js) | 3.4.3 | BSD-3-Clause |
| [pngjs](https://github.com/lukeapage/pngjs) | 5.0.0 | MIT |
| [proxy-addr](https://github.com/jshttp/proxy-addr) | 2.0.8 | MIT |
| [proxy-from-env](https://github.com/Rob--W/proxy-from-env) | 2.1.0 | MIT |
| [pvtsutils](https://github.com/PeculiarVentures/pvtsutils) | 1.3.6 | MIT |
| [pvutils](https://github.com/PeculiarVentures/pvutils) | 1.2.0 | MIT |
| [qrcode](https://github.com/soldair/node-qrcode) | 1.5.4 | MIT |
| [qs](https://github.com/ljharb/qs) | 6.16.3 | BSD-3-Clause |
| [range-parser](https://github.com/jshttp/range-parser) | 1.2.1 | MIT |
| [raw-body](https://github.com/stream-utils/raw-body) | 2.5.3 | MIT |
| [react](https://github.com/facebook/react) | 18.3.1 | MIT |
| [react-dom](https://github.com/facebook/react) | 18.3.1 | MIT |
| [reflect-metadata](https://github.com/rbuckton/reflect-metadata) | 0.2.2 | Apache-2.0 |
| [require-directory](https://github.com/troygoode/node-require-directory) | 2.1.1 | MIT |
| [require-main-filename](ssh://git@github.com/yargs/require-main-filename) | 2.0.0 | ISC |
| [safe-buffer](https://github.com/feross/safe-buffer) | 5.2.1 | MIT |
| [safer-buffer](https://github.com/ChALkeR/safer-buffer) | 2.1.2 | MIT |
| [scheduler](https://github.com/facebook/react) | 0.23.2 | MIT |
| [sdp](https://github.com/fippo/sdp) | 3.2.2 | MIT |
| [selfsigned](https://github.com/jfromaniello/selfsigned) | 5.5.0 | MIT |
| [send](https://github.com/pillarjs/send) | 0.19.0 | MIT |
| [serve-static](https://github.com/expressjs/serve-static) | 1.16.2 | MIT |
| [set-blocking](https://github.com/yargs/set-blocking) | 2.0.0 | ISC |
| [setprototypeof](https://github.com/wesleytodd/setprototypeof) | 1.2.0 | ISC |
| [side-channel](https://github.com/ljharb/side-channel) | 1.1.1 | MIT |
| [side-channel-list](https://github.com/ljharb/side-channel-list) | 1.0.1 | MIT |
| [side-channel-map](https://github.com/ljharb/side-channel-map) | 1.0.1 | MIT |
| [side-channel-weakmap](https://github.com/ljharb/side-channel-weakmap) | 1.0.2 | MIT |
| [statuses](https://github.com/jshttp/statuses) | 2.0.1、2.0.2 | MIT |
| [string-width](https://github.com/sindresorhus/string-width) | 4.2.3 | MIT |
| [strip-ansi](https://github.com/chalk/strip-ansi) | 6.0.1 | MIT |
| [strnum](https://github.com/NaturalIntelligence/strnum) | 1.1.2 | MIT |
| [toidentifier](https://github.com/component/toidentifier) | 1.0.1 | MIT |
| [trtc-sdk-v5](git@github.com:LiteAVSDK/TRTC_Web) | 5.20.2 | ISC |
| [tslib](https://github.com/Microsoft/tslib) | 2.9.1 | 0BSD |
| [tslib](https://github.com/Microsoft/tslib) | 1.14.1 | 0BSD |
| [tsyringe](https://github.com/Microsoft/tsyringe) | 4.10.0 | MIT |
| [type-is](https://github.com/jshttp/type-is) | 1.6.18 | MIT |
| [ua-parser-js](https://github.com/faisalman/ua-parser-js) | 0.7.41 | MIT |
| [unpipe](https://github.com/stream-utils/unpipe) | 1.0.0 | MIT |
| [utils-merge](https://github.com/jaredhanson/utils-merge) | 1.0.1 | MIT |
| [vary](https://github.com/jshttp/vary) | 1.1.2 | MIT |
| [web-streams-polyfill](https://github.com/MattiasBuelens/web-streams-polyfill) | 3.3.3 | MIT |
| [webrtc-adapter](https://github.com/webrtchacks/adapter) | 8.2.0 | BSD-3-Clause |
| [webrtc-adapter](https://github.com/webrtchacks/adapter) | 9.0.6 | BSD-3-Clause |
| [which-module](https://github.com/nexdrew/which-module) | 2.0.1 | ISC |
| [wrap-ansi](https://github.com/chalk/wrap-ansi) | 6.2.0 | MIT |
| [y18n](git@github.com:yargs/y18n) | 4.0.3 | ISC |
| [yargs](https://github.com/yargs/yargs) | 15.4.1 | MIT |
| [yargs-parser](https://github.com/yargs/yargs-parser) | 18.1.3 | ISC |
| 云端换脸服务 Web SDK | 1.1.5 | MIT |

`agora-extension-beauty-effect` 的 `package.json` 没有声明许可，按其发布方 Agora 的条款使用。

## 许可全文 · Licence texts

- MIT、ISC、BSD、Apache-2.0、0BSD、Zlib 的许可全文见各组件仓库（上表链接）。
- GPL-3.0 全文在 Mint Camera 安装目录的 `COPYING` 和源码包里。
