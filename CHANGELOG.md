# Changelog

## [0.7.25](https://github.com/cccteam/httpio/compare/v0.7.24...v0.7.25) (2026-12-15)


### Bug Fixes

* **deps:** bump Go to 1.27.5 and golang.org/x/net to v0.64.0 ([#171](https://github.com/cccteam/httpio/issues/171)) ([af2ff3d](https://github.com/cccteam/httpio/commit/af2ff3dfce88b95cf58c86b2405ed2f28b4a2f10)), closes [#170](https://github.com/cccteam/httpio/issues/170)


### Code Upgrade

* **deps:** bump github.com/cccteam/logger ([#169](https://github.com/cccteam/httpio/issues/169)) ([99a84e3](https://github.com/cccteam/httpio/commit/99a84e32efb0a9c3b5e1ae4f845f4cb1db70f085))

## [0.7.24](https://github.com/cccteam/httpio/compare/v0.7.23...v0.7.24) (2026-11-13)


### Bug Fixes

* bump Go to 1.27.4 for GO-2026-6859 ([#163](https://github.com/cccteam/httpio/issues/163)) ([245cbb4](https://github.com/cccteam/httpio/commit/245cbb42c517e78bddaafdee7d47a8f938fd8a8d))


### Code Upgrade

* **deps:** bump the github-actions group across 1 directory with 4 updates ([#166](https://github.com/cccteam/httpio/issues/166)) ([11886f3](https://github.com/cccteam/httpio/commit/11886f3b05ebaf340c46660376603644f927268d))
* **deps:** bump the go-dependencies group across 1 directory with 4 updates ([#164](https://github.com/cccteam/httpio/issues/164)) ([b09cfd6](https://github.com/cccteam/httpio/commit/b09cfd6f495c3c4f18e935d29a4071a7d499c54f))

## [0.7.23](https://github.com/cccteam/httpio/compare/v0.7.22...v0.7.23) (2026-10-22)


### Code Upgrade

* **deps:** Go 1.27.3; crypto/x509 GO-2026-6809 fixed ([#157](https://github.com/cccteam/httpio/issues/157)) ([29d8ed8](https://github.com/cccteam/httpio/commit/29d8ed8f34a35ffe3a30bb99db158908db264987))

## [0.7.22](https://github.com/cccteam/httpio/compare/v0.7.21...v0.7.22) (2026-10-09)


### Bug Fixes

* StructDecoder's body read grows as bytes arrive; nothing is sized from a Content-Length the client wrote ([#154](https://github.com/cccteam/httpio/issues/154)) ([ad31c4a](https://github.com/cccteam/httpio/commit/ad31c4aa35a76af02c080aadbdfc85b4829fe38c))

## [0.7.21](https://github.com/cccteam/httpio/compare/v0.7.20...v0.7.21) (2026-10-09)


### Features

* StructDecoder, the plain-struct request body decoder with validation, so session and access need no resource ([#151](https://github.com/cccteam/httpio/issues/151)) ([0eb067d](https://github.com/cccteam/httpio/commit/0eb067da38d70e4b1d2893f44a731c11c4340144))


### Bug Fixes

* StructDecoder reads the body once and parses it twice, with no second buffer; a null body answers 400 ([#153](https://github.com/cccteam/httpio/issues/153)) ([a958384](https://github.com/cccteam/httpio/commit/a958384b7a642289a1a2a8996fba4466557b0738))

## [0.7.20](https://github.com/cccteam/httpio/compare/v0.7.19...v0.7.20) (2026-10-08)


### Bug Fixes

* Keep underlying parse errors out of route parameter responses ([#141](https://github.com/cccteam/httpio/issues/141)) ([024135e](https://github.com/cccteam/httpio/commit/024135e8f851c27ae0b08631822ed9dd04604b8e))


### Code Upgrade

* **deps:** Bump the go-dependencies group across 1 directory with 4 updates ([#147](https://github.com/cccteam/httpio/issues/147)) ([7c521ab](https://github.com/cccteam/httpio/commit/7c521ab92984cdf4426ae2a6896a69e5c0e624a9))
* **deps:** Go 1.26.9 and golang.org/x/net v0.60.0; net/http GO-2026-6612, GO-2026-6613 and GO-2026-6617 fixed ([#149](https://github.com/cccteam/httpio/issues/149)) ([6fb5868](https://github.com/cccteam/httpio/commit/6fb5868d605be80f9a5c69d8b2a68b1dec16b190))
* **deps:** golang-security-scan v8.2.1 with its Grype switch; create-github-app-token v3.2.0 ([#146](https://github.com/cccteam/httpio/issues/146)) ([a0184b3](https://github.com/cccteam/httpio/commit/a0184b3014b09e761efbe54408778e20a7315677))

## [0.7.19](https://github.com/cccteam/httpio/compare/v0.7.18...v0.7.19) (2026-09-17)


### Bug Fixes

* **deps:** bump grpc and x/text to close reachable vulnerabilities ([#142](https://github.com/cccteam/httpio/issues/142)) ([23cddc3](https://github.com/cccteam/httpio/commit/23cddc35bf718486a9dd6ca4f048ab13fe6c1007))

## [0.7.18](https://github.com/cccteam/httpio/compare/v0.7.17...v0.7.18) (2026-08-19)


### Code Upgrade

* go =&gt; 1.26.6 ([#138](https://github.com/cccteam/httpio/issues/138)) ([bf9791f](https://github.com/cccteam/httpio/commit/bf9791fad218e3d0540d0b0f18835faf12ea36dd))

## [0.7.17](https://github.com/cccteam/httpio/compare/v0.7.16...v0.7.17) (2026-07-31)


### Code Upgrade

* go deps ([#135](https://github.com/cccteam/httpio/issues/135)) ([4096582](https://github.com/cccteam/httpio/commit/4096582ab69d6c57b2546a40f30780cd4ad2b914))

## [0.7.16](https://github.com/cccteam/httpio/compare/v0.7.15...v0.7.16) (2026-07-14)


### Code Upgrade

* go 1.26.4 =&gt; 1.26.5 ([#132](https://github.com/cccteam/httpio/issues/132)) ([14be83d](https://github.com/cccteam/httpio/commit/14be83db5b62171305780f25b5d6e615f76e6930))

## [0.7.15](https://github.com/cccteam/httpio/compare/v0.7.14...v0.7.15) (2026-06-05)


### Code Upgrade

* go 1.26.3 =&gt; 1.26.4 ([#129](https://github.com/cccteam/httpio/issues/129)) ([0b4400b](https://github.com/cccteam/httpio/commit/0b4400b6ba61c29e67fdbe17cc439ff4ce0394a1))

## [0.7.14](https://github.com/cccteam/httpio/compare/v0.7.13...v0.7.14) (2026-05-26)


### Features

* Log client disconnects as ClientClosedRequest (499) instead of InternalServerError (500) ([#124](https://github.com/cccteam/httpio/issues/124)) ([c8bc9f8](https://github.com/cccteam/httpio/commit/c8bc9f8a9ccaf72024538bf2dbfa15b5673b6e19))

## [0.7.13](https://github.com/cccteam/httpio/compare/v0.7.12...v0.7.13) (2026-05-18)


### Features

* Add more http codes ([#122](https://github.com/cccteam/httpio/issues/122)) ([4d35234](https://github.com/cccteam/httpio/commit/4d352340cbcd0e741d4b01f9a7669c200696c84d))

## [0.7.12](https://github.com/cccteam/httpio/compare/v0.7.11...v0.7.12) (2026-05-11)


### Code Upgrade

* go 1.26.2 =&gt; 1.26.3 ([#120](https://github.com/cccteam/httpio/issues/120)) ([fe738e2](https://github.com/cccteam/httpio/commit/fe738e2f27a2cc0042be7a1a93f82acd2175a795))

## [0.7.11](https://github.com/cccteam/httpio/compare/v0.7.10...v0.7.11) (2026-04-26)


### Features

* Add more http codes ([#118](https://github.com/cccteam/httpio/issues/118)) ([da99754](https://github.com/cccteam/httpio/commit/da997540020bc2dba1fef7dc8ac64b11ad61037c))


### Bug Fixes

* address active Trivy incident ([#113](https://github.com/cccteam/httpio/issues/113)) ([dfc7d38](https://github.com/cccteam/httpio/commit/dfc7d3800868e6ca07145768ef485646d10e0e20))


### Code Upgrade

* Upgrade Go to 1.26.2 and bump all dependencies ([#117](https://github.com/cccteam/httpio/issues/117)) ([1906918](https://github.com/cccteam/httpio/commit/1906918eb45bbb6bace1f948db212ef568cba255))

## [0.7.10](https://github.com/cccteam/httpio/compare/v0.7.9...v0.7.10) (2026-03-16)


### Features

* Upgrade Go to 1.25.8 ([1a110c9](https://github.com/cccteam/httpio/commit/1a110c943eeb9369864124231c4e1d34384e3a56))

## [0.7.9](https://github.com/cccteam/httpio/compare/v0.7.8...v0.7.9) (2025-12-13)


### Code Upgrade

* Go packages and CI/CD ([#105](https://github.com/cccteam/httpio/issues/105)) ([2f0589f](https://github.com/cccteam/httpio/commit/2f0589fd757b3161b70d0a4e0ba97690c33d08ea))

## [0.7.8](https://github.com/cccteam/httpio/compare/v0.7.7...v0.7.8) (2025-07-14)


### Features

* Add support for named types where underlying type is already supported ([#101](https://github.com/cccteam/httpio/issues/101)) ([13acc71](https://github.com/cccteam/httpio/commit/13acc717a952f3f94aba3ae3c38063a28b3fd083))

## [0.7.7](https://github.com/cccteam/httpio/compare/v0.7.6...v0.7.7) (2025-02-12)


### Code Upgrade

* go dependencies ([#99](https://github.com/cccteam/httpio/issues/99)) ([895caf8](https://github.com/cccteam/httpio/commit/895caf8af18e82b81e96e0860ce910d83730e3a2))

## [0.7.6](https://github.com/cccteam/httpio/compare/v0.7.5...v0.7.6) (2025-01-30)


### Code Upgrade

* Upgrade go dependencies to resolve GO-2025-3420 ([#94](https://github.com/cccteam/httpio/issues/94)) ([d14321e](https://github.com/cccteam/httpio/commit/d14321e8645d7fca962b621d966b080d7e9aeb7f))

## [0.7.5](https://github.com/cccteam/httpio/compare/v0.7.4...v0.7.5) (2024-12-17)


### Code Refactoring

* Move decoders into the resource package ([#91](https://github.com/cccteam/httpio/issues/91)) ([78d7c7f](https://github.com/cccteam/httpio/commit/78d7c7fdf07fc6a50d39c1dbaec882a4677d777d))

## [0.7.4](https://github.com/cccteam/httpio/compare/v0.7.3...v0.7.4) (2024-12-05)


### Features

* Implement a Query Decoder ([#89](https://github.com/cccteam/httpio/issues/89)) ([96ece81](https://github.com/cccteam/httpio/commit/96ece81c9ace31c3470ecea54e69c18ae678d0d6))

## [0.7.3](https://github.com/cccteam/httpio/compare/v0.7.2...v0.7.3) (2024-11-22)


### Bug Fixes

* Add changes to patchset in struct field order ([#87](https://github.com/cccteam/httpio/issues/87)) ([8032734](https://github.com/cccteam/httpio/commit/8032734da2938d82b09eb1e4a4360e24bd0c51f6))

## [0.7.2](https://github.com/cccteam/httpio/compare/v0.7.1...v0.7.2) (2024-11-21)


### Bug Fixes

* Fix validation bug where validatorFunc was lost on upgrade to permission checker ([#85](https://github.com/cccteam/httpio/issues/85)) ([600e8ff](https://github.com/cccteam/httpio/commit/600e8ff3f62a34e6a73c07aed63b61a9c2fb3d72))

## [0.7.1](https://github.com/cccteam/httpio/compare/v0.7.0...v0.7.1) (2024-11-16)


### Features

* Too Many Requests 429 ([#83](https://github.com/cccteam/httpio/issues/83)) ([dae8877](https://github.com/cccteam/httpio/commit/dae88778d624ae0545754e81a61a19b0f0b48269))


### Code Refactoring

* Refactor Requests to Operations and consolidate decoders ([#82](https://github.com/cccteam/httpio/issues/82)) ([04e381e](https://github.com/cccteam/httpio/commit/04e381e35e371860d1f42aef6f4a436951a345ec))

## [0.7.0](https://github.com/cccteam/httpio/compare/v0.6.4...v0.7.0) (2024-11-09)


### ⚠ BREAKING CHANGES

* Add pattern matching to Requests() ([#80](https://github.com/cccteam/httpio/issues/80))

### Features

* Add pattern matching to Requests() ([#80](https://github.com/cccteam/httpio/issues/80)) ([bf2d1c9](https://github.com/cccteam/httpio/commit/bf2d1c95666758adc9afb17b363820013d823004))

## [0.6.4](https://github.com/cccteam/httpio/compare/v0.6.3...v0.6.4) (2024-11-09)


### Features

* Support atomic operations across create update delete operations ([#78](https://github.com/cccteam/httpio/issues/78)) ([57e6c45](https://github.com/cccteam/httpio/commit/57e6c45ec949aad65fbb14e03a379b9a1554e8c3))


### Code Refactoring

* Rename CustomDecoderWithPermissionChecker -&gt; StructDecoderWithPermissionChecker ([#78](https://github.com/cccteam/httpio/issues/78)) ([57e6c45](https://github.com/cccteam/httpio/commit/57e6c45ec949aad65fbb14e03a379b9a1554e8c3))

## [0.6.3](https://github.com/cccteam/httpio/compare/v0.6.2...v0.6.3) (2024-10-26)


### Bug Fixes

* Handle partial validation for Patches ([#76](https://github.com/cccteam/httpio/issues/76)) ([cc51d86](https://github.com/cccteam/httpio/commit/cc51d862894686eb8dba34f962835eac8326ef2e))

## [0.6.2](https://github.com/cccteam/httpio/compare/v0.6.1...v0.6.2) (2024-10-23)


### Bug Fixes

* Fix bug where messages were lost when only a msg existed in wrapped err ([#74](https://github.com/cccteam/httpio/issues/74)) ([7103595](https://github.com/cccteam/httpio/commit/71035954785a2a26d4cc1760443d16b2bf107273))

## [0.6.1](https://github.com/cccteam/httpio/compare/v0.6.0...v0.6.1) (2024-10-23)


### Code Upgrade

* Dependency updates ([#72](https://github.com/cccteam/httpio/issues/72)) ([23dff62](https://github.com/cccteam/httpio/commit/23dff62ebd7e83999ba4e49c619dd79fc8fbb50c))

## [0.6.0](https://github.com/cccteam/httpio/compare/v0.5.1...v0.6.0) (2024-10-23)


### ⚠ BREAKING CHANGES

* Removed support for generic patchset ([#70](https://github.com/cccteam/httpio/issues/70))

### Features

* Added support for generic named patchsets ([#70](https://github.com/cccteam/httpio/issues/70)) ([3e67c62](https://github.com/cccteam/httpio/commit/3e67c623b0ef83eb534eae8534880055a8ed9ab9))
* Removed support for generic patchset ([#70](https://github.com/cccteam/httpio/issues/70)) ([3e67c62](https://github.com/cccteam/httpio/commit/3e67c623b0ef83eb534eae8534880055a8ed9ab9))

## [0.5.1](https://github.com/cccteam/httpio/compare/v0.5.0...v0.5.1) (2024-10-16)


### Bug Fixes

* Reclassify decode failure to Client error instead of Server error ([#68](https://github.com/cccteam/httpio/issues/68)) ([411566f](https://github.com/cccteam/httpio/commit/411566fa8fcec8893ab5a7e6bbc4843d36ab8e8b))

## [0.5.0](https://github.com/cccteam/httpio/compare/v0.4.1...v0.5.0) (2024-10-02)


### ⚠ BREAKING CHANGES

* Move packages out of httpio ([#63](https://github.com/cccteam/httpio/issues/63))

### Features

* Move packages out of httpio ([#63](https://github.com/cccteam/httpio/issues/63)) ([ca71b41](https://github.com/cccteam/httpio/commit/ca71b413f8df3ea24dde7f15d0b40ad355414a73))


### Code Refactoring

* Update for new types from resourceset package ([#63](https://github.com/cccteam/httpio/issues/63)) ([ca71b41](https://github.com/cccteam/httpio/commit/ca71b413f8df3ea24dde7f15d0b40ad355414a73))

## [0.4.1](https://github.com/cccteam/httpio/compare/v0.4.0...v0.4.1) (2024-09-23)


### Features

* Enhance read performance using tee reader ([#61](https://github.com/cccteam/httpio/issues/61)) ([5d2c58e](https://github.com/cccteam/httpio/commit/5d2c58e33a54fafcbc9c0dd23a0519327e8aa7b6))
* Implement columnset package ([#61](https://github.com/cccteam/httpio/issues/61)) ([5d2c58e](https://github.com/cccteam/httpio/commit/5d2c58e33a54fafcbc9c0dd23a0519327e8aa7b6))


### Bug Fixes

* Fix bug in Decoder permission checking ([#61](https://github.com/cccteam/httpio/issues/61)) ([5d2c58e](https://github.com/cccteam/httpio/commit/5d2c58e33a54fafcbc9c0dd23a0519327e8aa7b6))

## [0.4.0](https://github.com/cccteam/httpio/compare/v0.3.1...v0.4.0) (2024-09-17)


### ⚠ BREAKING CHANGES

* Fix Enforcer interface caused by breaking change in implementation package ([#60](https://github.com/cccteam/httpio/issues/60))

### Features

* Match Column sort to Struct field order. ([#58](https://github.com/cccteam/httpio/issues/58)) ([568bf2b](https://github.com/cccteam/httpio/commit/568bf2b84f18280c990fd72e228ad67d40c7f584))


### Bug Fixes

* Fix Enforcer interface caused by breaking change in implementation package ([#60](https://github.com/cccteam/httpio/issues/60)) ([be1efc4](https://github.com/cccteam/httpio/commit/be1efc449544a6717f356926a51508b8751cde44))


### Code Refactoring

* Move resourceset package to this repository ([#60](https://github.com/cccteam/httpio/issues/60)) ([be1efc4](https://github.com/cccteam/httpio/commit/be1efc449544a6717f356926a51508b8751cde44))
* Remove patcher to a different repository ([#60](https://github.com/cccteam/httpio/issues/60)) ([be1efc4](https://github.com/cccteam/httpio/commit/be1efc449544a6717f356926a51508b8751cde44))
* Rename patching package to patchset ([#60](https://github.com/cccteam/httpio/issues/60)) ([be1efc4](https://github.com/cccteam/httpio/commit/be1efc449544a6717f356926a51508b8751cde44))

## [0.3.1](https://github.com/cccteam/httpio/compare/v0.3.0...v0.3.1) (2024-09-11)


### Features

* **patching:** Implement Column rendering for patchset ([#56](https://github.com/cccteam/httpio/issues/56)) ([9bedabd](https://github.com/cccteam/httpio/commit/9bedabd62b3a923c2f5a6655534e51efc187d3e3))
* **patching:** Implement Primary Key handling ([#56](https://github.com/cccteam/httpio/issues/56)) ([9bedabd](https://github.com/cccteam/httpio/commit/9bedabd62b3a923c2f5a6655534e51efc187d3e3))

## [0.3.0](https://github.com/cccteam/httpio/compare/v0.2.5...v0.3.0) (2024-08-30)


### ⚠ BREAKING CHANGES

* Replaced Decoder with a new Generic Decoder that supports PatchSets and permission enforcement (50)

### Features

* Add Log function ([#49](https://github.com/cccteam/httpio/issues/49)) ([4d6dfda](https://github.com/cccteam/httpio/commit/4d6dfdad92a8e33ab67987c53c1d058505ec7ac7))
* Implement a new generic Decoder (50) ([c9a38bd](https://github.com/cccteam/httpio/commit/c9a38bd0fe856c0cc1fe0c0256eba35ae4fa3ac2))
* Replaced Decoder with a new Generic Decoder that supports PatchSets and permission enforcement (50) ([c9a38bd](https://github.com/cccteam/httpio/commit/c9a38bd0fe856c0cc1fe0c0256eba35ae4fa3ac2))


### Bug Fixes

* Fix bugs in Diff method of the Patcher ([#53](https://github.com/cccteam/httpio/issues/53)) ([4baa421](https://github.com/cccteam/httpio/commit/4baa421a0efc5b4c75238eb9eb8f36fd2b36c6d3))

## [0.2.5](https://github.com/cccteam/httpio/compare/v0.2.4...v0.2.5) (2024-07-03)


### Code Upgrade

* Update Go version to 1.22.5 to address GO-2024-2963 ([#47](https://github.com/cccteam/httpio/issues/47)) ([531f9c9](https://github.com/cccteam/httpio/commit/531f9c93aea98158deeef60cc361a6889ee32e00))
* Update workflows and add semantic pull request workflow (39) ([e3cd9d8](https://github.com/cccteam/httpio/commit/e3cd9d8216fb0cc1e211670405f6089a611edd77))

## [0.2.4](https://github.com/cccteam/httpio/compare/v0.2.3...v0.2.4) (2024-06-10)


### Code Upgrade

* Go version 1.22.3 and dependencies ([#37](https://github.com/cccteam/httpio/issues/37)) ([3ae6b17](https://github.com/cccteam/httpio/commit/3ae6b174343d38a13d9a2e411ed9b29ba806d197))
* Go version 1.22.4 for vulnerability GO-2024-2887 ([#43](https://github.com/cccteam/httpio/issues/43)) ([33ef042](https://github.com/cccteam/httpio/commit/33ef042f727f84ad94fe777f3b21685880663756))

## [0.2.3](https://github.com/cccteam/httpio/compare/v0.2.2...v0.2.3) (2024-04-05)


### Code Upgrade

* Upgrade to go1.22.2 and x/net to v0.24 (fix vulnerabilities) ([#33](https://github.com/cccteam/httpio/issues/33)) ([03ec4bb](https://github.com/cccteam/httpio/commit/03ec4bbbf06ff25a4678550cb6cedc0e8de289a7))

## [0.2.2](https://github.com/cccteam/httpio/compare/v0.2.1...v0.2.2) (2024-03-30)


### Bug Fixes

* Bug in response when no message is specified ([#28](https://github.com/cccteam/httpio/issues/28)) ([0f2172e](https://github.com/cccteam/httpio/commit/0f2172ec726d01caa5ada6a8d6e1ed40da34f709))

## [0.2.1](https://github.com/cccteam/httpio/compare/v0.2.0...v0.2.1) (2024-03-07)


### Code Upgrade

* Go version 1.22.1 and dependencies ([#26](https://github.com/cccteam/httpio/issues/26)) ([5321011](https://github.com/cccteam/httpio/commit/53210113b126bf8778b29ef85832edf712930863))

## [0.2.0](https://github.com/cccteam/httpio/compare/v0.1.1...v0.2.0) (2024-02-24)


### ⚠ BREAKING CHANGES

* Encoder methods were refactored ([#21](https://github.com/cccteam/httpio/issues/21))

### Features

* Add client error message handling ([#21](https://github.com/cccteam/httpio/issues/21)) ([64b2edb](https://github.com/cccteam/httpio/commit/64b2edb7de7ae9b2b1a3a07df01cfc1d8ec81e6d))


### Code Refactoring

* Encoder methods were refactored ([#21](https://github.com/cccteam/httpio/issues/21)) ([64b2edb](https://github.com/cccteam/httpio/commit/64b2edb7de7ae9b2b1a3a07df01cfc1d8ec81e6d))

## [0.1.1](https://github.com/cccteam/httpio/compare/v0.1.0...v0.1.1) (2023-11-28)


### Features

* Add support for encoding.TextUnmarshaler interface ([#17](https://github.com/cccteam/httpio/issues/17)) ([8ca0b51](https://github.com/cccteam/httpio/commit/8ca0b51652f6887c70751296f9fd3076b9cdebfc))

## [0.1.0](https://github.com/cccteam/httpio/compare/v0.0.2...v0.1.0) (2023-08-08)


### ⚠ BREAKING CHANGES

* Change the parameter order to align with other packages with similar api

### Features

* Add UUID Parameter support ([#13](https://github.com/cccteam/httpio/issues/13)) ([6e880fc](https://github.com/cccteam/httpio/commit/6e880fc72ac958b41c3ea1e9f8676aeccf97eec9))


### Code Refactoring

* Change the parameter order to align with other packages with similar api ([92469f6](https://github.com/cccteam/httpio/commit/92469f6abd451b92a10a3bc51dc235cf5daf85df))

## [0.0.2](https://github.com/cccteam/httpio/compare/v0.0.1...v0.0.2) (2023-07-07)


### Features

* chi UrlParam type parsing ([#10](https://github.com/cccteam/httpio/issues/10)) ([c2ba993](https://github.com/cccteam/httpio/commit/c2ba9931905d3e9894b9c63821aaf39e696d69fd))

## [0.0.1](https://github.com/cccteam/httpio/compare/v0.0.2...v0.0.1) (2023-05-25)


### Features

* Add additional unit tests and change decoder interface ([#5](https://github.com/cccteam/httpio/issues/5)) ([3f16dc5](https://github.com/cccteam/httpio/commit/3f16dc5c19168790261a8ccfaaf4118b310c4219))


### Continuous Integration

* Add missing manifest file ([63c78c2](https://github.com/cccteam/httpio/commit/63c78c20b2d88d15343af8865f3fe9da316bb9f7))

## [0.0.2](https://github.com/cccteam/httpio/compare/httpio-v0.0.1...httpio-v0.0.2) (2023-05-24)


### Features

* Add additional unit tests and change decoder interface ([#5](https://github.com/cccteam/httpio/issues/5)) ([3f16dc5](https://github.com/cccteam/httpio/commit/3f16dc5c19168790261a8ccfaaf4118b310c4219))

## 0.0.1 (2023-05-19)


### Continuous Integration

* Add missing manifest file ([63c78c2](https://github.com/cccteam/httpio/commit/63c78c20b2d88d15343af8865f3fe9da316bb9f7))
