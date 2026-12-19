# Changelog

## [0.14.2](https://github.com/roystondwork-dev/portcheck/compare/v0.14.1...v0.14.2) (2026-12-19)


### Bug Fixes

* **raycast:** vite 8.4.4 and semver 7.8.6; Dependabot for Raycast; link the Raycast Store ([c7c6e8c](https://github.com/roystondwork-dev/portcheck/commit/c7c6e8cc8d318cb71338ab33d0ca86cbeeb4ca55))


### Build & Release

* **deps:** bump the browser-npm-deps group across 1 directory with 5 updates ([d4a3a3f](https://github.com/roystondwork-dev/portcheck/commit/d4a3a3fbe6ff783275fd11b18d2e0fc0795a81fb))
* **deps:** bump the go-deps group across 1 directory with 3 updates ([2d53e02](https://github.com/roystondwork-dev/portcheck/commit/2d53e025de18ce0d176d6f001833285df6902953))
* **deps:** bump the npm-deps group across 1 directory with 4 updates ([15cbda6](https://github.com/roystondwork-dev/portcheck/commit/15cbda6b4e72f8f764936c03394540b50880c5d5))
* drop local-prefix from .testcoverage.yml ([7dc4d92](https://github.com/roystondwork-dev/portcheck/commit/7dc4d92144ad80a0e14e957d54500cf6dcaf11ed))

## [0.14.1](https://github.com/roystondwork-dev/portcheck/compare/v0.14.0...v0.14.1) (2026-12-13)


### Bug Fixes

* **deps:** minimatch 11.0.10, glob 14.0.7 and cross-spawn 7.1.2 in the extensions ([af811f9](https://github.com/roystondwork-dev/portcheck/commit/af811f94ee836028a0a196864f18ad1ebb8ec82c))
* **vscode:** satisfy typescript-eslint 8.73's no-unsafe-class-instance-assignment ([b4324b1](https://github.com/roystondwork-dev/portcheck/commit/b4324b14c05595fac1db62985c34eb2c65f11c12))
* **zed:** serde_json 1.0.157 for RUSTSEC-2026-0649, -0650 and -0659 ([913f9af](https://github.com/roystondwork-dev/portcheck/commit/913f9afec315cb201624050d72b2b9788e02f85d))
* **zed:** url 2.5.9 for RUSTSEC-2026-0592; Dependabot for the Zed extension; Glama badge ([90a5579](https://github.com/roystondwork-dev/portcheck/commit/90a5579c41ef31ef43945b5f6204295185845887))


### Build & Release

* **deps:** bump the browser-npm-deps group ([7194e6e](https://github.com/roystondwork-dev/portcheck/commit/7194e6eb43291731f1a273e60aad74f62b136475))
* **deps:** bump the browser-npm-deps group ([9965d1a](https://github.com/roystondwork-dev/portcheck/commit/9965d1a9ffdfcb375195beddef59627e65bb1a9a))
* **deps:** bump the browser-npm-deps group across 1 directory with 4 updates ([af21ec3](https://github.com/roystondwork-dev/portcheck/commit/af21ec34ebb5f5213a852d801a81726c68cd5c48))
* **deps:** bump the browser-npm-deps group across 1 directory with 6 updates ([d9c0383](https://github.com/roystondwork-dev/portcheck/commit/d9c038321b1fa8cb31ec6f22cae293f5946ec5da))
* **deps:** bump the go-deps group across 1 directory with 2 updates ([3cb63c1](https://github.com/roystondwork-dev/portcheck/commit/3cb63c1bcbc8f288564c7e13eaf6831307ba0572))
* **deps:** bump the go-deps group across 1 directory with 3 updates ([fc90e8b](https://github.com/roystondwork-dev/portcheck/commit/fc90e8b7c0613cdd9c6037761c5cf29c58fc4103))
* **deps:** bump the go-deps group across 1 directory with 5 updates ([0a080f1](https://github.com/roystondwork-dev/portcheck/commit/0a080f102e1f14ccc91426b22d6ec2e20fd322f5))
* **deps:** bump the go-deps group across 1 directory with 7 updates ([7e57b17](https://github.com/roystondwork-dev/portcheck/commit/7e57b1771ed3c838d84700ef984fddcf8b726996))
* **deps:** bump the npm-deps group ([91db86b](https://github.com/roystondwork-dev/portcheck/commit/91db86b03fe75aa1cf409422fbee534f7b977adc))
* **deps:** bump the npm-deps group across 1 directory with 3 updates ([519fc20](https://github.com/roystondwork-dev/portcheck/commit/519fc2013b694faf47ca4d67c23a10f9ed5c2987))
* **deps:** bump the npm-deps group across 1 directory with 5 updates ([cd9d97a](https://github.com/roystondwork-dev/portcheck/commit/cd9d97abb20bc86271f99c816de1de47b0d5f8d4))
* Go 1.27.5 for GO-2026-7052 (net/http HTTP/2 client) ([b27ce03](https://github.com/roystondwork-dev/portcheck/commit/b27ce03f6d37993a3b1524d52a6db37384ec23d8))
* **winget:** include the privacy policy URL in manifests ([c75e4ff](https://github.com/roystondwork-dev/portcheck/commit/c75e4ff5615646909f3851683e880b6f4f394bf0))

## [0.14.0](https://github.com/roystondwork-dev/portcheck/compare/v0.13.0...v0.14.0) (2026-11-11)


### Features

* **monitor:** portcheck monitor: watch URLs and ports and warn when one goes down ([6c1e03e](https://github.com/roystondwork-dev/portcheck/commit/6c1e03e05d0e7fec0d0836fb15dc686a459c46b8))
* **tray:** run uptime monitors in the background with desktop notifications ([133ed59](https://github.com/roystondwork-dev/portcheck/commit/133ed5939edf11dd05beb1ba3fd3cf776dc7ffc2))
* **vscode:** Monitors in Network Tools; docs for uptime monitors ([43286d5](https://github.com/roystondwork-dev/portcheck/commit/43286d5ae7ac6cc7a605b219bb7cf9be47b3a0d5))
* **vscode:** watch ports and see project ports in Network Tools ([2e95939](https://github.com/roystondwork-dev/portcheck/commit/2e9593936ab956ce14e1e336b66b75ea4f84dc70))


### Bug Fixes

* **monitor:** say "connection refused" on Windows too; macOS notification tips ([2f863de](https://github.com/roystondwork-dev/portcheck/commit/2f863dec6225816071d24c59bf468405ec10e539))

## [0.13.0](https://github.com/roystondwork-dev/portcheck/compare/v0.12.0...v0.13.0) (2026-11-11)


### Features

* **vscode:** Network Tools panel to check ports, look up names and see addresses ([44b6f73](https://github.com/roystondwork-dev/portcheck/commit/44b6f731b9429f4509d7380305ee1a71c3dd5848))
* **vscode:** Open Network Tools can run a check or lookup given to it ([d1ea5a7](https://github.com/roystondwork-dev/portcheck/commit/d1ea5a700ab00aa181230325055ed2d1f78022b6))


### Documentation

* link the JetBrains Marketplace listing; drop duplicate changelog entry ([720029b](https://github.com/roystondwork-dev/portcheck/commit/720029b995d95154ca866b2819965e47b161973d))
* **vscode:** Network Tools demo and the command's optional request ([ff9358e](https://github.com/roystondwork-dev/portcheck/commit/ff9358e0bd48ba4e4c967ca8a2a45a6b0d22cba1))
* **vscode:** trim the end of the Network Tools demo ([99254f2](https://github.com/roystondwork-dev/portcheck/commit/99254f2b5c99b765d7ea3cd5746d259171cf59bb))


### Build & Release

* **deps:** bump the go-deps group across 1 directory with 3 updates ([39d2bde](https://github.com/roystondwork-dev/portcheck/commit/39d2bde3999a148cbf9a666bfd4de29fbed3dbbd))
* Go 1.27.4 for GO-2026-6859 (net/http) ([48151f3](https://github.com/roystondwork-dev/portcheck/commit/48151f34a528fa5d5c87c7e5dcf969223c3f1f66))

## [0.12.0](https://github.com/roystondwork-dev/portcheck/compare/v0.11.1...v0.12.0) (2026-11-10)


### Features

* **action:** GitHub Action to wait for services and run portcheck in CI ([75af389](https://github.com/roystondwork-dev/portcheck/commit/75af3891d839bbba3324ec21920515a2a0d2dc99))
* **claude-code:** Claude Code plugin with portcheck's MCP tools and a skill ([1d49b4a](https://github.com/roystondwork-dev/portcheck/commit/1d49b4a88bb03d1ec7b87f0d4471b1016a5ce102))
* **containers:** name Docker Compose services and suggest docker compose stop ([6c112c7](https://github.com/roystondwork-dev/portcheck/commit/6c112c7c1676927189b64394b1fe1f741d4f6100))
* **docker:** Docker image on ghcr.io and a Dev Container feature ([c65cdc8](https://github.com/roystondwork-dev/portcheck/commit/c65cdc8de96c19f99bf67c83be9ec4b95ff6351f))
* **init:** shell hook that explains "address already in use" after a command fails ([539b6e2](https://github.com/roystondwork-dev/portcheck/commit/539b6e21ed405d69b3b90bba80b61cf0d9282d76))
* **net:** IP addresses, devices on the local network, and DNS lookups ([f24954a](https://github.com/roystondwork-dev/portcheck/commit/f24954a52fc5e05c07db7e7dfa06817dcc7475d6))
* **port:** every project gets its own remembered port ([1e0e844](https://github.com/roystondwork-dev/portcheck/commit/1e0e8449205818b69a4500f7776946f5b214afb0))
* **tray:** show each port's project and start time; offer to stop forgotten dev servers ([913a836](https://github.com/roystondwork-dev/portcheck/commit/913a8368254483c953e23b1e3bc926d5ce339809))
* **tunnel:** show where SSH tunnels and kubectl port-forwards lead ([0a9ffc8](https://github.com/roystondwork-dev/portcheck/commit/0a9ffc88375b78d60b0ca847b4c35bd9139bbe79))
* **vscode:** network commands: my IP addresses, devices on my network, lookup ([f2b4452](https://github.com/roystondwork-dev/portcheck/commit/f2b4452896a7456a2ffb24e4480116157ad10884))
* **vscode:** offer to stop dev servers that have run for over a day; show each port's project ([9f3f1f1](https://github.com/roystondwork-dev/portcheck/commit/9f3f1f17ffc173c67a1c94e00377088e975505a0))


### Bug Fixes

* **action:** read command output as JSON in the test and docs ([09bd907](https://github.com/roystondwork-dev/portcheck/commit/09bd907dc05522d064a2fa82cd42c42bcc1c5651))
* **explain:** name macOS AirPlay Receiver on ports 5000 and 7000 instead of suggesting kill ([6856c7f](https://github.com/roystondwork-dev/portcheck/commit/6856c7fb46bac56e68a647007087c312f40ea2c0))
* **port:** retry the registry lock on Windows while another process releases it ([e87d4a1](https://github.com/roystondwork-dev/portcheck/commit/e87d4a18d4c93bc3bcdd57e18e7226443f4ab8ba))
* **servers:** don't treat system folders as projects; fix the forgotten-servers test ([82af29b](https://github.com/roystondwork-dev/portcheck/commit/82af29bee926e224792f59cc0955363d79b52e82))


### Build & Release

* **deps:** bump github.com/ebitengine/purego ([0edb941](https://github.com/roystondwork-dev/portcheck/commit/0edb941126c1ed1516f0620c12ed707cf8afd9f9))
* **deps:** bump the browser-npm-deps group across 1 directory with 7 updates ([47954dc](https://github.com/roystondwork-dev/portcheck/commit/47954dc552f07ed17a66fe102f227d677ece6440))
* **deps:** bump the npm-deps group across 1 directory with 5 updates ([5336190](https://github.com/roystondwork-dev/portcheck/commit/5336190a43853eebc783aaec7a2e713ec90514b3))
* go mod tidy ([8170eee](https://github.com/roystondwork-dev/portcheck/commit/8170eee4d2621cbaab88a53750ed66b8a49d93ac))
* go mod tidy ([83b52f8](https://github.com/roystondwork-dev/portcheck/commit/83b52f883be0a5c39eb59f1cd1bbbd56e13a019a))

## [0.11.1](https://github.com/roystondwork-dev/portcheck/compare/v0.11.0...v0.11.1) (2026-11-09)


### Bug Fixes

* **deps:** patch minimatch and glob (GHSA-g3hv-75wg-m249, GHSA-3g3m-2fjr-6pw4) ([118fb97](https://github.com/roystondwork-dev/portcheck/commit/118fb97bc8a7227a8db89be8360af3fb378227a1))
* **deps:** use overrides npm 10 understands ([a927c80](https://github.com/roystondwork-dev/portcheck/commit/a927c80086c18fbd6eae1f9ce2e333b6709be0a2))
* **raycast:** title case for the Portcheck Path preference (store review) ([31807b3](https://github.com/roystondwork-dev/portcheck/commit/31807b33b509cf5f49e698f831cc24a0f73f9220))


### Build & Release

* **deps:** bump the go-deps group across 1 directory with 3 updates ([aab3a96](https://github.com/roystondwork-dev/portcheck/commit/aab3a9675b12266eebc76b1ad070617f37f1eec6))

## [0.11.0](https://github.com/roystondwork-dev/portcheck/compare/v0.10.1...v0.11.0) (2026-10-25)


### Features

* **npm:** Vite plugin and Node.js hook that explain a taken port ([8d142b9](https://github.com/roystondwork-dev/portcheck/commit/8d142b908614cd3fbe9771905df54b73f99f6042))
* **servers:** list the dev servers you forgot, with their project and uptime ([f8084a6](https://github.com/roystondwork-dev/portcheck/commit/f8084a603e875a7b548b97cdd81046165364592f))


### Bug Fixes

* **mcp:** declare all four hints on every tool ([dd3f16d](https://github.com/roystondwork-dev/portcheck/commit/dd3f16d4ea334d9d6b60dbe4f8a0e92e3796d3aa))


### Documentation

* **fix:** port-in-use pages for databases, web servers and React Native/Expo/adb ([516df3d](https://github.com/roystondwork-dev/portcheck/commit/516df3df9aa59aee1e5bd47afb0e041c7aa15067))
* M8ven trust index badge (MCP server listing) ([50b9c4a](https://github.com/roystondwork-dev/portcheck/commit/50b9c4ac9b2324ccf128938c73f18f7041043e01))

## [0.10.1](https://github.com/roystondwork-dev/portcheck/compare/v0.10.0...v0.10.1) (2026-10-25)


### Bug Fixes

* **check:** one row per process when it listens on both IPv4 and IPv6 ([fa62245](https://github.com/roystondwork-dev/portcheck/commit/fa62245f66973b89e77a97249b75f814f2c09c41))
* **mcp:** clearer tool definitions: titles, idempotent hints, non-null ports ([5b867cc](https://github.com/roystondwork-dev/portcheck/commit/5b867cc8251e6e8dfdbf9f1626ec3a2db6487d16))
* **raycast:** recheck the process before stopping it; show incomplete lists; refresh from empty views ([fbd5556](https://github.com/roystondwork-dev/portcheck/commit/fbd55566a4d35f59ef72b765e76f48edc0701b86))


### Documentation

* "port already in use" fix pages for each OS and framework; portcheck as a safer kill-port ([7ace8e6](https://github.com/roystondwork-dev/portcheck/commit/7ace8e62c557af3e5124632cd6e5cb7cbb2641b7))
* Google Search Console verification file ([772aaa7](https://github.com/roystondwork-dev/portcheck/commit/772aaa7b8d754649c81f8dd2fbcd9bad020bc417))


### Build & Release

* **mcp:** glama.json so Glama can attribute the server to its maintainer ([c3bb03a](https://github.com/roystondwork-dev/portcheck/commit/c3bb03a1ac885780438b4c2b0ed3dee3d0aa87c2))
* **mcp:** publish to the official MCP Registry on each release ([326ec11](https://github.com/roystondwork-dev/portcheck/commit/326ec11b358311171dfa0659f68f9faff2be935a))

## [0.10.0](https://github.com/roystondwork-dev/portcheck/compare/v0.9.0...v0.10.0) (2026-10-24)


### Features

* **jetbrains:** JetBrains plugin: fix "port in use" from Run/Debug ([0a225bd](https://github.com/roystondwork-dev/portcheck/commit/0a225bda15bf77647011a6ba0b3b560b5e25d7f9))
* **mcp:** portcheck mcp, an MCP server for AI coding assistants ([456f389](https://github.com/roystondwork-dev/portcheck/commit/456f3892aad1ab55da9fa2045df6b64e07d2dcae))
* **neovim:** Neovim plugin: pick, check, kill and free ports; :terminal watcher ([103b2c4](https://github.com/roystondwork-dev/portcheck/commit/103b2c419793a7a49d4995d1a05d5c4ab02dcefe))
* **packaging:** npm and PyPI packages (npx portcheck-cli, pipx install portcheck-tool) ([#52](https://github.com/roystondwork-dev/portcheck/issues/52)) ([0bf63bb](https://github.com/roystondwork-dev/portcheck/commit/0bf63bbf553d69fcc1a9ccb088d22e55feb1cd06))
* **raycast:** Raycast extension: search, check, kill and free ports ([414fb73](https://github.com/roystondwork-dev/portcheck/commit/414fb73091a890dec64f1b15c35e97280a578b6b))
* **tray:** portcheck-tray, a menu bar and system tray app ([a511778](https://github.com/roystondwork-dev/portcheck/commit/a51177827f251a74ec5798f9c58e1c5f3d243b2c))
* **zed:** Zed extension: portcheck's MCP tools in Zed's agent ([52aec24](https://github.com/roystondwork-dev/portcheck/commit/52aec243cde023149d89fd495ed73475dd944e6c))


### Bug Fixes

* **jetbrains:** find the plugin's directory with public API; Windows test ([d7016da](https://github.com/roystondwork-dev/portcheck/commit/d7016da52737e6babc5592c7a97d2b249f62d0c6))
* **jetbrains:** locate the bundled portcheck from the plugin's own jar ([0eba2c2](https://github.com/roystondwork-dev/portcheck/commit/0eba2c2d7e4c00021f6b4e229403258afeab8673))
* **security:** update vulnerable dev dependencies; pin docs deps by hash; drop the Gradle wrapper JAR ([6779cf5](https://github.com/roystondwork-dev/portcheck/commit/6779cf562376ebabdbe85cf4ff893342ac8b9390))
* **vscode:** re-check project ports after a change during a check ([bacd2f3](https://github.com/roystondwork-dev/portcheck/commit/bacd2f319d11708773d237ef22a2296b4690c8af))


### Documentation

* **jetbrains:** link the demo video ([b248db5](https://github.com/roystondwork-dev/portcheck/commit/b248db5ce87fbf7fe72d45a6cefae2896d0edb9b))
* **jetbrains:** screenshots of the plugin in IntelliJ IDEA ([558c03d](https://github.com/roystondwork-dev/portcheck/commit/558c03d5874b7e2383f8928504aa8ad2e5710806))
* **mcp:** add Zed's server through its UI ([f8b1239](https://github.com/roystondwork-dev/portcheck/commit/f8b12395f857b278c87154a9b2ea7d865bc964cf))
* OpenSSF Best Practices passing badge ([6dafc1f](https://github.com/roystondwork-dev/portcheck/commit/6dafc1f15c0c579dbcb370816b450c7a2ffef425))
* **raycast:** store screenshots (Search Ports, Check Port) ([3811c4a](https://github.com/roystondwork-dev/portcheck/commit/3811c4ada038d90eb18c36781dd31a7ca1fbfbed))

## [0.9.0](https://github.com/roystondwork-dev/portcheck/compare/v0.8.0...v0.9.0) (2026-10-23)


### Features

* **browser:** Firefox build of the extension ([1aeb6bc](https://github.com/roystondwork-dev/portcheck/commit/1aeb6bcfa3311293021fed740dac3775fff00cec))
* **cli:** register portcheck with Firefox ([1378f0a](https://github.com/roystondwork-dev/portcheck/commit/1378f0a983f55ddfbe101391ab645a2c4fb66efb))
* one-command setup, and an extension that works before it ([ae5715b](https://github.com/roystondwork-dev/portcheck/commit/ae5715b36f746bc07876332846190bcdad13df5a))
* **release:** attach the Firefox add-on and its source to releases ([43a8c43](https://github.com/roystondwork-dev/portcheck/commit/43a8c43f1f399f988b073ac4d5747d218bf32c0a))
* **release:** Mozilla-signed Firefox download that updates itself ([965437f](https://github.com/roystondwork-dev/portcheck/commit/965437f1d504e206a062a4c58651b66ae78ae192))


### Bug Fixes

* **install:** find the latest release without GitHub's API ([326c2d1](https://github.com/roystondwork-dev/portcheck/commit/326c2d1391f95e7b3d576f40b42e158a52296aa9))
* **install:** read checksums as text on Windows; test: grant localhost access in Firefox ([5f8e681](https://github.com/roystondwork-dev/portcheck/commit/5f8e6817d1f98e526227546276fac3e7f800b51d))
* **release:** use Homebrew install steps for the cask's quarantine hook ([0939115](https://github.com/roystondwork-dev/portcheck/commit/0939115c2d0a7e3a239586bac1f124ba2921972b))


### Documentation

* **browser:** Firefox Add-ons listing kit ([1467be5](https://github.com/roystondwork-dev/portcheck/commit/1467be52b42829c8b969a69b5a9a6981fe2ee492))
* **browser:** one-command setup in the browser guide; Firefox in the intro ([f6433e9](https://github.com/roystondwork-dev/portcheck/commit/f6433e94395dd8320a3cac59106860289761804b))
* **tasks:** plan Safari (M20) for after 100 users ([edb6cfd](https://github.com/roystondwork-dev/portcheck/commit/edb6cfd68f1e9999902259d20cb13fe75915de14))
* the browser extension is on Microsoft Edge Add-ons ([262fdb3](https://github.com/roystondwork-dev/portcheck/commit/262fdb33546937e1b30a1be99856b068659d7501))
* the macOS checks are required again ([9ee2674](https://github.com/roystondwork-dev/portcheck/commit/9ee2674f3678d3159a17598fe45846a0486b9ddd))
* winget 0.8.0 submission; latest release v0.8.0 ([58925af](https://github.com/roystondwork-dev/portcheck/commit/58925af8b52df3fa2fd65ecda48c2c56f8c598cc))

## [0.8.0](https://github.com/roystondwork-dev/portcheck/compare/v0.7.0...v0.8.0) (2026-10-20)


### Features

* **browser:** allow the Edge Add-ons build by default ([a60651c](https://github.com/roystondwork-dev/portcheck/commit/a60651ccf2384f227e69233e979f0fe8befc2231))

## [0.7.0](https://github.com/roystondwork-dev/portcheck/compare/v0.6.0...v0.7.0) (2026-10-20)


### Features

* **browser:** Chrome/Edge extension showing which process serves a localhost page ([41f985f](https://github.com/roystondwork-dev/portcheck/commit/41f985f158a8dbd202894461e857ac0382af8433))
* **browser:** Edge Add-ons kit and store builds ([d9f41e3](https://github.com/roystondwork-dev/portcheck/commit/d9f41e3b6bdbc5497dca4304bd83835c11c3c7e4))
* **browser:** redesign the popup ([c202419](https://github.com/roystondwork-dev/portcheck/commit/c20241945a50bf2793dbed9be1bc5af06d2dbe70))
* **cli:** portcheck browser install, status and uninstall; native host mode ([1f6b8aa](https://github.com/roystondwork-dev/portcheck/commit/1f6b8aa205a490b45a90f725fd4d0a59b3906b2b))
* **nativehost:** native messaging for the browser extension ([7f11003](https://github.com/roystondwork-dev/portcheck/commit/7f11003d46bd61eb32e849e8403dc6841bbc903f))
* **release:** attach the browser extension to every release ([1296eb2](https://github.com/roystondwork-dev/portcheck/commit/1296eb2119ab596f1494132b26a6a76bf6cf0564))


### Documentation

* browser commands, JSON schema and M17 tasks ([208ab79](https://github.com/roystondwork-dev/portcheck/commit/208ab794072b0d284344dbe3a7e377ce8bfe4d8b))
* browser extension guide; M17 status ([2d4c9da](https://github.com/roystondwork-dev/portcheck/commit/2d4c9daf50620df139bbe8a601f2aa130a1d8857))
* browser extension troubleshooting, incl. the macOS folder prompt ([f8f0365](https://github.com/roystondwork-dev/portcheck/commit/f8f03652d78909b9474d100aeb743e93c5454430))
* defer the Chrome Web Store until portcheck has 100 users ([1ba4894](https://github.com/roystondwork-dev/portcheck/commit/1ba4894e13b7b100ab053c66e9b41e3e4862cb0d))
* plan the browser extension (ADR-0005) ([82c6598](https://github.com/roystondwork-dev/portcheck/commit/82c65984ffe5f76039176f3dff28a5451627332e))

## [0.6.0](https://github.com/roystondwork-dev/portcheck/compare/v0.5.0...v0.6.0) (2026-10-20)


### Features

* **vscode:** add an icon and Marketplace banner colour ([64e4876](https://github.com/roystondwork-dev/portcheck/commit/64e4876f2f9d3130cc3e83fb50a87bec75107d33))
* **vscode:** expose the extension's own UI in its API ([034c379](https://github.com/roystondwork-dev/portcheck/commit/034c3797a1ff5d289b1feb1e8eb5011c48067482))
* **vscode:** package the extension per platform with portcheck built in ([f214b84](https://github.com/roystondwork-dev/portcheck/commit/f214b842a240c1a6bffa2efa371097b4509cabcf))
* **vscode:** ship one VSIX with portcheck for every platform ([1ae0768](https://github.com/roystondwork-dev/portcheck/commit/1ae0768348f8339ef46b0e93a03268ea7321df2f))


### Bug Fixes

* **vscode:** new display title, Portcheck - Port in Use Fixer ([789d1cd](https://github.com/roystondwork-dev/portcheck/commit/789d1cd2a365dc5d993d09452edf1b125c941328))
* **vscode:** publish under the portcheck-vscode publisher ([7bbb019](https://github.com/roystondwork-dev/portcheck/commit/7bbb019686e228f9de2c24ccd408e78c6ddb5b72))
* **vscode:** rename the extension to portcheck-vscode ([033936c](https://github.com/roystondwork-dev/portcheck/commit/033936ce86a1dae017594185ba49857c755cc838))


### Documentation

* installing the VS Code extension from a release; M16 status ([7d6299e](https://github.com/roystondwork-dev/portcheck/commit/7d6299eeec9a9551c5d56b98cdfaf629e8d387a7))
* note the temporarily optional macOS checks ([deeeacb](https://github.com/roystondwork-dev/portcheck/commit/deeeacb900e3093c2968b8f6728e9bfe6ab06643))
* VS Code extension demo, Marketplace and Open VSX links; M15 and M16 done ([1258d41](https://github.com/roystondwork-dev/portcheck/commit/1258d41cca009257c83cd1fa053493499d72fc45))

## [0.5.0](https://github.com/roystondwork-dev/portcheck/compare/v0.4.0...v0.5.0) (2026-10-20)


### Features

* **output:** include the stop command for container and WSL ports in JSON ([7caada7](https://github.com/roystondwork-dev/portcheck/commit/7caada7a66242188ddfeba91500fc2ec00feb3df))
* **vscode:** add the VS Code extension (MVP) ([bc18b62](https://github.com/roystondwork-dev/portcheck/commit/bc18b62fe59dcc513809b7377c06e82a8e34b79e))
* **vscode:** fix busy ports from the terminal; check project ports ([719c879](https://github.com/roystondwork-dev/portcheck/commit/719c87999b8ec7c9a538e0a12ee692f9b4e7b9b4))
* **vscode:** recognise "port in use" errors in terminal output ([ae676ce](https://github.com/roystondwork-dev/portcheck/commit/ae676cec4f31d23d64d44fddd7fca5c82bb80ef1))


### Bug Fixes

* **vscode:** require VS Code 1.98 for terminal error detection ([e185ed8](https://github.com/roystondwork-dev/portcheck/commit/e185ed8a745b3f3cef43e436e79501f83c68d87c))
* **vscode:** run integration tests on older VS Code and cover exec errors on Windows ([1d4f532](https://github.com/roystondwork-dev/portcheck/commit/1d4f532f3bc3c92038db7c810f8c61889524f3e7))


### Documentation

* plan the VS Code extension (ADR-0004, M14–M17) ([beb3f34](https://github.com/roystondwork-dev/portcheck/commit/beb3f34a7542f7d648a856e62f79f6b116229e3e))
* terminal fixes and project ports in the VS Code guide; M15 status ([333bf23](https://github.com/roystondwork-dev/portcheck/commit/333bf239bbab16a2e784f66a1cfb22100ff10867))
* update the winget submission status ([39f0f80](https://github.com/roystondwork-dev/portcheck/commit/39f0f805124914b0867e3b38fc8b4f78398d1e50))
* VS Code extension guide; M14 complete ([6317b50](https://github.com/roystondwork-dev/portcheck/commit/6317b50ee39441dc76ead9846f6ed231e779ee2e))


### Build & Release

* **deps:** bump github.com/ebitengine/purego ([18bc905](https://github.com/roystondwork-dev/portcheck/commit/18bc905f2c6fe5e5372784195a5bada7a8d08ac7))
* keep Go tooling out of extensions/ ([a2071d7](https://github.com/roystondwork-dev/portcheck/commit/a2071d7e2ec0983d8beb9efd8ef8cf8b13dc4ee6))
* **vscode:** load the Vitest config as ESM ([dd0f1b6](https://github.com/roystondwork-dev/portcheck/commit/dd0f1b621ef6da69f4e22c4541fb38f2e6d8b64b))

## [0.4.0](https://github.com/roystondwork-dev/portcheck/compare/v0.3.0...v0.4.0) (2026-10-20)


### Features

* add .portcheck.yaml and portcheck doctor ([cfe1a06](https://github.com/roystondwork-dev/portcheck/commit/cfe1a06355745fb69bc1aa171603f49e99e49c87))
* attribute WSL-forwarded ports to the distro and Linux process ([6733709](https://github.com/roystondwork-dev/portcheck/commit/6733709b8b7538024b2976f84f63cffabe392526))
* show who started a process (list --wide, kill confirmation, TUI) ([857bb3b](https://github.com/roystondwork-dev/portcheck/commit/857bb3b9dfe61b79584b2232932f94163ca3c60f))


### Performance

* **inspect:** read macOS sockets through libproc instead of running lsof ([dae4e7a](https://github.com/roystondwork-dev/portcheck/commit/dae4e7a7516952f18d0bb11cddeb3fe7825f7b33))


### Documentation

* ADR-0003 native macOS sockets; update permissions, architecture and tasks ([a6fd20f](https://github.com/roystondwork-dev/portcheck/commit/a6fd20fffea7682efe1ee3c9322f8ee0d60770c0))
* document .portcheck.yaml and doctor; publish the config JSON Schema ([220d743](https://github.com/roystondwork-dev/portcheck/commit/220d74356f1087dbcd32c94f7ea0b9af7c9fbd4d))
* **tasks:** M10–M13 complete ([adb9fc5](https://github.com/roystondwork-dev/portcheck/commit/adb9fc55224f1ae3455b9af348ca7736e03fcaf2))

## [0.3.0](https://github.com/roystondwork-dev/portcheck/compare/v0.2.0...v0.3.0) (2026-10-20)


### Features

* **cli:** add run command ([1f54993](https://github.com/roystondwork-dev/portcheck/commit/1f549934fd3ea6512391fd88661e78eeeeffb916))


### Documentation

* document portcheck run ([ef7dd76](https://github.com/roystondwork-dev/portcheck/commit/ef7dd76260ea6284c69ff341eef2ae6421d47da3))

## [0.2.0](https://github.com/roystondwork-dev/portcheck/compare/v0.1.1...v0.2.0) (2026-10-20)


### Features

* **cli:** add wait command ([436594b](https://github.com/roystondwork-dev/portcheck/commit/436594b934b617a6384cada5fb442937fc7c27c2))
* **containers:** attribute published ports to Docker and Podman containers ([42b18e9](https://github.com/roystondwork-dev/portcheck/commit/42b18e9b15dbc4f14043a69627b5f0d6f6a7f111))
* show containers instead of proxy processes; never kill Docker infrastructure ([0b5ddac](https://github.com/roystondwork-dev/portcheck/commit/0b5ddacb5d21414a5c245b338e1b9434c1b9460e))
* **waitfor:** add polling library for waiting on ports ([79a8357](https://github.com/roystondwork-dev/portcheck/commit/79a83572aae5fb1cf43436d7613cea68ea1cdd39))


### Documentation

* document container attribution ([1d5f3be](https://github.com/roystondwork-dev/portcheck/commit/1d5f3be068722d92a15a0bd91747cdefb5696968))
* fix inaccuracies found in a full docs audit; honor --no-color in the TUI ([ebd3b0f](https://github.com/roystondwork-dev/portcheck/commit/ebd3b0fc3ca45d1146685dce86e161fe14fd00a2))
* **tasks:** record post-release work (M7), the docs audit and the Docker plan (M8) ([725e3d1](https://github.com/roystondwork-dev/portcheck/commit/725e3d189e6523df530b6229ef8d7edd0a1ba6ac))

## [0.1.1](https://github.com/roystondwork-dev/portcheck/compare/v0.1.0...v0.1.1) (2026-10-20)


### Documentation

* correct macOS low-port binding and tidy post-release notes ([b1239dd](https://github.com/roystondwork-dev/portcheck/commit/b1239dd41fbf62188e96f1de5c297971f342572f))


### Build & Release

* **release:** publish to winget ([eda703b](https://github.com/roystondwork-dev/portcheck/commit/eda703b2a680c2238a5d7cca0687b57b7c89f994))
* **release:** use roystondwork-dev.portcheck as the winget package ID ([0bfacee](https://github.com/roystondwork-dev/portcheck/commit/0bfaceefd04d6cdd1daae93e2e833edd3897643e))

## 0.1.0 (2026-10-20)


### Features

* **cli:** add list, check, free, kill and version commands (M2) ([2cb0f33](https://github.com/roystondwork-dev/portcheck/commit/2cb0f33bb286cc99aa40fcfb9aa59a0e148d4953))
* **cli:** add scan command (M3) ([df97c4e](https://github.com/roystondwork-dev/portcheck/commit/df97c4ecdfaa5a6c338f0e96dc723d9472c5c1a0))
* **cli:** add tui command and open it by default in a terminal (M4) ([a8708c9](https://github.com/roystondwork-dev/portcheck/commit/a8708c91df7b04fd3c515a4d816afd50501691ea))
* **pkg:** add portspec, inspect, freeport and killer libraries (M1) ([64e95f7](https://github.com/roystondwork-dev/portcheck/commit/64e95f7edc06802addc11f59f227674fe7207c1e))
* **scan:** add TCP connect scanner library ([407b113](https://github.com/roystondwork-dev/portcheck/commit/407b113f18910a4883c84a59ab582a4b84af7efe))
* **tui:** add interactive live view of ports ([a2d979d](https://github.com/roystondwork-dev/portcheck/commit/a2d979d11e86730748b8e1b49922499979990c9e))


### Bug Fixes

* **inspect:** treat remote port 0 as unconnected on Linux and Windows ([972f996](https://github.com/roystondwork-dev/portcheck/commit/972f9967a6fc02779d0e1405925e0a3e064dda35))


### Documentation

* add documentation site, guides, examples and demo (M5) ([8a0ff22](https://github.com/roystondwork-dev/portcheck/commit/8a0ff224457c95bb33c62f7f3698ac7b1a3498a5))
* **tasks:** mark M0 complete ([70ccd5d](https://github.com/roystondwork-dev/portcheck/commit/70ccd5dbaae0fde85f51e9049525396ab8f99a2a))


### Build & Release

* automate releases with release-please and GoReleaser (M6) ([c651b0a](https://github.com/roystondwork-dev/portcheck/commit/c651b0a28612b4b007daf5b3f885b0339c800635))
* bootstrap project tooling, CI and community files (M0) ([348dc08](https://github.com/roystondwork-dev/portcheck/commit/348dc08dbf890a37bca43a08b58cfee918732aae))
* **release:** start versioning at 0.1.0 ([0de88ac](https://github.com/roystondwork-dev/portcheck/commit/0de88ac9a934859c67be56b9959f71f012e5f0f2))
