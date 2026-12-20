# Changelog

All notable changes are documented here. The format follows [Conventional Commits](https://www.conventionalcommits.org/) and the version scheme is [Semantic Versioning](https://semver.org/).

## [1.1.1](https://github.com/khasky/git-account-manager/compare/v1.1.0...v1.1.1) (2026-12-20)


### Bug Fixes

* **appimage:** ship a launcher every user can execute ([7441396](https://github.com/khasky/git-account-manager/commit/7441396b8ef4724f7ba48fc3a6258ef8ef2c7e95))
* **deps:** update the tls stack and async runtime ([c76aaa3](https://github.com/khasky/git-account-manager/commit/c76aaa32335b012c56475242f9943ee57b593e46))
* **guard:** route clones outside watched folders by remote owner ([0d3cd7f](https://github.com/khasky/git-account-manager/commit/0d3cd7f4e5154df7fffc38643edc403e1d2aad01))
* **guard:** skip commits a remote already has when pushing to an existing branch ([9af939d](https://github.com/khasky/git-account-manager/commit/9af939dabe16be9d217e6881a654eee7e3c49ee6))

## [1.1.0](https://github.com/khasky/git-account-manager/compare/v1.0.8...v1.1.0) (2026-11-10)


### Features

* **ui:** replace Tauri with a native GPUI interface ([1e2cd7e](https://github.com/khasky/git-account-manager/commit/1e2cd7e81d57035c2209e2ca83e8f8b4b74334c3))

## [1.0.8](https://github.com/khasky/git-account-manager/compare/v1.0.7...v1.0.8) (2026-11-01)


### Features

* **platform:** connect codeberg and hugging face accounts ([5892be8](https://github.com/khasky/git-account-manager/commit/5892be8974507b1865d4966383427cad9c8ce110))

## [1.0.7](https://github.com/khasky/git-account-manager/compare/v1.0.6...v1.0.7) (2026-11-01)


### Bug Fixes

* **ui:** open the azure token page of the typed organization ([85e14c9](https://github.com/khasky/git-account-manager/commit/85e14c9d634d3b22546cfbf168ddc607c0911524))

## [1.0.6](https://github.com/khasky/git-account-manager/compare/v1.0.5...v1.0.6) (2026-11-01)


### Features

* **cli:** add list, current and set to gam ([7c5c0e5](https://github.com/khasky/git-account-manager/commit/7c5c0e5134fecf50c718312580acc9d68fbe664b))
* **platform:** connect azure devops organizations ([84f14f7](https://github.com/khasky/git-account-manager/commit/84f14f79abaad192933be7b2194f18255d36d187))
* **platform:** verify an HTTPS token before storing ([dad229a](https://github.com/khasky/git-account-manager/commit/dad229a8c05fa8efb8c1e4119d82d13443aa458e))
* **tauri:** re-apply the active profile on every launch ([ace522d](https://github.com/khasky/git-account-manager/commit/ace522dd395dff0faaadc2606729e835e069639b))
* **ui:** check the HTTPS token on leaving the field ([58881fb](https://github.com/khasky/git-account-manager/commit/58881fba09539b6e753e828781e15a5337f90e04))


### Bug Fixes

* **guard:** name the folder's account to HTTPS credential helpers ([67c930b](https://github.com/khasky/git-account-manager/commit/67c930b8d035511db24aa804606f96bd984dc03c))
* **ui:** return to the profile list as soon as a save finishes ([ade5081](https://github.com/khasky/git-account-manager/commit/ade5081822f81cce84ce3e65c02eca3a15421fca))

## [1.0.5](https://github.com/khasky/git-account-manager/compare/v1.0.4...v1.0.5) (2026-09-15)


### Features

* **git:** answer HTTPS credential requests ([00ac677](https://github.com/khasky/git-account-manager/commit/00ac6779de2769d18074e4b78135ceae8744e445))
* **ui:** surface the HTTPS token and the version ([5e7f019](https://github.com/khasky/git-account-manager/commit/5e7f0193ac374c73930b5c6d9c12d1bf8ce0a9bd))


### Bug Fixes

* **ui:** draw every header icon at one size ([99c0209](https://github.com/khasky/git-account-manager/commit/99c0209ceddc16b1111df7e3b14437de2cae6d93))

## [1.0.4](https://github.com/khasky/git-account-manager/compare/v1.0.3...v1.0.4) (2026-09-14)


### Features

* **profiles:** hold the window while a profile save runs ([677efce](https://github.com/khasky/git-account-manager/commit/677efce6d6cd9047b5842b12ffd8c80d91107ac7))
* **settings:** add a cancel next to the save action ([47f0257](https://github.com/khasky/git-account-manager/commit/47f02570a83af00e71df70ec4f226973dc898d89))

## [1.0.3](https://github.com/khasky/git-account-manager/compare/v1.0.2...v1.0.3) (2026-09-14)


### Features

* **git:** switch the gh account together with the profile ([c2348a5](https://github.com/khasky/git-account-manager/commit/c2348a50cd06bd457d420625f46651ffde8ccf09))
* **guard:** add a switch to commit only in claimed folders ([a8bd77c](https://github.com/khasky/git-account-manager/commit/a8bd77cf1234c501dc27e7d882e5313b802a4689))
* **repos:** make the folder the rule and drop per-repository bindings ([930edb3](https://github.com/khasky/git-account-manager/commit/930edb33e49f868e6e6c66f9e90366325f23a61c))
* **repos:** move the identity guard out of every repository ([be3c3f1](https://github.com/khasky/git-account-manager/commit/be3c3f176c76a4761cba1c77e780bfe89d4aa7cd))
* **ssh:** let the active profile always own the bare hosts ([2d48c2d](https://github.com/khasky/git-account-manager/commit/2d48c2d4faff6f95706279f2e7229c5e01adb5e6))


### Bug Fixes

* **guard:** name a folder by the path git resolves it to ([54c66d8](https://github.com/khasky/git-account-manager/commit/54c66d81d763063808fdc9394b566a382cbf3e78))
* **repos:** hide doctor rows for a folder removed from the draft ([873dc74](https://github.com/khasky/git-account-manager/commit/873dc746ca4bcffc27585c9e4d96180023665e34))
* **tauri:** draw the application icon edge to edge ([fe15612](https://github.com/khasky/git-account-manager/commit/fe1561210ed42d018e74d0c30687a435d598fa36))
* **ui:** turn off the webview's suggestions in text fields ([484df5d](https://github.com/khasky/git-account-manager/commit/484df5d961db5eacde99a7b27f0a9e783100bd2d))

## [1.0.2](https://github.com/khasky/git-account-manager/compare/v1.0.1...v1.0.2) (2026-08-31)


### Bug Fixes

* **platform:** report why a Bitbucket account keeps its display name ([99ca82c](https://github.com/khasky/git-account-manager/commit/99ca82c2f3f3394234174a2d2673f39fb74dafc7))
* **ui:** offer only an attached key for deletion on disconnect ([30f9021](https://github.com/khasky/git-account-manager/commit/30f90213bb905206511d48897d0710e444d80c57))

## [1.0.1](https://github.com/khasky/git-account-manager/compare/v1.0.0...v1.0.1) (2026-08-31)


### Features

* **git:** sign commits with the profile's SSH key ([4a2c059](https://github.com/khasky/git-account-manager/commit/4a2c059611e6940da84b571d60c352eb5ed6f761))
* **ui:** name the SSH key modes and explain Bitbucket email privacy ([b9ce311](https://github.com/khasky/git-account-manager/commit/b9ce3119babc981346dabec663ec22a4bf313a42))


### Bug Fixes

* **platform:** name a Bitbucket account by its workspace slug ([02cb81a](https://github.com/khasky/git-account-manager/commit/02cb81abe0e9a93d1bfd8005189ff4ff9e926d70))

## 1.0.0 (2026-08-30)


### Features

* **git:** model the domain the backend and the webview share ([0a06ddd](https://github.com/khasky/git-account-manager/commit/0a06ddde00c8716afd9f6c6f4bf51b24d9a106ac))
* **git:** read and write the machine-wide identity ([ea7e07e](https://github.com/khasky/git-account-manager/commit/ea7e07eb0238859684c9f12cd90da1558ad28836))
* **guard:** refuse a commit from a repository nobody claimed ([d6c83cf](https://github.com/khasky/git-account-manager/commit/d6c83cfa5d0dee8609dea1923b3cc0c255892838))
* **i18n:** switch the language from a provider ([695f179](https://github.com/khasky/git-account-manager/commit/695f179c1a22069eff1a7a8bfed8f086e636a26e))
* **i18n:** translate the interface into ten more locales ([d51ed2b](https://github.com/khasky/git-account-manager/commit/d51ed2b754bed836f238afd966397986fd64b13f))
* **i18n:** write every interface string once in english ([6ca4e8a](https://github.com/khasky/git-account-manager/commit/6ca4e8a5084ad5c027093b7b7e36966f7f12395d))
* **oauth:** connect an account without a pasted token ([8867ab6](https://github.com/khasky/git-account-manager/commit/8867ab69afedfc1d0e8f561baad0c6df1763549b))
* **openssh:** point the windows git tools at openssh ([981e5aa](https://github.com/khasky/git-account-manager/commit/981e5aaf079b91537375a618e17ddea2fedc48c0))
* **platform:** name the hosts and where a profile lives on each ([83b3843](https://github.com/khasky/git-account-manager/commit/83b3843772de059c74f159aaa9cba1d3dc936ad6))
* **platform:** reach each host over one pooled client ([4720174](https://github.com/khasky/git-account-manager/commit/4720174e1ff885ea18c407b8fbdd1d75aafe98b3))
* **profiles:** connect an account on each platform ([203619e](https://github.com/khasky/git-account-manager/commit/203619e2a8ccb6f63d15dad771a5ab8e3865f31f))
* **profiles:** edit a profile, its accounts and its folders ([8901d17](https://github.com/khasky/git-account-manager/commit/8901d17f6c8e58ae42f9f570ec39acf31ec1a304))
* **profiles:** show a profile and what it is connected to ([b6aed75](https://github.com/khasky/git-account-manager/commit/b6aed75959ed3b0fe08ea110bc9bdb242083dd98))
* **repos:** bind an identity to a repository instead of the machine ([7d7cb4a](https://github.com/khasky/git-account-manager/commit/7d7cb4ab9f423569049b8784220f84ce515a46ee))
* **repos:** decide which repositories bind without asking ([c9488c5](https://github.com/khasky/git-account-manager/commit/c9488c584f970d5ea238e5db18c46f8998474dce))
* **repos:** list a folder's repositories with what the scan saw ([e046e34](https://github.com/khasky/git-account-manager/commit/e046e34a0d610749fe8fa563dd044e63873b511d))
* **repos:** pick the folders a profile watches and scan them ([cc379b7](https://github.com/khasky/git-account-manager/commit/cc379b779d1a1cdda4b47d6cc81600acc248e7a9))
* **repos:** report the repositories that drifted ([fb4fafb](https://github.com/khasky/git-account-manager/commit/fb4fafb10ae1b03cc92b12aff3b85b3bab1cdbd8))
* **repos:** turn a folder draft into the writes the backend performs ([43848e2](https://github.com/khasky/git-account-manager/commit/43848e2e90aaa7eb7ef8438db95b753bdc36d132))
* **secrets:** keep every token in the os credential store ([082a7d6](https://github.com/khasky/git-account-manager/commit/082a7d641a803e00215261b8b997b2e72d007b02))
* **settings:** expose startup, theme, language and the guard rails ([15a1816](https://github.com/khasky/git-account-manager/commit/15a181659bff4262cb72d44cfa41732f23e137c5))
* **ssh:** generate a key per account and route each host to it ([c785037](https://github.com/khasky/git-account-manager/commit/c78503724506964157b57ddf1f68bf8bc3941b8a))
* **storage:** serialize every state change through one lock ([b828bbc](https://github.com/khasky/git-account-manager/commit/b828bbcd3068b7125e80643ebd4601c320d8e39c))
* **tauri:** expose the backend as commands and start the app ([a208d17](https://github.com/khasky/git-account-manager/commit/a208d17a8c5a4f0ea162fd1cdc7f115f6e606f07)), closes [#15](https://github.com/khasky/git-account-manager/issues/15) [#17](https://github.com/khasky/git-account-manager/issues/17) [#18](https://github.com/khasky/git-account-manager/issues/18) [#19](https://github.com/khasky/git-account-manager/issues/19) [#20](https://github.com/khasky/git-account-manager/issues/20)
* **theme:** follow the system theme and remember an override ([5aa6532](https://github.com/khasky/git-account-manager/commit/5aa653283a9225b69b48dd33a26de0ee8c549fcc))
* **tray:** switch a profile without opening the window ([b1aae27](https://github.com/khasky/git-account-manager/commit/b1aae2766e874de61a18f53ec7ab33d49a4e2ee4))
* **ui:** add the primitives every screen is built from ([1fd5044](https://github.com/khasky/git-account-manager/commit/1fd5044958963ba85c302941463793f3ee26ad24))
* **ui:** assemble the screens into the application shell ([c189da5](https://github.com/khasky/git-account-manager/commit/c189da525a9d54f7ed9d6cd996565421973e3837))
* **ui:** draw every icon from one file ([325014d](https://github.com/khasky/git-account-manager/commit/325014d17ace5bc1bbe24c2cc2a401463a2177aa))
* **ui:** name every backend command in one place ([2b5bea6](https://github.com/khasky/git-account-manager/commit/2b5bea62273a68c86879f6ff0cf85269106ab48b))
* **ui:** type the state the backend hands the interface ([09e3578](https://github.com/khasky/git-account-manager/commit/09e3578a80fd99cfb68269ea71d1fa46b3ccc92a))
* **updater:** install a newer signed build in one click ([339579a](https://github.com/khasky/git-account-manager/commit/339579a593ce440da4cae35188ea2ceabddd6475))
