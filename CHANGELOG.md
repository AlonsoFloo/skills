# Changelog

## [2.14.0](https://github.com/AlonsoFloo/skills/compare/v2.13.1...v2.14.0) (2027-01-01)


### Features

* **skills:** AI. add duplication, abstraction and failing-test rules ([#127](https://github.com/AlonsoFloo/skills/issues/127)) (@AlonsoFloo) ([cfd403b](https://github.com/AlonsoFloo/skills/commit/cfd403b3f3558e73f7111141eaa2fc246af3c17b))


### Bug Fixes

* **floo-conventional-comments:** AI. rename refrences folder to references ([#126](https://github.com/AlonsoFloo/skills/issues/126)) (@AlonsoFloo) ([c6f1fd7](https://github.com/AlonsoFloo/skills/commit/c6f1fd7eedaa1bdd9c7f7d7e895f781a5e0a59a6))
* **skills:** AI. ignore packages inside skill folders in Renovate template ([#129](https://github.com/AlonsoFloo/skills/issues/129)) (@AlonsoFloo) ([23cc83b](https://github.com/AlonsoFloo/skills/commit/23cc83becbd7f15a4573da618108c8a0fe011f27))

## [2.13.1](https://github.com/AlonsoFloo/skills/compare/v2.13.0...v2.13.1) (2026-12-29)


### Bug Fixes

* **boilerplategit:** AI. stop cancelled checks from blocking Renovate automerge ([#124](https://github.com/AlonsoFloo/skills/issues/124)) (@AlonsoFloo) ([5cd9175](https://github.com/AlonsoFloo/skills/commit/5cd91756418ed37fb0e489b244bcab2dcd684c0a))

## [2.13.0](https://github.com/AlonsoFloo/skills/compare/v2.12.1...v2.13.0) (2026-12-28)


### Features

* **apm:** AI. add github-actions-hardening skill ([#113](https://github.com/AlonsoFloo/skills/issues/113)) (@AlonsoFloo) ([58e5f24](https://github.com/AlonsoFloo/skills/commit/58e5f24c431d841d8b17bb8dd227928c8b669685))
* **boilerplate:** AI. skip release-please on Vercel repositories ([#118](https://github.com/AlonsoFloo/skills/issues/118)) (@AlonsoFloo) ([6773f2a](https://github.com/AlonsoFloo/skills/commit/6773f2ae22336a8a44c96439bab46bb8def7ca04))


### Bug Fixes

* **prompts:** AI. use exact agent names Floo-Coder and Floo-DevOps ([#110](https://github.com/AlonsoFloo/skills/issues/110)) (@AlonsoFloo) ([bf0b5a8](https://github.com/AlonsoFloo/skills/commit/bf0b5a8ce3e9351b3dfa71ccb4629b48c2e30475))
* **renovate:** AI. stop pinning asdf tool versions to digests in the boilerplate ([#117](https://github.com/AlonsoFloo/skills/issues/117)) (@AlonsoFloo) ([43d5ec3](https://github.com/AlonsoFloo/skills/commit/43d5ec39bf6f8c39815b34e513a3f2067b6acc87))

## [2.12.1](https://github.com/AlonsoFloo/skills/compare/v2.12.0...v2.12.1) (2026-12-08)


### Bug Fixes

* **apm:** AI. deploy Kotlin skills loose so claude.ai marketplace sync works ([#109](https://github.com/AlonsoFloo/skills/issues/109)) ([8193681](https://github.com/AlonsoFloo/skills/commit/819368178d747204d9b24da222346ba26f9c4857))
* **ci:** AI. install APM dependencies before packing the release ([#107](https://github.com/AlonsoFloo/skills/issues/107)) ([63129a2](https://github.com/AlonsoFloo/skills/commit/63129a2a3ea723dfe66accdd21d8d19a21a770e3))

## [2.12.0](https://github.com/AlonsoFloo/skills/compare/v2.11.3...v2.12.0) (2026-12-08)


### Features

* **deps:** Pin dependencies and update ([#77](https://github.com/AlonsoFloo/skills/issues/77)) ([d016cb5](https://github.com/AlonsoFloo/skills/commit/d016cb5f4186fe94ad303bf8e8bd3aed349e4ddc))

## [2.11.3](https://github.com/AlonsoFloo/skills/compare/v2.11.2...v2.11.3) (2026-12-08)


### Bug Fixes

* **apm:** AI. install Kotlin as a native plugin and ship .agents/skills for APM 0.39.0 ([#103](https://github.com/AlonsoFloo/skills/issues/103)) ([3a95002](https://github.com/AlonsoFloo/skills/commit/3a950020c2431b0ee07abac18ec68dd33771d765))

## [2.11.2](https://github.com/AlonsoFloo/skills/compare/v2.11.1...v2.11.2) (2026-11-22)


### Bug Fixes

* **apm:** AI. depend on the kotlin-agent-skills plugin folder ([#102](https://github.com/AlonsoFloo/skills/issues/102)) ([9ec4ca2](https://github.com/AlonsoFloo/skills/commit/9ec4ca2257432967463b2e094f15b9f46682ee14))
* **devops-craftsmanship:** AI. require full tag comment on SHA-pinned actions ([#101](https://github.com/AlonsoFloo/skills/issues/101)) ([f70af82](https://github.com/AlonsoFloo/skills/commit/f70af82878c6fe4e2def0aed0e110a4158d4ac41))
* **renovate:** AI. replace invalid pip manager with pip_requirements ([#97](https://github.com/AlonsoFloo/skills/issues/97)) ([68c74d4](https://github.com/AlonsoFloo/skills/commit/68c74d4cd3a8b4c1573c49e7259cfc3a75884b61))

## [2.11.1](https://github.com/AlonsoFloo/skills/compare/v2.11.0...v2.11.1) (2026-11-16)


### Bug Fixes

* **devops-craftsmanship:** AI. stop AI commit examples claiming a human review ([#93](https://github.com/AlonsoFloo/skills/issues/93)) ([fd079da](https://github.com/AlonsoFloo/skills/commit/fd079da167d23f0c6a5a2e3823d2c66e0b054e2d))

## [2.11.0](https://github.com/AlonsoFloo/skills/compare/v2.10.0...v2.11.0) (2026-11-12)


### Features

* **apm:** Force update all APMs ([#86](https://github.com/AlonsoFloo/skills/issues/86)) ([2f18089](https://github.com/AlonsoFloo/skills/commit/2f18089f0cc16079a6905c5427c11d74a3722e44))
* **apm:** Replace skydoves skills with android jetpack-compose-performance ([#88](https://github.com/AlonsoFloo/skills/issues/88)) ([af97691](https://github.com/AlonsoFloo/skills/commit/af9769192debbd4695ad6cf291f87205998196ec))
* **code-review:** Walk every craftsmanship rule and keep only high-value findings ([#89](https://github.com/AlonsoFloo/skills/issues/89)) ([04c5ddc](https://github.com/AlonsoFloo/skills/commit/04c5ddcf726fbfb0cb1a6d6ecf31e8a723d28396))
* **craftsmanship:** Forbid top-level or widened functions exposed only for tests ([#90](https://github.com/AlonsoFloo/skills/issues/90)) ([b431196](https://github.com/AlonsoFloo/skills/commit/b43119691743ff060000aedd7d4e220be98b2ad2))
* **review:** Split review into bug, security and quality passes ([#91](https://github.com/AlonsoFloo/skills/issues/91)) ([a4e45d3](https://github.com/AlonsoFloo/skills/commit/a4e45d3367084c636d5c56670db742c652d08801))
* **skills:** Add android-cli skill from android/skills v1.0.21 ([#84](https://github.com/AlonsoFloo/skills/issues/84)) ([e424177](https://github.com/AlonsoFloo/skills/commit/e42417790aed00ab4eb83a2c44d4b6b526894f95))


### Bug Fixes

* **apm:** Drop grill-me duplicate of grilling ([#87](https://github.com/AlonsoFloo/skills/issues/87)) ([6c55e11](https://github.com/AlonsoFloo/skills/commit/6c55e11ff05a61a311b6c8629f6ef774465e9fc2))

## [2.10.0](https://github.com/AlonsoFloo/skills/compare/v2.9.3...v2.10.0) (2026-11-03)


### Features

* **skills:** Add floo-code-review-and-quality skill and floo-run-pr-review command ([#81](https://github.com/AlonsoFloo/skills/issues/81)) ([7f47e28](https://github.com/AlonsoFloo/skills/commit/7f47e28f5ff17225f0acab7a7af3bc306020ad1f))

## [2.9.3](https://github.com/AlonsoFloo/skills/compare/v2.9.2...v2.9.3) (2026-11-02)


### Bug Fixes

* **apm:** Restore dependency skills deleted by APM 0.35.0 ([#76](https://github.com/AlonsoFloo/skills/issues/76)) ([cc5d960](https://github.com/AlonsoFloo/skills/commit/cc5d9608afa19eadc8ab5d02346bbefa8c44379d))

## [2.9.2](https://github.com/AlonsoFloo/skills/compare/v2.9.1...v2.9.2) (2026-10-19)


### Bug Fixes

* **floo-boilerplategit:** Split automerge-eligible Renovate updates into their own groups ([#69](https://github.com/AlonsoFloo/skills/issues/69)) ([479128c](https://github.com/AlonsoFloo/skills/commit/479128cbd1d789885d8da6331c0ce4d72377752f))

## [2.9.1](https://github.com/AlonsoFloo/skills/compare/v2.9.0...v2.9.1) (2026-10-17)


### Bug Fixes

* **floo-boilerplategit:** Align apm.yml template targets with root config ([#67](https://github.com/AlonsoFloo/skills/issues/67)) ([0b7f6c6](https://github.com/AlonsoFloo/skills/commit/0b7f6c6c8918eb6577c8c330f89078abb4fe0fc2))

## [2.9.0](https://github.com/AlonsoFloo/skills/compare/v2.8.1...v2.9.0) (2026-10-16)


### Features

* **agents:** AI. allow commit and push in cloud agent sessions ([#65](https://github.com/AlonsoFloo/skills/issues/65)) ([14ff884](https://github.com/AlonsoFloo/skills/commit/14ff884b0956a59380049e56ce29c3ad4e91cc75))
* **floo-software-craftsmanship:** Add rule 13 on structured concurrency over callbacks ([#66](https://github.com/AlonsoFloo/skills/issues/66)) ([7c576c3](https://github.com/AlonsoFloo/skills/commit/7c576c30b0a0765b84e19232d48e4deb5363cf7b))
* **skills:** Add floo-data2viz skill ([#62](https://github.com/AlonsoFloo/skills/issues/62)) ([d41e855](https://github.com/AlonsoFloo/skills/commit/d41e8558a0384182431e6827124c7b63a6014bf9))
* **skills:** AI. split craftsmanship examples into one file per rule ([#64](https://github.com/AlonsoFloo/skills/issues/64)) ([9fa7fe1](https://github.com/AlonsoFloo/skills/commit/9fa7fe1c45e0fa0288ff37f42ae36c8c553a3211))

## [2.8.1](https://github.com/AlonsoFloo/skills/compare/v2.8.0...v2.8.1) (2026-10-11)


### Bug Fixes

* **floo-run-boilerplategit:** Rename boilerplategit command to avoid skill name collision ([#58](https://github.com/AlonsoFloo/skills/issues/58)) ([3a431ab](https://github.com/AlonsoFloo/skills/commit/3a431abb9ed604dcf633e04a3c3264b05d4d7943))

## [2.8.0](https://github.com/AlonsoFloo/skills/compare/v2.7.0...v2.8.0) (2026-10-11)


### Features

* Added claude plugins ([#55](https://github.com/AlonsoFloo/skills/issues/55)) ([c6b9f25](https://github.com/AlonsoFloo/skills/commit/c6b9f25fcd917213b5678c7a954956f635e81c79))
* Added marketplace with source and skill ([#56](https://github.com/AlonsoFloo/skills/issues/56)) ([8191182](https://github.com/AlonsoFloo/skills/commit/819118286074a3f9847c1db96456c546e45864c8))
* **claude:** Declared the skills and agents now ([70653da](https://github.com/AlonsoFloo/skills/commit/70653da8f756956901cb93b6548d9db5c89377cd))
* **flo-boilerplategit:** Improved automerge ([920df0e](https://github.com/AlonsoFloo/skills/commit/920df0ed1e83923dc18184c0f533fd61d6ba879f))
* **skills:** Renmaed skills with floo ([#57](https://github.com/AlonsoFloo/skills/issues/57)) ([128226d](https://github.com/AlonsoFloo/skills/commit/128226d51b625edf1d0cfe96dc62db386a4a6df4))

## [2.7.0](https://github.com/AlonsoFloo/skills/compare/v2.6.0...v2.7.0) (2026-10-03)


### Features

* **flo-boilerplategit:** Added APM in boilerplate ([#52](https://github.com/AlonsoFloo/skills/issues/52)) ([e02bcf6](https://github.com/AlonsoFloo/skills/commit/e02bcf684cc18f52e60d03a9df7184dc31f67fb5))

## [2.6.0](https://github.com/AlonsoFloo/skills/compare/v2.5.1...v2.6.0) (2026-09-13)


### Features

* **flo-ios-craftsmanship:** Added  [@inline](https://github.com/inline) specificatiions ([28a59b0](https://github.com/AlonsoFloo/skills/commit/28a59b0c9bb5108bd0054ae4c3829c6deb02a989))
* **SKILL:** Added android new android skill android/skills/identity/restore-credentials ([#43](https://github.com/AlonsoFloo/skills/issues/43)) ([9e77b3d](https://github.com/AlonsoFloo/skills/commit/9e77b3de07c1db9f9fed31501408458727d10bd7))
* **SKILL:** Added iOS SwiftUI Skill AvdLee/SwiftUI-Agent-Skill ([e89d714](https://github.com/AlonsoFloo/skills/commit/e89d714f8f813b491aa5f0a1e529ad05213b355a))

## [2.5.1](https://github.com/AlonsoFloo/skills/compare/v2.5.0...v2.5.1) (2026-09-06)


### Bug Fixes

* **apm:** APM drifts ([7969954](https://github.com/AlonsoFloo/skills/commit/7969954b2a875f2686b1dd4af4999d1f49d76dcf))
* **apm:** APM drifts 2 ([ffac755](https://github.com/AlonsoFloo/skills/commit/ffac7554678f2c27ae617ca3c371737b145a47f6))
* **apm:** Imrpoved definition after 0.29.1 update ([1b54040](https://github.com/AlonsoFloo/skills/commit/1b5404005be2a812878df7d78ad30b2a61c2d0be))
* **apm:** Updated config for apm 0.29.1 ([a0f7834](https://github.com/AlonsoFloo/skills/commit/a0f78348937da0626db5c512150021ea2ac640de))
* **flo-boilerplategit:** Improved pre-commit pr checks ([176fc93](https://github.com/AlonsoFloo/skills/commit/176fc9337de69e1b852f2a7f6f125af9ac6b8af2))
* **flo-boilerplategit:** Removed duplicate definition of the workflow precommit in reference ([3083f3e](https://github.com/AlonsoFloo/skills/commit/3083f3ec6f649822e8e514ef6340f8e4b9becffe))

## [2.5.0](https://github.com/AlonsoFloo/skills/compare/v2.4.1...v2.5.0) (2026-09-05)


### Features

* **SKILL:** Added several skills of mattpocock/skills ([e7ce839](https://github.com/AlonsoFloo/skills/commit/e7ce839398314711ae5ad1bcd853e27bb1f3569a))


### Bug Fixes

* **flo-boilerplategit:** Updated ReleasePlease reference for better changelog ([93f4d2a](https://github.com/AlonsoFloo/skills/commit/93f4d2a5de5a0737e829c3ac5662aa4a09003974))
* **renovate:** Renovate cannot pin digest with branch refs, so I removed the pin ([c9fa28c](https://github.com/AlonsoFloo/skills/commit/c9fa28c3e2ac1d41f407933f6c90a8eae53adc83))
* **renovate:** Trying several format for apm manager ([dbec315](https://github.com/AlonsoFloo/skills/commit/dbec31545cd44f77acb9ca6526136a7a191ab46c))
* **renovate:** Updating format of apm.yml for renovate apm manager ([3aa31d2](https://github.com/AlonsoFloo/skills/commit/3aa31d23931e05f73266c0328657dc4966396a67))

## [2.4.1](https://github.com/AlonsoFloo/skills/compare/v2.4.0...v2.4.1) (2026-09-03)


### Bug Fixes

* **apm:** incorrect spacing in file ([f0dadec](https://github.com/AlonsoFloo/skills/commit/f0dadece0499e0e33c91121f0fc441c9fe597be6))
* **boilerplategit:** Added more exclusion for apm generated file ([33fb0e5](https://github.com/AlonsoFloo/skills/commit/33fb0e55d07084104a300558fd4ae09845487571))

## [2.4.0](https://github.com/AlonsoFloo/skills/compare/v2.3.8...v2.4.0) (2026-09-03)


### Features

* **apm:** Following full APM package specification to avoid conflicts ([#37](https://github.com/AlonsoFloo/skills/issues/37)) ([082dd81](https://github.com/AlonsoFloo/skills/commit/082dd811fffba4e3cfb09caa29f7911cf90f9435))
* **boilerplategit:** Updated reference of renovate with new config ([a6ab5c2](https://github.com/AlonsoFloo/skills/commit/a6ab5c2b7ad9ab11887bb24a2f876b43ba53d4e9))

## [2.3.8](https://github.com/AlonsoFloo/skills/compare/v2.3.7...v2.3.8) (2026-08-30)


### Bug Fixes

* **apm:** Agentic format is not supproted yet, packing in plugin normal ([060b460](https://github.com/AlonsoFloo/skills/commit/060b460cbf184dd8f729c684fe6624b502821592))

## [2.3.7](https://github.com/AlonsoFloo/skills/compare/v2.3.6...v2.3.7) (2026-08-30)


### Bug Fixes

* **apm:** latest version of APM with agent plugin of SwiftConcurency ([b678e19](https://github.com/AlonsoFloo/skills/commit/b678e19dc4956aab2eddea6e07f2d4239e86a3db))
* **github:** Updated release with apm pack and zip ([a89b0a3](https://github.com/AlonsoFloo/skills/commit/a89b0a3ae3851191802114ee9a3fa2430f12670a))
* **SKILL_Swift-Concurency:** Reverted to 2.1.1 package ([2aad9ad](https://github.com/AlonsoFloo/skills/commit/2aad9adfb4b4470f050f2195f30d0c0835074b34))

## [2.3.6](https://github.com/AlonsoFloo/skills/compare/v2.3.5...v2.3.6) (2026-08-29)


### Bug Fixes

* **github:** Updated release asset trigger ([4e4c1d7](https://github.com/AlonsoFloo/skills/commit/4e4c1d7290bc718f517524f76a1dc8868954f705))

## [2.3.5](https://github.com/AlonsoFloo/skills/compare/v2.3.4...v2.3.5) (2026-08-29)


### Bug Fixes

* **github:** Updated release asset trigger ([b3228e9](https://github.com/AlonsoFloo/skills/commit/b3228e965cd991a9d8dedf28a8f324a01ab3ba38))

## [2.3.4](https://github.com/AlonsoFloo/skills/compare/v2.3.3...v2.3.4) (2026-08-29)


### Bug Fixes

* **github:** Updated release asset trigger ([34e2cac](https://github.com/AlonsoFloo/skills/commit/34e2cac79d723d55e4d5e22c957686356f64973c))
* **github:** Updated release asset trigger ([d9f1e03](https://github.com/AlonsoFloo/skills/commit/d9f1e03f2be0abbda7e85ec603c7238d9eb6de6d))

## [2.3.3](https://github.com/AlonsoFloo/skills/compare/v2.3.2...v2.3.3) (2026-08-29)


### Bug Fixes

* **github:** Updated release asset trigger ([40b165c](https://github.com/AlonsoFloo/skills/commit/40b165c97b1acf305d92a59ebdfa725c09ef7f6d))

## [2.3.2](https://github.com/AlonsoFloo/skills/compare/v2.3.1...v2.3.2) (2026-08-29)


### Bug Fixes

* **github:** Updated release asset trigger ([1555943](https://github.com/AlonsoFloo/skills/commit/1555943487e01cc4bea958a4ab41dd7b6d7648c6))

## [2.3.1](https://github.com/AlonsoFloo/skills/compare/v2.3.0...v2.3.1) (2026-08-29)


### Bug Fixes

* **github:** Updated release asset trigger ([9147321](https://github.com/AlonsoFloo/skills/commit/91473215d7130ef193310bafee1a6b03195d0d58))

## [2.3.0](https://github.com/AlonsoFloo/skills/compare/v2.2.1...v2.3.0) (2026-08-29)


### Features

* **agents:** Improve instruction to load less skills ([28c6d67](https://github.com/AlonsoFloo/skills/commit/28c6d67c7e5ab760546ff39da1469cecf39f9529))
* **deps:** Updated referenced skills ([5c44978](https://github.com/AlonsoFloo/skills/commit/5c449782c16be11b956548a94a78fb5516ccd591))
* **github:** Now packing APM with releasee ([e7202e9](https://github.com/AlonsoFloo/skills/commit/e7202e9f700bb48fe3c7992a3fe9f03a77ba54f5))


### Bug Fixes

* **boilerplategit:** Improved default precommit files ([adbb05d](https://github.com/AlonsoFloo/skills/commit/adbb05d1277003be1abfb4051351de76009fe2d4))

## [2.2.1](https://github.com/AlonsoFloo/skills/compare/v2.2.0...v2.2.1) (2026-08-25)


### Bug Fixes

* **caveman:** made caveman shorter and simplier ([730c6a5](https://github.com/AlonsoFloo/skills/commit/730c6a5225f6b4f4c8a1c2e2eb36abd42911261e))

## [2.2.0](https://github.com/AlonsoFloo/skills/compare/v2.1.0...v2.2.0) (2026-08-23)


### Features

* added submodules into git references ([611ffc7](https://github.com/AlonsoFloo/skills/commit/611ffc79ba7b56d708028a9b84745853d721e72a))
* **boilerplategit:** Improved editor config ([ae7b24f](https://github.com/AlonsoFloo/skills/commit/ae7b24f31856336262d8284f912012328805540c))
* **flo-boilerplategit:** add license, security, and commitlint references and minimum coverage rule ([#23](https://github.com/AlonsoFloo/skills/issues/23)) ([b204dec](https://github.com/AlonsoFloo/skills/commit/b204dec56821db89b5e80cf113f0ee3231acc25f))
* **flo-boilerplategit:** Enhance README template with additional sections ([1fad91f](https://github.com/AlonsoFloo/skills/commit/1fad91f0964decbd60a1019a5617d438a758d3fc))


### Bug Fixes

* improved agents ([9e6b5ae](https://github.com/AlonsoFloo/skills/commit/9e6b5ae7ee26c4e1ed1389c3d82fe6035749bec5))

## [2.1.0](https://github.com/AlonsoFloo/skills/compare/v2.0.0...v2.1.0) (2026-08-22)


### Features

* add flo-boilerplategit agent, skill, and prompt ([#20](https://github.com/AlonsoFloo/skills/issues/20)) ([bd4808a](https://github.com/AlonsoFloo/skills/commit/bd4808aedfc6e66273fedf02d1fe34194ca908de))
* added opencode as target ([078c9b6](https://github.com/AlonsoFloo/skills/commit/078c9b62176e253eb9e232bc7de46ea743c68b54))
* added thinking skill ([898b2fb](https://github.com/AlonsoFloo/skills/commit/898b2fbb3dcc44d84594fe7ea6e54e20697b4a54))
* Improved agent coder with more skills load ([105fa31](https://github.com/AlonsoFloo/skills/commit/105fa31e34c1e1541c9ccf88a99d61353fcb8959))
* **skills:** add license and metadata keywords to skill frontmatter ([#17](https://github.com/AlonsoFloo/skills/issues/17)) ([1b81dc7](https://github.com/AlonsoFloo/skills/commit/1b81dc76576716b0477e03b336216946c00d9d1f))


### Bug Fixes

* agent auto commit ([082bb92](https://github.com/AlonsoFloo/skills/commit/082bb92070817c2fd34468afb90f2a8f59460796))
* agent auto commit ([80adecc](https://github.com/AlonsoFloo/skills/commit/80adecc5cd752849e159465fe1a84533db2f6614))

## [2.0.0](https://github.com/AlonsoFloo/skills/compare/v1.4.0...v2.0.0) (2026-08-21)


### ⚠ BREAKING CHANGES

* renamed agents with flo- prefix

### Features

* add gemini target to apm config and update pre-commit ([#15](https://github.com/AlonsoFloo/skills/issues/15)) ([27825de](https://github.com/AlonsoFloo/skills/commit/27825de717e086a55258d09f5cf7b66fc0925cc6))
* added antigravity target ([31f4411](https://github.com/AlonsoFloo/skills/commit/31f441134f9693ed3a5467e2be28bea67517c574))
* added coder agent ([0c21bff](https://github.com/AlonsoFloo/skills/commit/0c21bffa2173e28510c4f56c78c4e17a845552fc))
* added coder agent ([09ebd21](https://github.com/AlonsoFloo/skills/commit/09ebd2160e17c7563bdfb8ee122f850f4de8960b))
* added coder agent ([6e97ecf](https://github.com/AlonsoFloo/skills/commit/6e97ecf293dbe547167eaeef3938eafec4924ada))
* added coder agent ([10fb67c](https://github.com/AlonsoFloo/skills/commit/10fb67cc5148ffc2fda92664b096972775cd6f3c))
* added first prompt.md ([51dc6f7](https://github.com/AlonsoFloo/skills/commit/51dc6f702f5b76eab782729de021e11c3e54817e))
* added security-review skill ([e7d9d80](https://github.com/AlonsoFloo/skills/commit/e7d9d80c323e6e9310d0f80d7356be1b1a398d94))
* imported manualy caveman to avoid all the boilerplate ([213055a](https://github.com/AlonsoFloo/skills/commit/213055ac687fc9c85c59b115446fe747e58d5d24))
* integrated copilot and personal agents ([4d43239](https://github.com/AlonsoFloo/skills/commit/4d43239275da777defdc0f6c371334837c56e6aa))
* renamed agents with flo- prefix ([807afee](https://github.com/AlonsoFloo/skills/commit/807afee4b71223ec5da214ddd32db8ba53bd031c))

## [1.4.0](https://github.com/AlonsoFloo/skills/compare/v1.3.0...v1.4.0) (2026-08-17)


### Features

* added rules for scoped declaration over global declaration ([ee8aae2](https://github.com/AlonsoFloo/skills/commit/ee8aae245ab7b8c86844441e9b8bbf1f8dd005b5))
* improved readme for syntax ([8978bc8](https://github.com/AlonsoFloo/skills/commit/8978bc8a365451482a27d07233d95f3b35404033))

## [1.3.0](https://github.com/AlonsoFloo/skills/compare/v1.2.0...v1.3.0) (2026-08-16)


### Features

* Added conventional-comments ([64d9ed8](https://github.com/AlonsoFloo/skills/commit/64d9ed81009e889edc70c436392e6611fa512e91))
* added skills from github, specificaly conventional-commit ([6c09c0c](https://github.com/AlonsoFloo/skills/commit/6c09c0c29f37b011398c9ccfc64c31895515a065))

## [1.2.0](https://github.com/AlonsoFloo/skills/compare/v1.1.0...v1.2.0) (2026-08-16)


### Features

* added skills for kotlin-concurrency-and-flow ([8a38e2b](https://github.com/AlonsoFloo/skills/commit/8a38e2b168443a31207640f5e8f3199b8fccd800))

## [1.1.0](https://github.com/AlonsoFloo/skills/compare/v1.0.0...v1.1.0) (2026-08-16)


### Features

* added caveman as deps ([1b74d21](https://github.com/AlonsoFloo/skills/commit/1b74d21fcbc901c169b17f273f2f3d7c1e22f0d8))

## [1.0.0](https://github.com/AlonsoFloo/skills/compare/v0.1.0...v1.0.0) (2026-08-16)


### ⚠ BREAKING CHANGES

* bump v1

### Features

* bump v1 ([8032e70](https://github.com/AlonsoFloo/skills/commit/8032e707c568b5e55f077ade1b546ca60dff3007))
* initial commit ([f969b38](https://github.com/AlonsoFloo/skills/commit/f969b387c1b5cf3508d7848706b0d68cca4cf49f))
