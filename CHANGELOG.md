# Changelog

## [0.1.5](https://github.com/Reidevl/rn-lens/compare/v0.1.4...v0.1.5) (2026-12-14)


### Documentation

* explain which npm package to install ([8f42197](https://github.com/Reidevl/rn-lens/commit/8f42197f243b6a8f7d7a12b92a52c1a24b4c4451))
* explain which npm package to install ([b042560](https://github.com/Reidevl/rn-lens/commit/b042560437f82ae27ca6a3bb614aba48759ce448))
* say the app needs Attach and link the SDK README from the install guide ([4a5e264](https://github.com/Reidevl/rn-lens/commit/4a5e264201424a1f7d4befe443c9d92dae9d81a8))

## [0.1.4](https://github.com/Reidevl/rn-lens/compare/v0.1.3...v0.1.4) (2026-11-23)


### Bug Fixes

* accept --metro ports, strip console escape codes, update install docs ([0f2fa16](https://github.com/Reidevl/rn-lens/commit/0f2fa16fcb860bc03a1ec9fe1797458236bb0b03))
* **cli:** accept --metro host:port and bare ports ([980c020](https://github.com/Reidevl/rn-lens/commit/980c020dca331d89630c8e90056efea23b452071))
* **console:** strip charset escapes and exception text ([885374c](https://github.com/Reidevl/rn-lens/commit/885374c4df701a0f2417b4a7de84c8cb07b76efa))
* **console:** strip terminal escape codes from console text ([372e601](https://github.com/Reidevl/rn-lens/commit/372e601954a186865f1ba02b72d71d83a241b3d4))


### Documentation

* describe the published release in README and install guide ([eba1092](https://github.com/Reidevl/rn-lens/commit/eba10920d3bac907e33ce3ada2dc4d94a4c7ec88))

## [0.1.3](https://github.com/Reidevl/rn-lens/compare/v0.1.2...v0.1.3) (2026-11-20)


### Features

* decode JWTs in storage values and network headers ([6484279](https://github.com/Reidevl/rn-lens/commit/6484279bd5c890cae8357c6c77ecf9beac1f1245))


### Bug Fixes

* **jwt:** ignore time claims no date can hold; never show "expires in 0s" ([e61fa15](https://github.com/Reidevl/rn-lens/commit/e61fa1549d11d07a8b42b9bf5c5c3075308cdc81))
* **perf:** end the session cleanly when a heap snapshot barrier or profile stop loses the connection ([5afc8c7](https://github.com/Reidevl/rn-lens/commit/5afc8c75fc8861ca04a5bbc226f030d153b484c0))
* **perf:** report a dropped connection during a recording as the session ending ([330c4d1](https://github.com/Reidevl/rn-lens/commit/330c4d17f75fec80ac59c75701f224e706ae48a0))
* **perf:** report a dropped connection during a recording as the session ending ([e0338d6](https://github.com/Reidevl/rn-lens/commit/e0338d60b0ed5239540c8d22b2a60f592fa68b2f))
* **perf:** treat any heap snapshot barrier failure as the session ending ([190c88a](https://github.com/Reidevl/rn-lens/commit/190c88a4a28f2515d8b551619fd5f552c3bb8f2f))

## [0.1.2](https://github.com/Reidevl/rn-lens/compare/v0.1.1...v0.1.2) (2026-11-20)


### Features

* **console:** right-click menu to copy the selection or a message ([ba2ca3b](https://github.com/Reidevl/rn-lens/commit/ba2ca3b784d4407c7308482b8d2a4ff9ca041059))


### Bug Fixes

* **cdp:** count queue waiters so a resumed Barrier does not hide a stalled reader ([e76da06](https://github.com/Reidevl/rn-lens/commit/e76da0655d25511947cbc65fea3cc70a8be30dfe))
* **cdp:** do not end the connection when the reader stalls during a ping ([7da546b](https://github.com/Reidevl/rn-lens/commit/7da546b557d235559551394bb16dd04be818b0b5))
* **cdp:** do not end the connection when the reader stalls during a ping ([441c1b2](https://github.com/Reidevl/rn-lens/commit/441c1b2d2b14cc9c09cfc70d86cdc1eb237a54d8))
* **console:** allow selecting and copying console text ([7a65050](https://github.com/Reidevl/rn-lens/commit/7a65050d2bddd121dec482c640c43b511669462d))
* **console:** focus the copy menu even when every item is disabled ([1c2c5cc](https://github.com/Reidevl/rn-lens/commit/1c2c5cc959e6184a4f65b6975cbc86585f581df0))
* **console:** keep the copy menu open while logs stream; restore focus on close ([983031c](https://github.com/Reidevl/rn-lens/commit/983031c019c537aaa690884ae3c6916b075f2e29))
* **console:** select and copy console text, with a right-click Copy menu ([4a90829](https://github.com/Reidevl/rn-lens/commit/4a9082950a9f98d047aaf8ae72e9db1bb114e6b6))
* **perf:** explain when the app does not support screenshots ([77020a1](https://github.com/Reidevl/rn-lens/commit/77020a1a76de12231ce2cff6c2a124f47918a333))
* **perf:** explain when the app does not support screenshots ([929d435](https://github.com/Reidevl/rn-lens/commit/929d4359cff06065206352e17d2eced3061013bc))
* **sdk:** CLEAR also deletes SecureStore keys hidden after a delete ([4c2d914](https://github.com/Reidevl/rn-lens/commit/4c2d914869410fdeb09d84cf8cd01a7782fcd793))
* **sdk:** keep deleted SecureStore keys out of the snapshot ([f2b874d](https://github.com/Reidevl/rn-lens/commit/f2b874d2f572637533b2676944ebf84d17c5baa6))
* **sdk:** keep deleted SecureStore keys out of the snapshot ([dfb00bc](https://github.com/Reidevl/rn-lens/commit/dfb00bc8312b6de2d5198022bcd440a44aac11c7))
* **sdk:** show SecureStore keys again on Refresh ([cd359b5](https://github.com/Reidevl/rn-lens/commit/cd359b56157d1bb161874ee84379c9e991f62e45))


### Documentation

* **perf:** describe the perf errors as Service errors ([f7a6425](https://github.com/Reidevl/rn-lens/commit/f7a6425087a00885df5f2d521266464e8e88bf89))
* **storage:** rewrap the SecureStore paragraph ([a3bd051](https://github.com/Reidevl/rn-lens/commit/a3bd051675eacc12b8eacdfb530bcbc49bf4e864))

## [0.1.1](https://github.com/Reidevl/rn-lens/compare/v0.1.0...v0.1.1) (2026-11-19)


### Bug Fixes

* **release:** bump the SDK version constant and the Windows installer version ([6d74974](https://github.com/Reidevl/rn-lens/commit/6d7497428f078303c6f355d48530d7d1874f8746))
* **release:** bump the SDK version constant and the Windows installer version ([6af1089](https://github.com/Reidevl/rn-lens/commit/6af10898016755139a41180dd0fa0cad5f5f6135))
* **release:** bump the Windows manifest assembly version ([ca4c46a](https://github.com/Reidevl/rn-lens/commit/ca4c46a529ab6ac8129558b5ed055aa53c6cbe8a))
* **release:** install the Linux webview headers and put NSIS on the PATH ([b91e176](https://github.com/Reidevl/rn-lens/commit/b91e17677dc51467f4226fbdda403c9557670cec))
* **release:** install the Linux webview headers and put NSIS on the PATH ([21f6831](https://github.com/Reidevl/rn-lens/commit/21f6831d3c28f74f7b526ad7e8b626c4e4d3b800))


### Documentation

* **release:** trust both release workflows and test OIDC without the token ([384d7e7](https://github.com/Reidevl/rn-lens/commit/384d7e73ae6a189b3dc08b3edb34b81c85d7c9f3))

## 0.1.0 (2026-11-18)


### Features

* **app:** serve the SDK endpoint and feed the queries feature ([f7e1e8c](https://github.com/Reidevl/rn-lens/commit/f7e1e8cf465badc39ee1d2d449f14a73353234fd))
* **example:** expose the example app's storage and check edits end to end ([dfe50de](https://github.com/Reidevl/rn-lens/commit/dfe50de4aa65097aa239b4a1f5f1cbd9049c2618))
* **example:** stream the example app's queries to Lens through @rnlens/sdk ([68d033c](https://github.com/Reidevl/rn-lens/commit/68d033c66b01c8dbe5036ffea5588019c3e3e274))
* **example:** stream the example app's queries to Lens through @rnlens/sdk ([40ccf49](https://github.com/Reidevl/rn-lens/commit/40ccf494569a91a693e89607ff4f256d3769006d))
* **fastrefresh:** follow Metro hot reloads for the attached app ([56abdb5](https://github.com/Reidevl/rn-lens/commit/56abdb5eb0a0a4340fd56137ff5d939bdc560543))
* **fastrefresh:** follow Metro hot reloads for the attached app ([9b8354a](https://github.com/Reidevl/rn-lens/commit/9b8354ab86b186f7a0868e16d36f6b68e8ad65a4))
* **frontend:** add the Queries and Mutations panels ([7c927db](https://github.com/Reidevl/rn-lens/commit/7c927dbc086360b3e84fe1c1a16e82b871ba5a6d))
* **frontend:** add the Queries and Mutations panels ([82923a0](https://github.com/Reidevl/rn-lens/commit/82923a0d5d190e05f2f4a2c78150d0bbe8702938))
* **frontend:** copy queries, mutations and their JSON sections ([e85322c](https://github.com/Reidevl/rn-lens/commit/e85322cd296ac1645f38ac9475aa4ad46474237c))
* **frontend:** copy queries, mutations and their JSON sections ([bbcb3e0](https://github.com/Reidevl/rn-lens/commit/bbcb3e0bc729456f43e1186ba5ff9d0917a743a4))
* **frontend:** copy the response body from the request detail toolbar ([6d70d3f](https://github.com/Reidevl/rn-lens/commit/6d70d3f098aea72fcedcf84faa01ebdc5d080cfc))
* **frontend:** keep a panel's render error inside that panel ([0f990e9](https://github.com/Reidevl/rn-lens/commit/0f990e9f7a702e6d8436c089b1fdcd0b4902b1ae))
* **frontend:** MCP item in the status bar ([2d4e1c5](https://github.com/Reidevl/rn-lens/commit/2d4e1c59f5f958bc5a189f6cdbf84ddea999eed4))
* **frontend:** MCP item in the status bar ([e8c37cd](https://github.com/Reidevl/rn-lens/commit/e8c37cd58b6f4cc801643c0b5a30b987f4d3d26f))
* **frontend:** MCP panel with activity, connect, read-only and tools ([5200653](https://github.com/Reidevl/rn-lens/commit/5200653a31c7c39a92e4d8f647ca36d8e6894211))
* **frontend:** MCP panel with activity, connect, read-only and tools ([e41e800](https://github.com/Reidevl/rn-lens/commit/e41e800dda48b8b369d9bf3c2526ac1ee4829c2f))
* **frontend:** network data path, formatting and copy as cURL ([ef3a96b](https://github.com/Reidevl/rn-lens/commit/ef3a96b1c810e95031fa35f431dde3bc4cb51cdf))
* **frontend:** network data path, formatting and copy as cURL ([262c612](https://github.com/Reidevl/rn-lens/commit/262c612b19c49362ac036ad632946a5d0d9a6187))
* **frontend:** Network panel with request table, detail tabs and HAR export ([5114c69](https://github.com/Reidevl/rn-lens/commit/5114c69032238f39931563a0071507ad4a4a8508))
* **frontend:** Network panel with request table, detail tabs and HAR export ([c1c19aa](https://github.com/Reidevl/rn-lens/commit/c1c19aa220566eb8ddb7f0a91afe7c7f2922a85a))
* **frontend:** Plugins panel drawing the apps' declarative panels ([69cd271](https://github.com/Reidevl/rn-lens/commit/69cd27141576bedd66dc70285a30471cc9ecb18b))
* **frontend:** Plugins panel drawing the apps' declarative panels ([fa07654](https://github.com/Reidevl/rn-lens/commit/fa07654decd41150ecc8eb284a951de79ad0707a))
* **frontend:** storage data path and value views ([236af3d](https://github.com/Reidevl/rn-lens/commit/236af3dc07d19041c1f4bf8c87e0e3ba75d050fe))
* **frontend:** storage data path and value views ([b4889a9](https://github.com/Reidevl/rn-lens/commit/b4889a9278da69106f75173874d9ac8c82ab7a57))
* **frontend:** Storage panel to browse, edit, add, delete, export and import keys ([cbcd68b](https://github.com/Reidevl/rn-lens/commit/cbcd68b44272c4b06e0969b8278fe348605bac42))
* **frontend:** Storage panel to browse, edit, add, delete, export and import keys ([fd688d9](https://github.com/Reidevl/rn-lens/commit/fd688d91d9e9d6debda63c3b38c4911f0e8bb779))
* **m0:** foundation — repository, desktop shell, design system, CI ([#3](https://github.com/Reidevl/rn-lens/issues/3)) ([dc5f189](https://github.com/Reidevl/rn-lens/commit/dc5f189b9840d8e445d3f2d74dd37c30b8164b0b))
* **m1:** connect — discover, attach, metadata, reload, reconnect ([#8](https://github.com/Reidevl/rn-lens/issues/8)) ([c517561](https://github.com/Reidevl/rn-lens/commit/c517561e92e9a519fa9b1165784cda5a3cf2b806))
* **m2:** console — logs, errors, object trees, eval ([#21](https://github.com/Reidevl/rn-lens/issues/21)) ([76ecb3e](https://github.com/Reidevl/rn-lens/commit/76ecb3e2c1c34980cf0e7235c86c81b0148d6463))
* **m2:** integrate the reviewed console slices into main ([5474253](https://github.com/Reidevl/rn-lens/commit/5474253f7b9688b8ed7fc9d27d5b233b8f065f09))
* **mcp:** activity log, read-only switch and tool list ([778bb0b](https://github.com/Reidevl/rn-lens/commit/778bb0be4488845eaaf4329ef0d3b359eaac4531))
* **mcp:** activity log, read-only switch and tool list ([79d7afb](https://github.com/Reidevl/rn-lens/commit/79d7afbbbd1b64b80ffc8232e5aca634d1d49982))
* **mcp:** MCP server with tools for the attached app ([f05dbc7](https://github.com/Reidevl/rn-lens/commit/f05dbc717b3cc0ca3940e896c9da68990a5c1e07))
* **mcp:** MCP server with tools for the attached app ([9c908f2](https://github.com/Reidevl/rn-lens/commit/9c908f2dcea5151a6ab99a9da946484a15295284))
* **mcp:** serve MCP from Lens with --mcp-port and --mcp-token ([6122af7](https://github.com/Reidevl/rn-lens/commit/6122af7ac87d61de1e1aa9ae6dd7a7fd1a207fd6))
* **mcp:** serve MCP from Lens with --mcp-port and --mcp-token ([3215cf8](https://github.com/Reidevl/rn-lens/commit/3215cf892f1a89fdac280818f73a2c85c7099cd6))
* **network:** enable the Network domain and fetch bodies on demand ([7a1a3c3](https://github.com/Reidevl/rn-lens/commit/7a1a3c35a75b751035ca10b868b0bedf5967785b))
* **network:** enable the Network domain and fetch bodies on demand ([bca3f18](https://github.com/Reidevl/rn-lens/commit/bca3f18191f526981090a172ddc389ccfc523b58))
* **network:** export the captured requests as HAR 1.2 ([3aeb2d4](https://github.com/Reidevl/rn-lens/commit/3aeb2d40f4f71e6ab3c390553549eb1c45f9a8f7))
* **network:** export the captured requests as HAR 1.2 ([dfd9df4](https://github.com/Reidevl/rn-lens/commit/dfd9df413eb9cf146dc6f5c08f0f5bbb1916ba30))
* **network:** mirror CDP Network events in a versioned request store ([d557004](https://github.com/Reidevl/rn-lens/commit/d5570049a6bc0b5be878e3375bd4b6388ce1fd68))
* **network:** mirror CDP Network events in a versioned request store ([12ed7dc](https://github.com/Reidevl/rn-lens/commit/12ed7dc527ca3fcdedc84b8a916ddeb93738974f))
* **performance:** Performance panel and Fast Refresh status ([bc7e8ea](https://github.com/Reidevl/rn-lens/commit/bc7e8eaaca3e680cf116e1530723a61f4c4b1e96))
* **performance:** Performance panel and Fast Refresh status ([ca8df81](https://github.com/Reidevl/rn-lens/commit/ca8df814411381b1352f039b71427915018d0f00))
* **performance:** wire recordings and Fast Refresh into the desktop app ([93dc167](https://github.com/Reidevl/rn-lens/commit/93dc167ec896229940328a2c21fe425dc0943f3e))
* **performance:** wire recordings and Fast Refresh into the desktop app ([197d714](https://github.com/Reidevl/rn-lens/commit/197d7140a5d57d7c42db9d8c0fbbc36e07336d24))
* **perf:** screenshot, trace, CPU profile and heap snapshot service ([4bc67f3](https://github.com/Reidevl/rn-lens/commit/4bc67f337ace73c9e3bad70000eb37daf3232225))
* **perf:** screenshot, trace, CPU profile and heap snapshot service ([8173f80](https://github.com/Reidevl/rn-lens/commit/8173f80e8e95d9ce862e1c013719419c5eaab145))
* **plugins:** mirror the apps' plugin panels and forward actions ([f45da0e](https://github.com/Reidevl/rn-lens/commit/f45da0eabff84cf5c6cf8fbc9560196bd7808873))
* **plugins:** mirror the apps' plugin panels and forward actions ([b3e225a](https://github.com/Reidevl/rn-lens/commit/b3e225ab1a28f61e049bb6f88a1322747891bfe7))
* **protocol:** define the SDK protocol v1 as JSON Schema with two-sided conformance ([20ea458](https://github.com/Reidevl/rn-lens/commit/20ea458f6e16421e4d2e9c25efbed1dab475a045))
* **protocol:** define the SDK protocol v1 as JSON Schema with two-sided conformance ([5bf35c4](https://github.com/Reidevl/rn-lens/commit/5bf35c4825d35c94200824456f5cc5de9ad01f11))
* **protocol:** plugin panels for SDK protocol v1 (additive minor) ([def281e](https://github.com/Reidevl/rn-lens/commit/def281e54e89de1edcc5b3031948d9bc25522c1c))
* **protocol:** plugin panels for SDK protocol v1 (additive minor) ([3bc8c3a](https://github.com/Reidevl/rn-lens/commit/3bc8c3a35f9b8b47e6cf6c2992baa7d21424c1b0))
* **protocol:** storage messages for SDK protocol v1 (additive minor) ([12ea63d](https://github.com/Reidevl/rn-lens/commit/12ea63d8f884f09971ed6f51fe0aabc8a3dbc74c))
* **protocol:** storage messages for SDK protocol v1 (additive minor) ([05c7592](https://github.com/Reidevl/rn-lens/commit/05c7592886f85a05500b65dedf41324ac759c98b))
* **queries:** mirror TanStack Query caches per device and forward actions ([8040ace](https://github.com/Reidevl/rn-lens/commit/8040ace2a298c2c2c6cd120116ad64563a77c8ff))
* **queries:** mirror TanStack Query caches per device and forward actions ([e7907cf](https://github.com/Reidevl/rn-lens/commit/e7907cf586c53467219b2be2d9a9292740d9fdb9))
* **sdk:** add @rnlens/sdk, the in-app client for Lens ([5f29a55](https://github.com/Reidevl/rn-lens/commit/5f29a5585a205a8784dbba38b859695f614e58f6))
* **sdk:** add @rnlens/sdk, the in-app client for Lens ([4513c0e](https://github.com/Reidevl/rn-lens/commit/4513c0e655881777186df0f33bd2aa3f316809e7))
* **sdk:** declarative panels for Lens's Plugins panel ([60c7f23](https://github.com/Reidevl/rn-lens/commit/60c7f238f259207319e9e5f96f24004a638831ae))
* **sdk:** declarative panels for Lens's Plugins panel ([8431afb](https://github.com/Reidevl/rn-lens/commit/8431afbab73dc1f2886cac9a3d331aabbe234c3b))
* **sdk:** expose AsyncStorage, MMKV and SecureStore to Lens ([3e98525](https://github.com/Reidevl/rn-lens/commit/3e98525a846f822dbc0e0f69ff94a2f29b34a00c))
* **sdkws:** add the WebSocket server the SDK connects to ([36ed64b](https://github.com/Reidevl/rn-lens/commit/36ed64b4132aa6bd6b9ccd9c9a1c6feaacdad504))
* **sdkws:** add the WebSocket server the SDK connects to ([6b508fb](https://github.com/Reidevl/rn-lens/commit/6b508fb64c8818495287d633583a004c36117815))
* **serve:** run Lens in the browser from the server build ([d0dcf9c](https://github.com/Reidevl/rn-lens/commit/d0dcf9c2ade63b6f3d305e7aabc1c80a7899e9b3))
* **serve:** run Lens in the browser from the server build ([f7dc384](https://github.com/Reidevl/rn-lens/commit/f7dc384a6d45baf3cd56768aef9d3a6bc51ea835))
* **storage:** mirror the app's stores per device and forward reads and writes ([a7540ec](https://github.com/Reidevl/rn-lens/commit/a7540ec33f06c5d4ff3d9568573ea65d22a86756))
* **storage:** mirror the app's stores per device and forward reads and writes ([43525bb](https://github.com/Reidevl/rn-lens/commit/43525bba71a2c36463e89516e0f437731ef28e1c))
* **wailsui:** expose SDK devices, queries, mutations and actions to the frontend ([8c69bf9](https://github.com/Reidevl/rn-lens/commit/8c69bf93c17d97a67eafa3c0a185dd2c9acd2fe1))
* **wailsui:** expose SDK devices, queries, mutations and actions to the frontend ([812b1a0](https://github.com/Reidevl/rn-lens/commit/812b1a099c3fd4bcc349aa8bf707216cee233f38))
* **wailsui:** expose storage to the frontend with export and import ([e037798](https://github.com/Reidevl/rn-lens/commit/e0377985ff4a01edbf693f87fc7a665c318fe050))
* **wailsui:** expose storage to the frontend with export and import ([bb1ece6](https://github.com/Reidevl/rn-lens/commit/bb1ece64c1cdb716f553e8d5d094a1c5a69c8c6e))
* **wailsui:** expose the network capture to the frontend ([74375eb](https://github.com/Reidevl/rn-lens/commit/74375eb243bf712de490e26587d27191f712470a))
* **wailsui:** expose the network capture to the frontend ([93a73ee](https://github.com/Reidevl/rn-lens/commit/93a73ee8cbbf0363d128754a9515c9b4a741b74e))


### Bug Fixes

* bound sdkws Stop, map closed sends, honour -h after flags, guard action types ([24bb8b3](https://github.com/Reidevl/rn-lens/commit/24bb8b398062c1562e1e8e30d14e88772afd6101))
* **cdp,cli:** map closed-socket sends to ErrClosed and honour -h after flags ([17eb149](https://github.com/Reidevl/rn-lens/commit/17eb149fd5a22d05e97fccad784e050af2e8bfd9)), closes [#54](https://github.com/Reidevl/rn-lens/issues/54)
* **cdp:** keep calls flowing and detect half-open sockets in the transport ([9ddc9dc](https://github.com/Reidevl/rn-lens/commit/9ddc9dcd7d815531269c05424ecbbf33d642e675))
* **cdp:** keep calls flowing, detect half-open sockets and cover the CLI ([114fbf6](https://github.com/Reidevl/rn-lens/commit/114fbf63c6185e6018599a0d7a26f3dc59729153))
* **cdp:** skip keepalive probes while the read loop is parked on backpressure ([3f0532d](https://github.com/Reidevl/rn-lens/commit/3f0532d04f95312b2f583d2c356ee756f1764203))
* **frontend:** bind Clear store to its store and make the panel keyboard friendly ([e6e81a8](https://github.com/Reidevl/rn-lens/commit/e6e81a8e36586775bd41c21d22155f933c642c35))
* **frontend:** center panel empty states in the full panel height ([34d5965](https://github.com/Reidevl/rn-lens/commit/34d5965614b5ccfb47cbc26d34cb6d513225e558))
* **frontend:** confirm clipboard writes and ignore copies that settle after unmount ([fd765b1](https://github.com/Reidevl/rn-lens/commit/fd765b1d3ea89cf39ade28470d06219ec60c5465))
* **frontend:** console panel follow-ups from the slice review ([#41](https://github.com/Reidevl/rn-lens/issues/41)) ([0a73e59](https://github.com/Reidevl/rn-lens/commit/0a73e59ac43027dd5d15c56cbb071adc42aecf37))
* **frontend:** discard stale targets and session pulls that resolve out of order ([#35](https://github.com/Reidevl/rn-lens/issues/35)) ([a87279a](https://github.com/Reidevl/rn-lens/commit/a87279afaae74ef40278da6c0145edd4cde3cbd8))
* **frontend:** keep relative times ticking in the Queries and Mutations panels ([2e7093e](https://github.com/Reidevl/rn-lens/commit/2e7093ead79b204ee478a9c142a8b529dda2662d)), closes [#54](https://github.com/Reidevl/rn-lens/issues/54)
* **frontend:** keep rows that arrive mid-pull and quote the cURL method ([79a8073](https://github.com/Reidevl/rn-lens/commit/79a80731f678aeb3652e5e2fcdcc19fd6ec3431c))
* **frontend:** keyboard grid for requests, load errors and tabs in the detail pane ([c3a04c4](https://github.com/Reidevl/rn-lens/commit/c3a04c461776f8571ab4ec623be250443fabe457))
* **frontend:** network panel follow-ups from the M4 reviews ([59fc6df](https://github.com/Reidevl/rn-lens/commit/59fc6dffe413f6ee776b16ccf635816fadb005f6)), closes [#66](https://github.com/Reidevl/rn-lens/issues/66)
* **frontend:** never show another device's value and follow live changes ([33f61a7](https://github.com/Reidevl/rn-lens/commit/33f61a79a360540c685cd778471c3dabad618cd4))
* **frontend:** pull the chosen device's cache when the picker changes ([6f72470](https://github.com/Reidevl/rn-lens/commit/6f724708b41a295d5633394876e7526444267417))
* **frontend:** stop Storage writes from blanking the Lens window ([daac822](https://github.com/Reidevl/rn-lens/commit/daac822d737308e1eae65afe79793da73d134a02))
* **frontend:** stop Storage writes from blanking the Lens window ([05848db](https://github.com/Reidevl/rn-lens/commit/05848db5c6aa3d6239b6c65556be006ad2c7e6bb))
* **lint:** set tsconfigRootDir for every file the TypeScript parser reads ([d2b546b](https://github.com/Reidevl/rn-lens/commit/d2b546bfeb3a2aee2075afd84ced4f10e9462f05))
* **lint:** set tsconfigRootDir so editor ESLint parses both packages ([5f5a4b7](https://github.com/Reidevl/rn-lens/commit/5f5a4b7f81a2fd591f5b91703cf13094b262c952))
* **lint:** set tsconfigRootDir so editor ESLint parses both packages ([aeae820](https://github.com/Reidevl/rn-lens/commit/aeae820467385a34a88a5abad4da06ec9abe2964))
* **m3:** harden the SDK protocol path after the independent verification ([b2fb70e](https://github.com/Reidevl/rn-lens/commit/b2fb70ef62aedd73e726cc9a23ec3a07c542ee54))
* **m7:** review fixes for the release workflow, plugins and docs ([298facf](https://github.com/Reidevl/rn-lens/commit/298facfc4b7d60919da34ba77635e001321910a0))
* **m7:** verification fixes for browser mode, release and panels ([c9b7ba9](https://github.com/Reidevl/rn-lens/commit/c9b7ba9ff2b8193e927943dc09f0a1d762775dc0))
* **m7:** verification fixes for browser mode, release and panels ([54d3f60](https://github.com/Reidevl/rn-lens/commit/54d3f60a89e47c019b461e4f6c3a3b9e9b4f41dd))
* **mcp:** keep the read-only switch knob inside its track ([27df274](https://github.com/Reidevl/rn-lens/commit/27df27446c996609e906a66111652fc95b219f8c))
* **mcp:** keep the read-only switch knob inside its track ([dceab56](https://github.com/Reidevl/rn-lens/commit/dceab56ce703b88db6120add5c7d0eb36c187943))
* **mcp:** make the activity list scroll inside the MCP panel ([e9716e0](https://github.com/Reidevl/rn-lens/commit/e9716e0b30eb02af00e73ecb42d0cc55dcf7956d))
* **mcp:** make the activity list scroll inside the MCP panel ([eea7043](https://github.com/Reidevl/rn-lens/commit/eea7043aa12d129b3794f0cd6f0c2f0507c592ab))
* **mcp:** never default to another app on the same device ([f14ec37](https://github.com/Reidevl/rn-lens/commit/f14ec375639de4fd4ba6e61442bf237e58b13f28))
* **mcp:** pick the attached app's device, show device activity, drop null errors ([a1b07b5](https://github.com/Reidevl/rn-lens/commit/a1b07b5e8ca516d1e801b89e2c45754550e6261e))
* **mcp:** pick the attached app's device, show device activity, drop null errors ([90ae01e](https://github.com/Reidevl/rn-lens/commit/90ae01e8a0ba9f009e90a70e3e213396b20ed0c8))
* **mcp:** read the token from RNLENS_MCP_TOKEN, review fixes ([10565c0](https://github.com/Reidevl/rn-lens/commit/10565c0f265c74c3d578c6e40650185ae124aff4))
* **mcp:** review fixes for the MCP panel ([effb24f](https://github.com/Reidevl/rn-lens/commit/effb24ffa5a0ce0bcdbc65b8922ab1f04aff4881))
* **mcp:** verification fixes for console levels, hints and tokens ([5ae7c62](https://github.com/Reidevl/rn-lens/commit/5ae7c62f81175dc1b7319c771f3acc465b7489bc))
* **mcp:** verification fixes for console levels, hints and tokens ([cbfa7b8](https://github.com/Reidevl/rn-lens/commit/cbfa7b8e60294cb17f1e412ab35d122d19e8818e))
* **metro:** keep pages until three consecutive polls fail ([#34](https://github.com/Reidevl/rn-lens/issues/34)) ([bbd2130](https://github.com/Reidevl/rn-lens/commit/bbd213034cb130d0ec258885874c1214300e2766))
* **network:** bound HAR export bodies and cache fetched request bodies ([dc631a8](https://github.com/Reidevl/rn-lens/commit/dc631a87db89893a7f028bc38dad65651d2df391)), closes [#66](https://github.com/Reidevl/rn-lens/issues/66)
* **network:** follow-ups from the M4 reviews ([6ca96bb](https://github.com/Reidevl/rn-lens/commit/6ca96bb7c85d920bdfa2c600b220832502b2fab5))
* **network:** keep SVG previews as images and name the sort in the footer ([3f5c028](https://github.com/Reidevl/rn-lens/commit/3f5c028c26c81b64d0bc3fea05adb3afd1287657))
* **network:** readable bodies, newest requests first, sortable and contained table ([b328c15](https://github.com/Reidevl/rn-lens/commit/b328c15681e21929cfb1aff3ae8295b1e837d64c))
* **network:** readable bodies, newest requests first, sortable and contained table ([dd7cd60](https://github.com/Reidevl/rn-lens/commit/dd7cd60082ac5bceffd4acddad70ebc3da6132a7)), closes [#66](https://github.com/Reidevl/rn-lens/issues/66)
* **network:** refuse bodies across a re-attach and fail requests the session took down ([911f468](https://github.com/Reidevl/rn-lens/commit/911f4689f689902f60150bc58015479d44e94466))
* **network:** review follow-ups for the store, service, attach and HAR ([956af5f](https://github.com/Reidevl/rn-lens/commit/956af5fde56f793fa16ef18174e37ffed5b70fe1))
* **network:** show copy failures in the body tabs and stop canceled HAR exports ([e969bdf](https://github.com/Reidevl/rn-lens/commit/e969bdfd48ef49429019aee3e61c0e7214d02df4)), closes [#66](https://github.com/Reidevl/rn-lens/issues/66)
* **network:** verification fixes, end-to-end test and Expo notes ([bee73b0](https://github.com/Reidevl/rn-lens/commit/bee73b0587ba97e344aee7e21febad70c7330c30))
* **performance:** address the M6 review follow-ups ([4028ae2](https://github.com/Reidevl/rn-lens/commit/4028ae2d30668033489163b9c1e9f182af31c3c0))
* **performance:** address the M6 review follow-ups ([cdb2e2f](https://github.com/Reidevl/rn-lens/commit/cdb2e2f89a84bb723ffc260eea11576e3d6416be)), closes [#86](https://github.com/Reidevl/rn-lens/issues/86)
* **performance:** keep bundling errors and release recordings on detach ([6176f23](https://github.com/Reidevl/rn-lens/commit/6176f23e707a0c006fabdcca2423a769b6f3f7bd))
* **performance:** keep bundling errors and release recordings on detach ([26a2ecc](https://github.com/Reidevl/rn-lens/commit/26a2eccfd6952651c1c03bd160d27ff81443b24c))
* **protocol:** type JsonValue as any JSON value in the generated TypeScript ([a998a80](https://github.com/Reidevl/rn-lens/commit/a998a80a5e4c636a07ce553ddc61d501bdd6038b))
* **queries:** derive dataTruncated from the data on every apply ([3ccdf73](https://github.com/Reidevl/rn-lens/commit/3ccdf73e32b8f714d07174a3041e111fa82255a7))
* **queries:** order by freshest data within a label and cap mutation payloads ([471b113](https://github.com/Reidevl/rn-lens/commit/471b113140a2e81ed07c0bb4233acc2990af0811))
* **release:** bump only the marked version line in build/config.yml ([ee184c3](https://github.com/Reidevl/rn-lens/commit/ee184c37a20512452e422e21e14078c54449870f))
* **release:** bump only the marked version line in build/config.yml ([aa07983](https://github.com/Reidevl/rn-lens/commit/aa079836d3bae4b7b4c8d9dcecd9f724428ae830))
* **sdk,frontend:** cap mutations, skip oversized snapshots, settle on 4001, tick relative times ([290556e](https://github.com/Reidevl/rn-lens/commit/290556ecdf7d4a491fcb1b747dbe0f5ebb12a6e9))
* **sdk:** add the repository field npm provenance checks ([ee7701f](https://github.com/Reidevl/rn-lens/commit/ee7701f613a670ed4883971e35bf992d0f9ccb65))
* **sdk:** cap mutations, skip oversized snapshots, settle on hello timeouts ([cd9bbe5](https://github.com/Reidevl/rn-lens/commit/cd9bbe53d32356e3ccabff3e7c806a44df834216)), closes [#54](https://github.com/Reidevl/rn-lens/issues/54)
* **sdk:** delete MMKV keys with remove() on react-native-mmkv v4 ([dce29bf](https://github.com/Reidevl/rn-lens/commit/dce29bf9f389af96dfe15e84648f6b7d8052b7ad))
* **sdk:** keep optional requires literal so Metro can resolve them ([67bff9f](https://github.com/Reidevl/rn-lens/commit/67bff9fee1085ce902739a84bb1049b322e7223b))
* **sdk:** put the storage.result id on the envelope too ([4434f38](https://github.com/Reidevl/rn-lens/commit/4434f38d15caef251b71cc958d2b5a4b3e205988))
* **sdk:** read MMKV v4 values with their real type ([8ec609b](https://github.com/Reidevl/rn-lens/commit/8ec609bcfc973423bce04aa1b4aef48653c5ea4a))
* **sdk:** send null for cleared delta fields and align the devtools recipes ([d816b6b](https://github.com/Reidevl/rn-lens/commit/d816b6bf799603f70fb3ec17957ec13635ff686c)), closes [#40](https://github.com/Reidevl/rn-lens/issues/40)
* **sdk:** stop reconnecting on fatal close codes and cap the snapshot ([a432c0a](https://github.com/Reidevl/rn-lens/commit/a432c0acb26e6bc44c6945657405f4b2f18134f1))
* **sdk:** write MMKV bytes as an ArrayBuffer and keep snapshots under 8 MiB ([e5372b8](https://github.com/Reidevl/rn-lens/commit/e5372b8e41ba5c1f93aeb1410d5260ea0946d48c))
* **sdkws:** bound Stop by its context and order sessions by arrival ([a104f90](https://github.com/Reidevl/rn-lens/commit/a104f9049d1a8df7131003e13475584ae096e217)), closes [#54](https://github.com/Reidevl/rn-lens/issues/54)
* **sdkws:** close sessions concurrently on Stop ([1b36b0b](https://github.com/Reidevl/rn-lens/commit/1b36b0bd71c304964d9188e67733d2d09dd4fa7c))
* **sdkws:** list sessions in connection order and compare the token in constant time ([79be374](https://github.com/Reidevl/rn-lens/commit/79be374f20284ee4ea0a4bd2d385e2a44bd2cdcd))
* **sdkws:** tolerate unknown fields and close on invalid frames after the handshake ([23ffe65](https://github.com/Reidevl/rn-lens/commit/23ffe65f187d5f803b406c616e01d074ff655237))
* **sdkws:** wait for sessions on Stop and route frames by session ([1716608](https://github.com/Reidevl/rn-lens/commit/171660877414818bd92a822bf82535645311920e))
* **shell:** detect the macOS app from the Wails environment ([e4086e9](https://github.com/Reidevl/rn-lens/commit/e4086e9c35381e194005826f636c2e144ae7ed1c))
* **shell:** follow the macOS sidebar convention for the title bar ([0ee9702](https://github.com/Reidevl/rn-lens/commit/0ee970208a998bb6a13da4fe94241fc5f633c345))
* **shell:** keep the Lens name clear of the macOS window buttons ([bb658a6](https://github.com/Reidevl/rn-lens/commit/bb658a634eb04f34889339278334a91a01675bfc))
* **shell:** keep the Lens name clear of the macOS window buttons ([1d6bcc2](https://github.com/Reidevl/rn-lens/commit/1d6bcc223e4956eaf6209eda9f06eef5748ccd83))
* **storage:** device fixes, example app, docs and verification fixes ([7b8b343](https://github.com/Reidevl/rn-lens/commit/7b8b343140a75c3deb2505e6e7894bb9ded35686))
* **storage:** keep a refreshed store in its place and disarm Clear on switch ([cafe33c](https://github.com/Reidevl/rn-lens/commit/cafe33c3731c871a59a1a32efe0d0934ca7acaa5))
* **storage:** stop imports and exports when the device or store is gone ([4c4a5e2](https://github.com/Reidevl/rn-lens/commit/4c4a5e25a4300fffc1df011d3c5b9b1dc9e4cca1))
* **targets:** notify observers when a reconnecting session moves to a new page ([#33](https://github.com/Reidevl/rn-lens/issues/33)) ([bcda553](https://github.com/Reidevl/rn-lens/commit/bcda5530fedcf107502ba976ae27f75a7e083a6e))
* **wailsui:** reject unknown query action types before the device round trip ([40c6643](https://github.com/Reidevl/rn-lens/commit/40c66437697b481e682254bd45061c8a79c11813)), closes [#54](https://github.com/Reidevl/rn-lens/issues/54)


### Documentation

* add governance and align contributing with the repository rules ([96a9c1b](https://github.com/Reidevl/rn-lens/commit/96a9c1b5f01838c611713b619278fd9813c6b726))
* add governance and align contributing with the repository rules ([420245b](https://github.com/Reidevl/rn-lens/commit/420245bde1f50664d91aeb50fc3125626db48547))
* add the queries guide and the M3 milestone notes ([c43d0ef](https://github.com/Reidevl/rn-lens/commit/c43d0ef80b7d18843bfa7413c830f404fed70460))
* add the queries guide and the M3 milestone notes ([871a6d6](https://github.com/Reidevl/rn-lens/commit/871a6d616c51aa821b0b4ca8e630e84e5978e5fc))
* link the M3 milestone notes from the index and clarify where data is cut ([92809e7](https://github.com/Reidevl/rn-lens/commit/92809e7250be3df2b437024cc7780e10b5277abb))
* make governance match how the repository enforces it ([68a9534](https://github.com/Reidevl/rn-lens/commit/68a9534575e69068e15641eb3e8a0da8f6e6876f))
* **mcp:** guide, milestone note and an e2e against the example app ([163cd7d](https://github.com/Reidevl/rn-lens/commit/163cd7d14bdaaeac0624306b39cab7f23b86986d))
* **mcp:** guide, milestone note and an e2e against the example app ([0b57006](https://github.com/Reidevl/rn-lens/commit/0b5700648033db30b65674e2aedfc1381177ea4d))
* **mcp:** wrap the device paragraphs ([8500d6f](https://github.com/Reidevl/rn-lens/commit/8500d6fd307de7ca8d630f36a995b0ed21d8228e))
* **milestones:** M7 note with its acceptance checks ([25a16ce](https://github.com/Reidevl/rn-lens/commit/25a16cee45e34d5decc644879ed9d2c69e757c4d))
* network guide and M4 milestone notes ([2597b9c](https://github.com/Reidevl/rn-lens/commit/2597b9c157887b20fcfbd00886419f557bf697f6))
* **network:** Expo needs a development build and React Native's fetch ([b71ca15](https://github.com/Reidevl/rn-lens/commit/b71ca15fa297a1c63e5ec359ec8c8d6f27426842))
* **performance:** guide, milestone note and device e2e ([7fb28c4](https://github.com/Reidevl/rn-lens/commit/7fb28c466fbdc89a6fee05e8a5bad4a11c9f7962))
* **performance:** guide, milestone note and device e2e ([07b621c](https://github.com/Reidevl/rn-lens/commit/07b621c8934412bc7610322abfeb16bf135d204b))
* **plugins:** guide and a feature flags panel in the example app ([641413b](https://github.com/Reidevl/rn-lens/commit/641413bd35a511364534edd5412039066d93592a))
* **plugins:** guide and a feature flags panel in the example app ([ce3c4cb](https://github.com/Reidevl/rn-lens/commit/ce3c4cb5c2cc3f56387ebb41e3f1a6a0a44f5651))
* **plugins:** state the limits Lens enforces ([21fe0f2](https://github.com/Reidevl/rn-lens/commit/21fe0f295d7f864f8ee897f3f8318d3bba4e542c))
* protocol close codes and limits, SDK README, queries guide. ([cd9bbe5](https://github.com/Reidevl/rn-lens/commit/cd9bbe53d32356e3ccabff3e7c806a44df834216))
* **sdkws:** state what CloseNow can and cannot cut on Stop expiry ([df7faa2](https://github.com/Reidevl/rn-lens/commit/df7faa23cb5586c72e2010006b08346e1c726d3d)), closes [#54](https://github.com/Reidevl/rn-lens/issues/54)
* **site:** Starlight documentation site with use cases ([939e41a](https://github.com/Reidevl/rn-lens/commit/939e41aa0e399f148020b09ce9988d2356b47833))
* **site:** Starlight documentation site with use cases ([9c68f24](https://github.com/Reidevl/rn-lens/commit/9c68f24f41567911b0099e4db1d3d695654c96b3))
* **storage:** MMKV types are inferred, trimmed snapshots, M5 delivered ([ff56803](https://github.com/Reidevl/rn-lens/commit/ff568035a06fb273441f7047f4dbd4d7459d9ae5))
