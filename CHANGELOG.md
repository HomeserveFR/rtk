# Changelog

All notable changes to rtk (Rust Token Killer) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0](https://github.com/HomeserveFR/rtk/compare/v1.1.0...v1.3.0) (2026-12-08)


### Features

* **SC-4509:** ship rtk built from upstream rtk-ai/rtk v1.3.0 ([c9d5d7f](https://github.com/HomeserveFR/rtk/commit/c9d5d7fd2a1aa47bcb441d9fc9ffbac37e7acac7))

## [1.1.0](https://github.com/HomeserveFR/rtk/compare/v1.0.1...v1.1.0) (2026-10-17)


### Features

* **SC-3899:** ship rtk built from upstream rtk-ai/rtk v1.0.1 ([5b2bb93](https://github.com/HomeserveFR/rtk/commit/5b2bb934ff760202978da5c94f18d5d9fcf42fd1))

## [1.0.1](https://github.com/HomeserveFR/rtk/compare/v1.0.0...v1.0.1) (2026-07-21)


### Bug Fixes

* **install:** tolerate ./ prefix in checksums.txt when matching asset ([cee3db9](https://github.com/HomeserveFR/rtk/commit/cee3db969399ddac9f729b92975d2d76fb728968))
* **install:** tolerate ./ prefix in checksums.txt when matching asset ([c45b787](https://github.com/HomeserveFR/rtk/commit/c45b78795c968e2278a270dddcbaaeccbab96673))

## [1.0.0](https://github.com/HomeserveFR/rtk/compare/v0.43.0...v1.0.0) (2026-07-15)


### ⚠ BREAKING CHANGES

* **mvn:** `rtk mvn <args>` output format changed. Previously: TOML filter strips INFO/Downloading lines and caps at 50 lines. Now: state-machine filter with Surefire block collapse + locale guard + verbose bypass. Different output shape; significantly better savings tier; behaviour is otherwise a superset (all previously-handled cases still handled, plus test/verify/etc.).

### Features

* address pr suggestions ([9bd6e6f](https://github.com/HomeserveFR/rtk/commit/9bd6e6f3929cf320193e34a2654603afa1e9fa91))
* **cicd:** add auto next release parser ([bf24972](https://github.com/HomeserveFR/rtk/commit/bf24972e7d463f0432b8315e3035e9eb13ff062f))
* **cicd:** add auto next release parser ([f3e33f3](https://github.com/HomeserveFR/rtk/commit/f3e33f38872008fe0046e2e139a6762845504b8e))
* **cicd:** enforce cicd sast & package check ([3bbbb49](https://github.com/HomeserveFR/rtk/commit/3bbbb492f33f0e619ab0d1dbce4389ad49e763ae))
* **cicd:** target develop branch ([63da7da](https://github.com/HomeserveFR/rtk/commit/63da7dafd61b5f65115989aeda01f666a64457ff))
* **copilot:** CLI native integration ([a9a978c](https://github.com/HomeserveFR/rtk/commit/a9a978c10aa5ad5156ba7e324b87434b2b452ade))
* **discover:** handle more npm/npx/pnpm/pnpx patterns ([9e96caa](https://github.com/HomeserveFR/rtk/commit/9e96caa0a18a95c84da82ba57716a9d3ef86d0c8))
* **gains:** add --reset flag ([e3149cb](https://github.com/HomeserveFR/rtk/commit/e3149cb7fbed18eae95f753664ddd8eaaaf6cc39))
* **glab:** add GitLab CLI (glab) command support ([048f2f9](https://github.com/HomeserveFR/rtk/commit/048f2f980bd95c5918f309d1d7ebc096d196f00d))
* **glab:** add GitLab CLI (glab) command support ([bc31f3f](https://github.com/HomeserveFR/rtk/commit/bc31f3f0f39077884e8d52c3508e840b355f682e)), closes [#851](https://github.com/HomeserveFR/rtk/issues/851)
* **gradlew:** add Gradle/gradlew support with streaming filters ([71d285f](https://github.com/HomeserveFR/rtk/commit/71d285fc42d2a97d6d1472bb96fff2db9ab39bab))
* **gradlew:** Gradle support for Android/Kotlin developers ([833026b](https://github.com/HomeserveFR/rtk/commit/833026b893822be4e1c64d22d640e979cd9eff51))
* **grep:** sort content alphabetically ([307b557](https://github.com/HomeserveFR/rtk/commit/307b5573838d24cc59191c12422ef1f216b9a087))
* **hermes:** add Hermes Agent support via rtk init --agent hermes ([55f998d](https://github.com/HomeserveFR/rtk/commit/55f998d08cd80ece970fe5e61eaae3533512288b))
* **hermes:** add rtk integration ([9d3b99d](https://github.com/HomeserveFR/rtk/commit/9d3b99dec8516fd32071d151306b5bb6fd4d06e3))
* **hints:** add tail hints for tee & hints + address reviews ([46fe7c4](https://github.com/HomeserveFR/rtk/commit/46fe7c47293fcbef28159ddc9fcd118a344cc42b))
* **homeserve:** mirror upstream as macOS-only build from homeserve/main ([1216b15](https://github.com/HomeserveFR/rtk/commit/1216b15c89bf4415683b08235542a98f0de94c26))
* **homeserve:** mirror upstream as macOS-only build from homeserve/main ([b252a39](https://github.com/HomeserveFR/rtk/commit/b252a39429666e639a3f158617badd39d3ea4561))
* **hook:** --global Copilot install + transparent rewrite via modifiedArgs ([4b0bbf2](https://github.com/HomeserveFR/rtk/commit/4b0bbf269b34e953bf08b6d15b2ffc13cf812fb3))
* **hook:** add pi support ([805caf7](https://github.com/HomeserveFR/rtk/commit/805caf7d069e93370a316682b36aad59d562de2e))
* **hooks:** add Pi coding agent integration ([1da5793](https://github.com/HomeserveFR/rtk/commit/1da5793b9293cca5fca3e316bda18ed02443f2e2))
* **hooks:** add transparent_prefixes config for wrapper commands ([998f1ee](https://github.com/HomeserveFR/rtk/commit/998f1ee0a3cf8d73ea0d6d87c121117f351e4992))
* **hook:** wire Copilot into uninstall, telemetry, and discover ([84b703d](https://github.com/HomeserveFR/rtk/commit/84b703d7d02d0fa9b25ab9a39ccc467da2eba440))
* **init:** add --dry-run flag to preview changes without writing ([172ec54](https://github.com/HomeserveFR/rtk/commit/172ec54580ddb0d737ef3e3be8a075eaeeb0a01b))
* **init:** add --dry-run flag to preview changes without writing ([21a069a](https://github.com/HomeserveFR/rtk/commit/21a069ad76c3d8ffeee870d24408b1942cee691c))
* **init:** remove --pi flag, canonicalize Pi install to --agent pi ([cb1661e](https://github.com/HomeserveFR/rtk/commit/cb1661e68d995e72bec49fb0e619fd8178f376a4))
* **mvn:** cap failing-class blocks and Failures summary entries ([be6c812](https://github.com/HomeserveFR/rtk/commit/be6c812416610f91025df2b49735c61c5f075fb3))
* **mvn:** filter mvn -q quiet-mode output ([97dbf98](https://github.com/HomeserveFR/rtk/commit/97dbf98cc6cb6ee7d5a3ba4d29450924142df4ee))
* **mvn:** Rust module replacing TOML filter, adds test phase support ([6c4950e](https://github.com/HomeserveFR/rtk/commit/6c4950e8258c424ea34a371833ead6bbcdaedc0a))
* **oc:** add Openshift CLI support with shared k8s filtering ([39cbb96](https://github.com/HomeserveFR/rtk/commit/39cbb968970d705d2080fc4062397f5b8650b595))
* **oc:** add Openshift CLI support with shared k8s filtering ([c7f493b](https://github.com/HomeserveFR/rtk/commit/c7f493b0cd0fbe9ed1d2da8ea66f86f2ca26cd01))
* prefer short args and cleanup comments ([53b5e79](https://github.com/HomeserveFR/rtk/commit/53b5e79561fdf98f09db0b5b2006ec838fcd06f5))
* **pulumi:** add CLI filters for preview/up/destroy/refresh/stack ([ced70c6](https://github.com/HomeserveFR/rtk/commit/ced70c6f0dcccd85365dcc78ca58f6b330d799e8))
* **pulumi:** add CLI filters for preview/up/destroy/refresh/stack ([d02ea0d](https://github.com/HomeserveFR/rtk/commit/d02ea0d446154c4086df95c7d5aecc94eaa112b5))
* **refacto-core:** binary hook w/ native cmd exec + streaming ([e7b7f9a](https://github.com/HomeserveFR/rtk/commit/e7b7f9ab665a0f7303d41d23ad156d24e5e8964e))
* **release:** re-enable Linux x86_64 and Windows x86_64 binaries ([9446a17](https://github.com/HomeserveFR/rtk/commit/9446a17213ef2c8a6403db0ebaa98a0d84ef651b))
* rm rtk awareness injection ([b2a3ad9](https://github.com/HomeserveFR/rtk/commit/b2a3ad9443d6242f60b4c05265bda56b2a7e72b6))


### Bug Fixes

* '...' ascii to unicode, remove some comments ([3571d52](https://github.com/HomeserveFR/rtk/commit/3571d5293dc463c2a0aadfa9a5587b18478ca99a))
* address PR review comments ([ccf3a02](https://github.com/HomeserveFR/rtk/commit/ccf3a020ea6641482b31a0a841806ca156fe6a50))
* **aws:** guard the s3 ls and s3 sync/cp text emits ([25a095e](https://github.com/HomeserveFR/rtk/commit/25a095e90d7f8320d80577177f7623b13fa1bbad))
* **aws:** preserve values in JSON output for unsupported subcommands ([9574007](https://github.com/HomeserveFR/rtk/commit/9574007f77fa7051e93d10c512809e60ed61ac57))
* **aws:** preserve values in JSON output for unsupported subcommands ([ad2bfd3](https://github.com/HomeserveFR/rtk/commit/ad2bfd3225587ab2487f122868e4ea6e5facea7d))
* **benchmark:** benchmark capture all fd only stream ([c590bd6](https://github.com/HomeserveFR/rtk/commit/c590bd69329bb82608666958c7e06bf169a7d577))
* **benchmark:** capture all fd for stream cmd benchmark ([e6c2523](https://github.com/HomeserveFR/rtk/commit/e6c2523be1180772e40c175e2f9a523d349fb13d))
* **benchmark:** extract format_diff_changes + remove wrong diff test ([e7ae6bf](https://github.com/HomeserveFR/rtk/commit/e7ae6bf018882dba248f151ba4ec4929300b3e36))
* **cicd:** : no semgrep alert on sh call cicd ([7681daf](https://github.com/HomeserveFR/rtk/commit/7681dafc76f164cfad588fe37d9a165dcb476e10))
* **cicd:** match ":" for body prefix to catch ([5987333](https://github.com/HomeserveFR/rtk/commit/5987333209cd59c1e22f9e0b247ab390cb431dbf))
* **cicd:** match allowed repo list in pr bodies ([b1233ab](https://github.com/HomeserveFR/rtk/commit/b1233ab3fbc0927145d5c0f763725b098fc7dd99))
* **cicd:** MIT to Apache 2.0 ([5a149a7](https://github.com/HomeserveFR/rtk/commit/5a149a7fdb92afe758a0c28d805873ce61d8259f))
* **cicd:** MIT to Apache 2.0 ([e132896](https://github.com/HomeserveFR/rtk/commit/e132896d3f3b588813f59790a5c2f7d35e40cb78))
* **cicd:** pr-target clean msg + git app token ([e4c3ed7](https://github.com/HomeserveFR/rtk/commit/e4c3ed7d889ede726df7986ade94a4714c7c7f99))
* **cicd:** pr-target clean msg + git app token ([4ebda52](https://github.com/HomeserveFR/rtk/commit/4ebda52f5ab898f9c0e8c610cc51b36a63e6eefa))
* **cicd:** set release-please target-branch to master [skip ci] ([0c6a838](https://github.com/HomeserveFR/rtk/commit/0c6a838594e87346b67bd13c092b8a46a783af87))
* **cicd:** use GITHUB_TOKEN instead of upstream GitHub App secrets ([dabd168](https://github.com/HomeserveFR/rtk/commit/dabd168c6ab4b32dcd24cf0aff5c06c8f5900685))
* **cicd:** use GITHUB_TOKEN instead of upstream GitHub App secrets ([b3e1f92](https://github.com/HomeserveFR/rtk/commit/b3e1f920cf4b81306308314a02be86942c560826))
* **ci:** pin fixture line endings, harden CRLF tests ([be28a51](https://github.com/HomeserveFR/rtk/commit/be28a511797fb5214ff0784f57f491d2b7dd0e71))
* **copilot-cli:** use user-level instruction for -g ([e3ad973](https://github.com/HomeserveFR/rtk/commit/e3ad9736177116b637da17faaf38f70312ab6148))
* **core:** never-worse output guard ([af81b08](https://github.com/HomeserveFR/rtk/commit/af81b08175af063c8b631979959d80c9007d089f))
* **core:** never-worse output guard so RTK never exceeds the raw command ([861a46d](https://github.com/HomeserveFR/rtk/commit/861a46dee57f50216862ac83b0ee57974f383203))
* correct ARCHITECTURE.md path in README links ([2a41e03](https://github.com/HomeserveFR/rtk/commit/2a41e039903049543aa6c69482747eddcce9ee5a))
* correct ARCHITECTURE.md path in README links ([f2da381](https://github.com/HomeserveFR/rtk/commit/f2da381ae2353d31dd7252af6c868c56f6aa3db8))
* **curl:** gate force_tee_hint, extend JSON heuristic, avoid full-body alloc ([2ed53c7](https://github.com/HomeserveFR/rtk/commit/2ed53c7fa26922860af20c445b39cbb66862f180))
* **curl:** JSON passthrough + IsTerminal gate to prevent invalid JSON output ([02da3d0](https://github.com/HomeserveFR/rtk/commit/02da3d070271f800731a94a3249f3feb9dd7c7b8)), closes [#1536](https://github.com/HomeserveFR/rtk/issues/1536) [#1282](https://github.com/HomeserveFR/rtk/issues/1282)
* **curl:** passthrough binary downloads to prevent UTF-8 corruption ([a2a63e1](https://github.com/HomeserveFR/rtk/commit/a2a63e15f4d34f5de35eb7dc32eadb0b02f77327)), closes [#1087](https://github.com/HomeserveFR/rtk/issues/1087)
* **curl:** passthrough binary downloads to prevent UTF-8 corruption ([#1087](https://github.com/HomeserveFR/rtk/issues/1087)) ([35273c2](https://github.com/HomeserveFR/rtk/commit/35273c2dc1c94dd93ba97555e72b4e46928574b6))
* **diff:** report modified-only diffs and follow diff exit convention ([3a73bcd](https://github.com/HomeserveFR/rtk/commit/3a73bcdffc553c0b1b81ea423b98b221468a7289))
* **diff:** report modified-only diffs and follow diff exit convention ([c126d45](https://github.com/HomeserveFR/rtk/commit/c126d4594b4af1c59b8163178923207d4e9b6de4)), closes [#2364](https://github.com/HomeserveFR/rtk/issues/2364)
* **discover:** also encode '_', '\', and non-ASCII chars in project path slug ([73a05c3](https://github.com/HomeserveFR/rtk/commit/73a05c3262b6410cb24370d939c428d1dc0c7a77)), closes [#1457](https://github.com/HomeserveFR/rtk/issues/1457)
* **discover:** encode '.' as '-' in project path slug ([2d031f3](https://github.com/HomeserveFR/rtk/commit/2d031f32e9ad4452c2cc229c030ea6c0936c8bec)), closes [#1457](https://github.com/HomeserveFR/rtk/issues/1457)
* **discover:** exclude_commands bypass for env-prefix, sub cmd + regex ([ca4c59c](https://github.com/HomeserveFR/rtk/commit/ca4c59c230306d310069bed3c0ba930068dc4dc4))
* **discover:** exclude_commands bypass for env-prefix, sub cmd + regex ([42d3161](https://github.com/HomeserveFR/rtk/commit/42d3161872713bc0b20ef49b0714add40c40d5e3))
* **discover:** skip head/tail rewrite when multiple files are passed ([#1362](https://github.com/HomeserveFR/rtk/issues/1362)) ([ec3a4e9](https://github.com/HomeserveFR/rtk/commit/ec3a4e96fdcda6592afb08fb0ad0afaf41e07385))
* **discover:** weighted savings rate per bucket, decimal already_rtk percent ([82c62eb](https://github.com/HomeserveFR/rtk/commit/82c62eb893966b8f170ea22ec72e79f14789e12e))
* **discover:** word boundary in exclude_commands ([0ea115b](https://github.com/HomeserveFR/rtk/commit/0ea115bca5fa66daa69fda2f0eeaaf103346b3a4))
* **docker:** forward --tail flag in compose logs ([5f1d8b0](https://github.com/HomeserveFR/rtk/commit/5f1d8b0e14f0a0f82cd139443a80e680249c3137))
* **docker:** forward --tail flag in compose logs ([b70b0fe](https://github.com/HomeserveFR/rtk/commit/b70b0feec680356db81561d3920a3a9373dd43d8))
* **docker:** make the agent's command authoritative for the guard baseline ([b52db52](https://github.com/HomeserveFR/rtk/commit/b52db52da065f65f9838e7fd12c496b7d28d06e8))
* **docker:** report 0 containers/images instead of empty output ([3d4189c](https://github.com/HomeserveFR/rtk/commit/3d4189cc6304a8eefc7ab94388b268054b94a634))
* **docs:** add missing docs for exclude commands patterns ([2e401ac](https://github.com/HomeserveFR/rtk/commit/2e401ac38feec88de8d5e46f0301c8a532b95614))
* **docs:** replace remaining MIT license references with Apache 2.0 ([4c099e4](https://github.com/HomeserveFR/rtk/commit/4c099e4b5f64793ea95e14ac3fef96125f3a6fff))
* **docs:** replace remaining MIT license references with Apache 2.0 ([9bbc7bb](https://github.com/HomeserveFR/rtk/commit/9bbc7bb79e702ada58f5cfe2499d441715aa6bbd))
* **docs:** use release please changelog no manual ([7591a14](https://github.com/HomeserveFR/rtk/commit/7591a14e4ceb732ab7ca160ac01a852926abe77a))
* **docs:** user facing docs ([c8d6878](https://github.com/HomeserveFR/rtk/commit/c8d68787fb8b31c52125e9fc7ea62e0aa590485f))
* don't inject -json for go test -bench runs ([380a7c9](https://github.com/HomeserveFR/rtk/commit/380a7c9f1189fafe7d0b878b3821a720ac6ab4b2))
* don't inject -json for go test -bench runs ([b058c96](https://github.com/HomeserveFR/rtk/commit/b058c960f48535227cdec93392a70ee84f3cd2ee)), closes [#1609](https://github.com/HomeserveFR/rtk/issues/1609)
* dotnet cmd test flakiness ([17ffe62](https://github.com/HomeserveFR/rtk/commit/17ffe624d415f05ca4c29e97ca650594778231be))
* **dotnet:** 🐛 format build/test/restore output sections ([106305b](https://github.com/HomeserveFR/rtk/commit/106305b1978ad5fdd47139d3543cfa53a5e8172e))
* **dotnet:** 🐛 format build/test/restore output summaries ([271bc53](https://github.com/HomeserveFR/rtk/commit/271bc53f35c23b39dc42002e8eb3032557f845ec))
* **dotnet:** 🐛 format warnings section in build/test/restore outputs ([c5245d7](https://github.com/HomeserveFR/rtk/commit/c5245d74fafc066072615d804c27d5c2892db7d9))
* **dotnet:** keep raw fallback when parsed failures incomplete ([5e7eab5](https://github.com/HomeserveFR/rtk/commit/5e7eab5846cfe2de1f0d0c2a7d6c38c8de6c65e5))
* **dotnet:** move build/test/restore status line to the bottom ([ed161b0](https://github.com/HomeserveFR/rtk/commit/ed161b0a33a2a784bb933792501aa2747b0df3c3)), closes [#1574](https://github.com/HomeserveFR/rtk/issues/1574)
* **dotnet:** stop duplicating failures on failing test runs ([2d9dc1a](https://github.com/HomeserveFR/rtk/commit/2d9dc1ab9e0d25bf7fa6b8696f8909a561dd267f)), closes [#2501](https://github.com/HomeserveFR/rtk/issues/2501)
* **dotnet:** stop duplicating failures on failing test runs ([#2501](https://github.com/HomeserveFR/rtk/issues/2501)) ([6946bf9](https://github.com/HomeserveFR/rtk/commit/6946bf9562a26c7248d64d76564619a7d8dd4dd6))
* **env:** clean up feature from secrets rewrite ([223dda2](https://github.com/HomeserveFR/rtk/commit/223dda2996c061e93605d996a14d454a56198ec4))
* **filters:** add test for aggressive filter batch fix ([f6b28c2](https://github.com/HomeserveFR/rtk/commit/f6b28c292b517d55733ad1d3868f320b017901a5))
* **filters:** address adversarial test-suite findings on aggressive filtering ([62fc0e0](https://github.com/HomeserveFR/rtk/commit/62fc0e0d2159e82aaa8c36a18d69ca569a1ce0b5))
* **filters:** aggresivity batch fix ([90c285c](https://github.com/HomeserveFR/rtk/commit/90c285c38057a552f3e2ea8459fe82d715a9dd17))
* **filters:** benchmark ci update + fix stream + filter quality ([137af04](https://github.com/HomeserveFR/rtk/commit/137af0493189a86020da1feaa1de74df92466137))
* **filters:** benchmark ci update + fix stream filter quality ([88d9f6a](https://github.com/HomeserveFR/rtk/commit/88d9f6a0d94fd2b5b3d40c956e966756670a2704))
* **filters:** remove max_lines cap from helm filter that truncates template output ([63a76de](https://github.com/HomeserveFR/rtk/commit/63a76dedff245173a8e9240e09c741552f318de3))
* **filters:** remove max_lines cap from helm filter that truncates template output ([6b30fdd](https://github.com/HomeserveFR/rtk/commit/6b30fdd9fc78f910219f69ab4b73d5df440c14a5)), closes [#1626](https://github.com/HomeserveFR/rtk/issues/1626)
* **filters:** split docker ps/-a paths, cap ruff violations at 50 ([f21b864](https://github.com/HomeserveFR/rtk/commit/f21b8642dea5ac37ade5308bcf443315d63665e8))
* fmt ([bcee6cc](https://github.com/HomeserveFR/rtk/commit/bcee6cc2ea97a77201772112eee7125ce24e2be4))
* **formula:** use brew tap install and auto-update formula on release ([c634a92](https://github.com/HomeserveFR/rtk/commit/c634a921268156d421decb820f5dc1be1a4e9eeb))
* **gh,glab:** don't pre-reject view/checks/run subcommands missing the id ([3c8d29a](https://github.com/HomeserveFR/rtk/commit/3c8d29a57d6f1e3e1e50d0535540ea6fdff1d393))
* **gh,glab:** don't pre-reject view/checks/run subcommands missing the id ([e1bb17f](https://github.com/HomeserveFR/rtk/commit/e1bb17f85d387816621a6e77eca44f94458c4e81))
* **gh:** show fallback note when PR/issue body is filtered to empty ([4128572](https://github.com/HomeserveFR/rtk/commit/41285725e446706204943d826d89e19608df0c03)), closes [#235](https://github.com/HomeserveFR/rtk/issues/235)
* **git:** address review feedback on status state surfacing ([316e65e](https://github.com/HomeserveFR/rtk/commit/316e65ef5baa6b926725b8d9a08c8d2ab52c159d))
* **git:** compact in-progress status state ([cff391e](https://github.com/HomeserveFR/rtk/commit/cff391e50b5fa89ae83eed5fd4274c7c444d37f0))
* **git:** drop -uall from compact status so output never exceeds raw ([06476d1](https://github.com/HomeserveFR/rtk/commit/06476d17cbd49a8a6d06beae9b4a9f0cb9f96f00))
* **git:** drop -uall from compact status so output never exceeds raw ([7753e48](https://github.com/HomeserveFR/rtk/commit/7753e487b3595886d39492be9b43ecad26c826ca))
* **git:** drop state-hint extraction in compact status ([e91dee5](https://github.com/HomeserveFR/rtk/commit/e91dee568bdcca0933b137edccc077db9ff006fa))
* **git:** fix empty output when branch name contains '/' in git diff ([e070226](https://github.com/HomeserveFR/rtk/commit/e0702260a94377b6bbec5cb79d91d81cba17b0ec))
* **git:** fix empty output when branch name contains '/' in git diff ([13188a8](https://github.com/HomeserveFR/rtk/commit/13188a88b22f692157b89874f4c76287a0b3ecae)), closes [#1431](https://github.com/HomeserveFR/rtk/issues/1431)
* **git:** fix panic on multibyte chars in commit output ([4f4a6a0](https://github.com/HomeserveFR/rtk/commit/4f4a6a02ae299495848b644e087acc9da51d4f8c))
* **git:** fix panic on multibyte chars in commit output ([c5ec92f](https://github.com/HomeserveFR/rtk/commit/c5ec92fac8d358e100b12ed2f1e9277bc924bbdd))
* **git:** preserve full status paths and untracked files ([3ba1634](https://github.com/HomeserveFR/rtk/commit/3ba1634555c0b9818560c4f512af916620946181))
* **git:** propagate exit code on git status failure in compact path ([d86f007](https://github.com/HomeserveFR/rtk/commit/d86f0073ec294d75a705c49c95061bd2c09e2b18))
* **git:** propagate exit code on git status failure in compact path ([756c2a4](https://github.com/HomeserveFR/rtk/commit/756c2a4ce84424a17965810392b21c7320b12678))
* **git:** propagate exit code on git worktree list failure ([9a52647](https://github.com/HomeserveFR/rtk/commit/9a52647f6529120723a04e5323f2b38be5b22655))
* **git:** propagate exit code on git worktree list failure ([ebaaf8d](https://github.com/HomeserveFR/rtk/commit/ebaaf8db586a1a31904a122cd815242e183bd536))
* **git:** propagate exit code when commit fails instead of reporting ok ([2927248](https://github.com/HomeserveFR/rtk/commit/29272484de23b1cd1144d97ca6c334da1ee81a61))
* **git:** propagate exit code when commit fails instead of reporting ok ([e36dd8c](https://github.com/HomeserveFR/rtk/commit/e36dd8cbe7cf5f37b6c67115d6d53eccc90c94ab)), closes [#2494](https://github.com/HomeserveFR/rtk/issues/2494)
* **git:** remove -u short alias from --ultra-compact to fix git push -u ([6b76fdb](https://github.com/HomeserveFR/rtk/commit/6b76fdb87d7c54cfc2a1b0e6117dd78b8430910b))
* **git:** resolve status completeness conflicts ([6ebde6d](https://github.com/HomeserveFR/rtk/commit/6ebde6d2c277db648b6caefd7063a1bd1873fb6e))
* **git:** stream push output to avoid spurious 30s timeout ([#963](https://github.com/HomeserveFR/rtk/issues/963)) ([d6c5647](https://github.com/HomeserveFR/rtk/commit/d6c56475e818b52b89906baf3a6631aaa506a4c8))
* **git:** stream push output via FilterMode::Streaming ([#963](https://github.com/HomeserveFR/rtk/issues/963)) ([be51783](https://github.com/HomeserveFR/rtk/commit/be5178377fd7c155f70fda94dd134aa5a7b9361d))
* **git:** surface in-progress state in compact `rtk git status` ([017d0f9](https://github.com/HomeserveFR/rtk/commit/017d0f9ee6bb799717958d9f3fd3eee4b0e6ca3c))
* **go:** respect build failure exit status ([6873764](https://github.com/HomeserveFR/rtk/commit/68737644b761460451e93447b7f06bd8259b2161))
* **go:** respect build failure exit status ([f69ad6e](https://github.com/HomeserveFR/rtk/commit/f69ad6ed6f3f17b66e203613e3015fee517783f9))
* **gradlew:** satisfy semgrep dynamic-command-execution rule ([36ec02d](https://github.com/HomeserveFR/rtk/commit/36ec02d132731dbed41dcf4d124bf957f06695d0))
* **gradlew:** use resolved_command for system gradle fallback ([9e3a5ae](https://github.com/HomeserveFR/rtk/commit/9e3a5ae68d4adc3d7fc374f36235cb5164e6efc8))
* grep false negatives, output mangling, and truncation annotations ([de41533](https://github.com/HomeserveFR/rtk/commit/de415335ea069c06370855366945a3704579ee18))
* grep false negatives, output mangling, and truncation annotations ([9bdf435](https://github.com/HomeserveFR/rtk/commit/9bdf435e8de3a24be213b5d5ab359bd8e7737923))
* **grep:** adjust the command to fall through if the output would already be as small as possible ([09e1c0a](https://github.com/HomeserveFR/rtk/commit/09e1c0ad4b474631b8e058ce69ca2bbd46484c7f))
* **grep:** adjust the command to fall through if the output would already be as small as possible ([021827c](https://github.com/HomeserveFR/rtk/commit/021827c3c9965f6dd4059edc380b1a605b322f39))
* **grep:** code and test cleanup ([7d6255f](https://github.com/HomeserveFR/rtk/commit/7d6255f0e04b9c669f13c0f4cb281ca1029816eb))
* **grep:** command token duplication in output withsame value filename or positional arg ([57e9350](https://github.com/HomeserveFR/rtk/commit/57e935094b0c4b93702f94437f21bbd0248ecf49))
* **grep:** command token duplication in output withsame value filename or positional arg ([89ae19b](https://github.com/HomeserveFR/rtk/commit/89ae19b1cff8251e1b8a0ed590510bef2688bb7d))
* **grep:** correctly handle all flag shapes and never exceed raw output ([ee9e2f8](https://github.com/HomeserveFR/rtk/commit/ee9e2f8a2ad9618495dad0f10763f4891ae47be8))
* **grep:** correctly handle all flag shapes and never exceed raw output ([0adfae6](https://github.com/HomeserveFR/rtk/commit/0adfae6cf61a90a98a007a6ef4a8745ab6f42a31))
* **grep:** fix value-taking flags, -rN clusters, multi-path, and -e patterns ([c40b3ef](https://github.com/HomeserveFR/rtk/commit/c40b3ef9dbefeecff0408b0fd459b8376aeabdc1))
* **grep:** handle value-taking flags in tail position of short clusters ([acb3a2d](https://github.com/HomeserveFR/rtk/commit/acb3a2d5cd0a503883a420acebedb0043c4165a7))
* **grep:** left-to-right cluster scan, long value flags, format passthrough ([b7d93b5](https://github.com/HomeserveFR/rtk/commit/b7d93b509e67eee46de3bb518e7ca71429188a4b))
* **grep:** match real grep output and read piped stdin ([37ee6cf](https://github.com/HomeserveFR/rtk/commit/37ee6cf6fa7ecb1b511aafd0b111b68ba1d5c945))
* **grep:** NUL-separate file from line:content per review ([0e3a6f4](https://github.com/HomeserveFR/rtk/commit/0e3a6f48305c1302443cbe5206e5b5f7cffb671a))
* **grep:** parse single-file output containing colons ([be226d4](https://github.com/HomeserveFR/rtk/commit/be226d4f1dcdcc0df29ad6f9968be5ab37ed5c19))
* **grep:** parse single-file output containing colons ([#1554](https://github.com/HomeserveFR/rtk/issues/1554)) ([8e04ac4](https://github.com/HomeserveFR/rtk/commit/8e04ac4212ea2a7ec680b95a31e17b4c942e6209))
* **grep:** restore strip_r as explicit testable helper + pre-existing clippy fix ([8d29f75](https://github.com/HomeserveFR/rtk/commit/8d29f75833c9afe5eebdb5d6d1ce1743503421e7))
* **grep:** run the invoked engine instead of substituting rg for grep ([eafadce](https://github.com/HomeserveFR/rtk/commit/eafadcee0042411ab9d28339d865a626567a72b0))
* **grep:** stabilize argument parsing ([84616d1](https://github.com/HomeserveFR/rtk/commit/84616d131d77aa853b386b4fdb4a45b52b0c78aa))
* **grep:** stabilize argument parsing — trailing_var_arg, -v invert-match, --version passthrough, safe rg invocation ([d8c550e](https://github.com/HomeserveFR/rtk/commit/d8c550eefba41e112bd174d58844a803db6e432f))
* **grep:** surface error on exit code &gt;= 2 instead of false "0 matches" ([d727db3](https://github.com/HomeserveFR/rtk/commit/d727db3fa1f5b90d94cd8e1b893b6b10418b42bd)), closes [#2461](https://github.com/HomeserveFR/rtk/issues/2461)
* **grep:** surface the engine error and exit code, add nothing ([05f3c54](https://github.com/HomeserveFR/rtk/commit/05f3c54886e6d39476b1e65275c599fe4dc470a3))
* **grep:** use portable --null in system grep fallback (BSD/macOS) ([abe7d42](https://github.com/HomeserveFR/rtk/commit/abe7d4210e0fe5c0b9322ec5210c6a6aadaa3db5))
* handle GNU `--format=long` and `--format=verbose` long args ([8fcc0dc](https://github.com/HomeserveFR/rtk/commit/8fcc0dc56c0bbcdf0508bbf72897085348884fd5))
* head/tail multi-file rewrite falls back to native command ([#1362](https://github.com/HomeserveFR/rtk/issues/1362)) ([f75a10b](https://github.com/HomeserveFR/rtk/commit/f75a10b1a2bd824814247a03bded76fa49ddf663))
* honor explicit -n N limit for git log on merge commits ([26c8890](https://github.com/HomeserveFR/rtk/commit/26c88907d945ec81a25fe631a39dee3830faa0ec))
* honor explicit -n N limit for git log on merge commits ([b3adcb1](https://github.com/HomeserveFR/rtk/commit/b3adcb18ef762d8652272e2ea68c0f416f33c740))
* **hook:** collapse bash line continuations before matching ([#1564](https://github.com/HomeserveFR/rtk/issues/1564)) ([2543be5](https://github.com/HomeserveFR/rtk/commit/2543be59126f5b6825b48570a5b5fb99d0112dab))
* **hook:** collapse bash line continuations before matching ([#1572](https://github.com/HomeserveFR/rtk/issues/1572)) ([39f044e](https://github.com/HomeserveFR/rtk/commit/39f044efd87e5de74c60b090de69882297918dd9)), closes [#1564](https://github.com/HomeserveFR/rtk/issues/1564)
* **hook:** default Copilot CLI rewrite to 'ask' to preserve permission prompts ([69c10b6](https://github.com/HomeserveFR/rtk/commit/69c10b65887527d5cf95e2c48f8c1b58a1fd3077))
* **hook:** emit Copilot CLI-compatible hook config + strip BOM on Windows ([8fb29e2](https://github.com/HomeserveFR/rtk/commit/8fb29e2f75a34d9430be74975cccd30213e619aa))
* **hook:** omit permissionDecision so Copilot prompts for the rewritten command ([db483e6](https://github.com/HomeserveFR/rtk/commit/db483e6c58eccc917864a95282746f9fe52af23c))
* **hook:** preserve Copilot CLI toolArgs metadata when rewriting command ([6c5e440](https://github.com/HomeserveFR/rtk/commit/6c5e440d83b30168c61e4c4b0c79847414a7c509))
* **hook:** rewrite pytest under uv run ([c8722bd](https://github.com/HomeserveFR/rtk/commit/c8722bd55e4441ac377b9c141c5f445e62fe9ecc))
* **hooks/init:** preserve user content in copilot-instructions.md ([a04aa7e](https://github.com/HomeserveFR/rtk/commit/a04aa7e848a28bf5115bfb1d6b706fbff21ea112))
* **hooks/init:** preserve user content in copilot-instructions.md ([d108165](https://github.com/HomeserveFR/rtk/commit/d10816516b4c199b06af18278ab53c76d26c2d87))
* **hooks:** add regression test for windows native ([115e448](https://github.com/HomeserveFR/rtk/commit/115e44853b8cdd2d7af3af2b52c9c31e924a45d3))
* **hooks:** address transparent prefix review ([fdf0ed0](https://github.com/HomeserveFR/rtk/commit/fdf0ed0b597f1ebdc96a2793df2725a1e62bc65c))
* **hooks:** address transparent prefix review comments ([041de2b](https://github.com/HomeserveFR/rtk/commit/041de2b6baa6a27af7d9b429d807fbe887780c90))
* **hooks:** compose env and transparent prefixes ([b234bc6](https://github.com/HomeserveFR/rtk/commit/b234bc6db1ab301334412409a4cfd67fe99c58f0))
* **hook:** semgrep marker + regression tests for Copilot hook isolation ([557e57c](https://github.com/HomeserveFR/rtk/commit/557e57c9f9fe90b090d7bb62024d8bcddd81b732))
* **hooks:** make Cursor preToolUse rewrites work and stay visible ([2d6e10a](https://github.com/HomeserveFR/rtk/commit/2d6e10a923d18e022f5fdc4ed9b69ae0d43b2f79))
* **hooks:** make Cursor preToolUse rewrites work and stay visible ([f00977a](https://github.com/HomeserveFR/rtk/commit/f00977aa338ce6bafe8df69c271679951310b045))
* **hooks:** windows use 'rtk hook claude' no fallback ([da3c432](https://github.com/HomeserveFR/rtk/commit/da3c432201240f0da9627d8cc6bc70e5b7f8bdfe))
* **hooks:** windows use 'rtk hook claude' no fallback ([0e29650](https://github.com/HomeserveFR/rtk/commit/0e29650e11959730f4c4a2e6d6c0519e14dc8595))
* **hook:** treat uv run as a transparent prefix ([34441dd](https://github.com/HomeserveFR/rtk/commit/34441dd4648d5f73bf40988de0c9f2c839b3e988))
* **hook:** use maintainer regex suggestion for line continuation ([42ac86c](https://github.com/HomeserveFR/rtk/commit/42ac86ce2f5bedb011f84532c2112cd5093500ab))
* **init-uninstall:** uninstall removes --claude-md artifacts on Windows ([d395f97](https://github.com/HomeserveFR/rtk/commit/d395f975c3db7e1cbc825006091e1dcc3867844d))
* **init-uninstall:** uninstall removes --claude-md artifacts on Windows ([aad0db8](https://github.com/HomeserveFR/rtk/commit/aad0db8b5213bd0940ca05f684ecda87de0d93af))
* **init:** honor dry-run for Pi install and uninstall paths ([64ed4f8](https://github.com/HomeserveFR/rtk/commit/64ed4f85504d94ac54e481b289e11362a5f75fdd))
* **init:** make --pi route to Pi-only mode and skip CLAUDE.md injection ([2f163e3](https://github.com/HomeserveFR/rtk/commit/2f163e3a41cbc6e46c814b80976993a73df3bea0))
* **init:** preserve settings.json symlink during atomic write ([508192d](https://github.com/HomeserveFR/rtk/commit/508192dbdcc6a1a753afbd0c87f7255886fad2ea)), closes [#653](https://github.com/HomeserveFR/rtk/issues/653)
* **init:** respect CLAUDE_CONFIG_DIR for global paths ([05de9d3](https://github.com/HomeserveFR/rtk/commit/05de9d366aff627f044e0a40daf5fcbcf277ea30)), closes [#633](https://github.com/HomeserveFR/rtk/issues/633)
* **init:** use fs::canonicalize for symlink resolution ([f1474b4](https://github.com/HomeserveFR/rtk/commit/f1474b4c12ec3a3d9f8e46b14bfd8b2d70119137))
* **installer:** support Windows via Git Bash (MINGW/MSYS/Cygwin) ([8801f65](https://github.com/HomeserveFR/rtk/commit/8801f655176a0bdca051e61858572fa9834e9190))
* **install:** reject archive with path traversal before extraction ([#1250](https://github.com/HomeserveFR/rtk/issues/1250)) ([e827184](https://github.com/HomeserveFR/rtk/commit/e8271848d7d6b0d34c2ba5c2c3783ddc48247546))
* **install:** reject archive with path traversal before extraction ([#1250](https://github.com/HomeserveFR/rtk/issues/1250)) ([ac9b22c](https://github.com/HomeserveFR/rtk/commit/ac9b22c4d93f9089d30a3f28043cbe057e445f89))
* **install:** resolve version via redirect to avoid API rate limits ([f67ae3b](https://github.com/HomeserveFR/rtk/commit/f67ae3bcd2b1f0f843b969c3800ee6bf751894f4))
* **install:** resolve version via redirect to avoid GitHub API rate limits ([5e1a641](https://github.com/HomeserveFR/rtk/commit/5e1a64180f094ae456780a78b675f243312089c6))
* isolate cursor hook tests from local settings (determinist) ([d8ddefe](https://github.com/HomeserveFR/rtk/commit/d8ddefe78efe25c35bb2a2f9083f2eacb9dd7274))
* **json:** expand char boundary truncation test ([7840030](https://github.com/HomeserveFR/rtk/commit/784003055e85b5e6a51f69c2ce0b10662f1b36af))
* **json:** use char boundary when truncating long string values ([533894a](https://github.com/HomeserveFR/rtk/commit/533894a77ec5b8f7374547e994124bcf3a730f0b))
* **kubectl:** compact get pods and services aliases ([2dd0ec9](https://github.com/HomeserveFR/rtk/commit/2dd0ec91ab11feea13f5c40755f337208dcb3f7e))
* **kubectl:** compact get pods and services aliases ([b8172e5](https://github.com/HomeserveFR/rtk/commit/b8172e5b1de2fd3a27d992ffba484f01b47d84d4))
* **lints:** allow dead-code for main()-only-reachable TOML filter loader in test builds ([3c2a015](https://github.com/HomeserveFR/rtk/commit/3c2a01505d35993f37214bd2f5f169dd35e77ab8))
* **ls:** add LC_ALL=C and fallback to raw on unrecognized locale ([0d70760](https://github.com/HomeserveFR/rtk/commit/0d70760ef98749203dbaeaebe2323169436afdf3))
* **ls:** distinguish empty dir from unparseable locale content ([25727e3](https://github.com/HomeserveFR/rtk/commit/25727e343dd0eb6727d890e0e13dc53dfa08148c))
* **ls:** handle all file types (device, pipe, socket) in ls filter ([e456be1](https://github.com/HomeserveFR/rtk/commit/e456be1c1674a32839694446504310a2c16ce7dd))
* **ls:** handle device files (block, char, pipe, socket) in ls filter ([cac8ce7](https://github.com/HomeserveFR/rtk/commit/cac8ce775b695c5837b36ea788ba6812bcae214d)), closes [#844](https://github.com/HomeserveFR/rtk/issues/844)
* **ls:** LC_ALL=C + fallback to raw on unrecognized locale ([bf6d4b2](https://github.com/HomeserveFR/rtk/commit/bf6d4b2ea22f026d3ec4d909aef81156b0436509))
* **ls:** LC_ALL=C + fallback to raw on unrecognized locale ([b51a815](https://github.com/HomeserveFR/rtk/commit/b51a815451c18b935633f6690e6c3b93a29b97f8))
* **ls:** preserve permission info as octal when -l/-la is passed ([6c4dfc7](https://github.com/HomeserveFR/rtk/commit/6c4dfc727af0423318bf21a66d53474089d25bf4)), closes [#1672](https://github.com/HomeserveFR/rtk/issues/1672)
* **ls:** preserve permission info as octal when -l/-la is passed ([#1675](https://github.com/HomeserveFR/rtk/issues/1675)) ([6e76f91](https://github.com/HomeserveFR/rtk/commit/6e76f911d6dfffb47fea99417ecde89df36913e4))
* minor code cleanup, avoid duplicating logic ([20cac8a](https://github.com/HomeserveFR/rtk/commit/20cac8a4e7c2b7e0e2675dbcab4fbd0fb1ad79ed))
* minor print_manual_instructions regression ([6785a6c](https://github.com/HomeserveFR/rtk/commit/6785a6c7695d7273e722214a295249a84819b6f0))
* **mvn:** keep multi-module Reactor Summary rows ([4609102](https://github.com/HomeserveFR/rtk/commit/460910267b8a8876f4459ee93cbef074a61c39b6))
* **mvn:** match Surefire 3.x close lines, preserve failure stack trail ([cc152cd](https://github.com/HomeserveFR/rtk/commit/cc152cd2ac9bfd5085b1b178a78088c11a37b0ae))
* **mvn:** preserve compile-error continuation in filter_surefire ([97bd2a7](https://github.com/HomeserveFR/rtk/commit/97bd2a7787c459e2df396bb3d28b9660b35c5ec6))
* **mvn:** re-arm failure trail on per-test sublines ([1050cfe](https://github.com/HomeserveFR/rtk/commit/1050cfeadcc3fd2b34df3401c6ec3aa09f0cd199))
* **mvn:** strip post-failure help boilerplate in non-quiet mode ([df76528](https://github.com/HomeserveFR/rtk/commit/df76528dd36dba4a58163a4827d34fbb9e7c17ca))
* new rewite_command test call after rebase ([5cfb8e1](https://github.com/HomeserveFR/rtk/commit/5cfb8e1d2bdf85d60633868cb420aba9a7b923f4))
* **npm:** regex match end line ([5e84e94](https://github.com/HomeserveFR/rtk/commit/5e84e9471736fe58e89094854f4123ecb07c2d3b))
* **npx:** dispatch unknown tools to npx instead of npm ([2c4569c](https://github.com/HomeserveFR/rtk/commit/2c4569caa64d013ad4ada0b7580f9f16d8334c19)), closes [#815](https://github.com/HomeserveFR/rtk/issues/815)
* **openclaw:** no execSync to avoid async dangerous cmds ([f525cee](https://github.com/HomeserveFR/rtk/commit/f525ceecf4dbaa522d70b83ca36cac5992684a92))
* **openclaw:** no execSync to avoid async dangerous cmds ([1bb17f4](https://github.com/HomeserveFR/rtk/commit/1bb17f4fd18ef9470ba5a0c1341a35b26819da39))
* P0+P1 fixes from pre-merge review of hook engine ([df8e035](https://github.com/HomeserveFR/rtk/commit/df8e03558d4d6cc2f5cbac91c63ab1b3b51d3bcd))
* P0+P1 fixes from pre-merge review of hook engine ([d34389c](https://github.com/HomeserveFR/rtk/commit/d34389c3d0936c2b0790e14f450bb50a28a7edf7))
* **permissions:** &gt;&file redirect no allow + scope Gemini/Cursor config ([e16aa26](https://github.com/HomeserveFR/rtk/commit/e16aa26162a95bd99c954c0236b5353ffe89db00))
* **permissions:** &gt;&file redirect no allow + scope Gemini/Cursor config ([ce36297](https://github.com/HomeserveFR/rtk/commit/ce362970e5752bacfd3a356c7fa122fea94ff0b2))
* **permissions:** add test for cursor and gemini settings perm ([1ccf6e3](https://github.com/HomeserveFR/rtk/commit/1ccf6e3da72b6c2feff43bbc4d9fc3ed2e4cd083))
* **permissions:** add test for cursor and gemini settings perm ([f181184](https://github.com/HomeserveFR/rtk/commit/f181184b4017d71aa7f557148a2d7f1b872ab6d2))
* **permissions:** cursor and gemini use correct permissions settings file ([a4bb55e](https://github.com/HomeserveFR/rtk/commit/a4bb55efa9be1b0bf69ccc2cff9ddcbf2af7a48d))
* **permissions:** cursor and gemini use correct permissions settings file ([6ab149b](https://github.com/HomeserveFR/rtk/commit/6ab149ba3e41bb41b99794ef55d384c9be96b91b))
* **permissions:** glob_matches middle-wildcard matches commands without trailing args ([#1105](https://github.com/HomeserveFR/rtk/issues/1105)) ([3db8070](https://github.com/HomeserveFR/rtk/commit/3db8070b51b9a312fcca20a8460d3d6259cc38b7))
* **permissions:** never auto-allow not evaluable + defer to the agent ([952245d](https://github.com/HomeserveFR/rtk/commit/952245d39d099ed9a804dbba21bb0486f6aede16))
* **permissions:** never auto-allow not evaluable + defer to the agent ([cdcdb68](https://github.com/HomeserveFR/rtk/commit/cdcdb6863a3df709603dbed0a6205bf16e4e635f))
* **permissions:** never auto-allow not evaluable cmds, defer to hosts ([e1bc0bd](https://github.com/HomeserveFR/rtk/commit/e1bc0bd9d0e52d98323714a3b163c359d6a240d2))
* **permissions:** project-first config lookup for Gemini/Cursor ([f88b6be](https://github.com/HomeserveFR/rtk/commit/f88b6bec1323265cfced77c449bd795f2506cc90))
* **permissions:** project-first config lookup for Gemini/Cursor ([084fa84](https://github.com/HomeserveFR/rtk/commit/084fa84e9a58387b5d77ca68db8731d361a89f2b))
* **pipe:** apply the never-worse guard ([9d9ad7c](https://github.com/HomeserveFR/rtk/commit/9d9ad7cb177a1da22c4395dc6716fdf5e640a6f3))
* **pkg:** rtk is Apache 2.0 and no MIT ([fa11c6c](https://github.com/HomeserveFR/rtk/commit/fa11c6c3ebe55f36a0c09f15995333cda19a737a))
* **pkg:** rtk is Apache 2.0 and no MIT ([1875945](https://github.com/HomeserveFR/rtk/commit/1875945bf32b3cc8f7f4c8da81427e17ded74c7f))
* **pnpm:** install don't take a list of packages ([492aa76](https://github.com/HomeserveFR/rtk/commit/492aa76ed3842549d2a453becbf2782caba765f1))
* prevent crashes when output is piped ([acfd6c5](https://github.com/HomeserveFR/rtk/commit/acfd6c5889b00255064b13b83a39808cc57d2605))
* **provider:** sanatize more chars when encoding claude code project pathes ([653a209](https://github.com/HomeserveFR/rtk/commit/653a209485601c4f0ba22ca44cff3d11cb38fc5c))
* **provider:** sanatize more chars when encoding claude code project pathes ([5989ac9](https://github.com/HomeserveFR/rtk/commit/5989ac91b008dece0d36b62c2deb169a90d5063d)), closes [#2150](https://github.com/HomeserveFR/rtk/issues/2150)
* **pulumi:** address review feedback + JSON-safety ([888d1a8](https://github.com/HomeserveFR/rtk/commit/888d1a8f77861354e730ac8ae22067d0fd35c8c7))
* **pulumi:** keep Owner and version in pulumi-stack filter ([5cfe4d5](https://github.com/HomeserveFR/rtk/commit/5cfe4d5f87cecc7996cdbd837b7bf3dab2518a4e))
* **pulumi:** keep stack identity in pulumi-stack filter ([1f6e36b](https://github.com/HomeserveFR/rtk/commit/1f6e36b27ef4fd2237465c97a8e73fbe4e990f61))
* re-add env python as noisy dir ([4eefe2f](https://github.com/HomeserveFR/rtk/commit/4eefe2f225ea512a2f1bf800dd20c09994721108))
* **read:** make guard baseline faithful to cat/cat -n output ([9a2ad90](https://github.com/HomeserveFR/rtk/commit/9a2ad90360b39ba8786f6056188ee9a939a9db28))
* remove remaining noise and rework comments ([3c356b3](https://github.com/HomeserveFR/rtk/commit/3c356b32416be0815bee9e4364c20c4efa15d829))
* remove wrong cicd benchmark + npm test regex ([7e3690a](https://github.com/HomeserveFR/rtk/commit/7e3690a23ab158ca8e1e890650554e20e3a0c17b))
* rename ship.md to ship/SKILL.md to match develop ([5916ecd](https://github.com/HomeserveFR/rtk/commit/5916ecd86fb319c2519a0b4fb2891309833a3bb4))
* reset SIGPIPE to default handler to avoid panic ([49a094a](https://github.com/HomeserveFR/rtk/commit/49a094ac9ba7615a14f2ee0b8fad10932ffe76f7))
* resolve merge conflict artifacts in init.rs ([4830d50](https://github.com/HomeserveFR/rtk/commit/4830d50f6e3ad7adbd24ba11f3e392869723a020))
* **runner:** preserve fd separation on command failure ([e92d099](https://github.com/HomeserveFR/rtk/commit/e92d0993c93f0b732316dfa932d265aeca7488d6))
* **rust:** multi-line blocks used with tail hint ([4960630](https://github.com/HomeserveFR/rtk/commit/49606303d6738525c250149230752fb6133383d1))
* **security:** harden installer checksum, filter-trust, meta-command ([769b6ce](https://github.com/HomeserveFR/rtk/commit/769b6ce5a44ec696bf40d845a7fea35cdb5f7699))
* **security:** harden installer checksum, filter-trust, meta-command fallthrough ([9cc4937](https://github.com/HomeserveFR/rtk/commit/9cc4937dac3ba9aa27147699afe66a2842e7bffc))
* **security:** harden meta command list check ([069a089](https://github.com/HomeserveFR/rtk/commit/069a089c409193115b83fd27438d1bd73bf876b0))
* **security:** pin workflow actions to SHA, clean up tempfile on failure ([26b96ec](https://github.com/HomeserveFR/rtk/commit/26b96ec6c4f40f992ccffa190af9a4de8d7636b1))
* **security:** port permission hardening from master + Copilot CLI adaptation ([e1cd274](https://github.com/HomeserveFR/rtk/commit/e1cd274ab9f3d473b694547e511e5baf1eae9734))
* **security:** replace insecure tmp, lock git perm, set sha for actions ([54d1f87](https://github.com/HomeserveFR/rtk/commit/54d1f8736f4acdd0667eb86c81d0e4c7843306f4))
* **security:** replace insecure tmp, lock git workflow perm ([cd6ac2f](https://github.com/HomeserveFR/rtk/commit/cd6ac2f47a008c6dca04b567faf68aaedfd87ca9))
* semgrep markers on test-fixture sensitive paths ([66d66b1](https://github.com/HomeserveFR/rtk/commit/66d66b1fe6293e0f93d9797ae04e72b7ca40eaa0))
* **stream:** add semgrep flag for sh tests ([7cfcdbe](https://github.com/HomeserveFR/rtk/commit/7cfcdbec8681b15b794b6aef982ccb38feb79fd7))
* **stream:** add semgrep flag for sh tests ([d327724](https://github.com/HomeserveFR/rtk/commit/d327724f814b6875903366db0b0616780b454ad1))
* **stream:** missing stderr fields ([a1d46f3](https://github.com/HomeserveFR/rtk/commit/a1d46f39c291e3356b9c26a062bde05ba1de591a))
* **stream:** route to respective fd ([605e335](https://github.com/HomeserveFR/rtk/commit/605e335f0546d2ed8554a95e7749a0b494c510e3))
* **stream:** route to respective fd ([81a1be6](https://github.com/HomeserveFR/rtk/commit/81a1be6a744942515347dd296ddcf7d9f126200d))
* **tee:** safe truncation caps and compose-ps tee content fix ([548e4dd](https://github.com/HomeserveFR/rtk/commit/548e4dd995d5de6e52d7c8e7bb0a0f81fa2c0328))
* **tee:** safe truncation caps and tee/hint coverage ([15a0d2e](https://github.com/HomeserveFR/rtk/commit/15a0d2e7d6e3f33442675f502ed8bc868710dfd6))
* **tests:** resync & list oc as passthrough for test ([444f1c0](https://github.com/HomeserveFR/rtk/commit/444f1c09082f8a9a843499980f89b8c0682ddfef))
* **tests:** update init.rs test calls for dry_run parameter ([add1464](https://github.com/HomeserveFR/rtk/commit/add14643886e1b2c5450056433e577c003872e4d))
* **tests:** use rewrite_command_no_prefixes in line-continuation tests ([0ec99de](https://github.com/HomeserveFR/rtk/commit/0ec99de8f4ef102c10a827b57636278080e2f3cf))
* **tests:** windows regression test fix path ([13a73dd](https://github.com/HomeserveFR/rtk/commit/13a73ddfd78460560a1f5fde94b54b1f848b41b5))
* **tracking:** test env path ([70b36b4](https://github.com/HomeserveFR/rtk/commit/70b36b4dbc3e147219ad87cf539d073523b86a85))
* **truncate:** global caps reduce (avoid underflow and 0 results) ([d5a1731](https://github.com/HomeserveFR/rtk/commit/d5a17315c52487be2d043e0058a4f7d91ec3d2bc))
* **vitest:** add passthrough recovery hint ([f9469d1](https://github.com/HomeserveFR/rtk/commit/f9469d12cfb48a6dda2b8c0578a7d5696804ae5f))
* **vitest:** preserve explicit reporters ([e3f60e9](https://github.com/HomeserveFR/rtk/commit/e3f60e982261cd4a488a9f4593c40b13738f5f35))
* **vitest:** preserve explicit reporters ([e9b82fc](https://github.com/HomeserveFR/rtk/commit/e9b82fc2bbd8100cbc200ae3dba6de49a05bcb26))

## [0.40.0](https://github.com/HomeserveFR/rtk/compare/v0.39.0...v0.40.0) (2026-05-12)


### Features

* **cicd:** add auto next release parser ([bf24972](https://github.com/HomeserveFR/rtk/commit/bf24972e7d463f0432b8315e3035e9eb13ff062f))
* **cicd:** target develop branch ([63da7da](https://github.com/HomeserveFR/rtk/commit/63da7dafd61b5f65115989aeda01f666a64457ff))
* **gradlew:** add Gradle/gradlew support with streaming filters ([71d285f](https://github.com/HomeserveFR/rtk/commit/71d285fc42d2a97d6d1472bb96fff2db9ab39bab))
* **gradlew:** Gradle support for Android/Kotlin developers ([833026b](https://github.com/HomeserveFR/rtk/commit/833026b893822be4e1c64d22d640e979cd9eff51))
* **hermes:** add Hermes Agent support via rtk init --agent hermes ([55f998d](https://github.com/HomeserveFR/rtk/commit/55f998d08cd80ece970fe5e61eaae3533512288b))
* **hermes:** add rtk integration ([9d3b99d](https://github.com/HomeserveFR/rtk/commit/9d3b99dec8516fd32071d151306b5bb6fd4d06e3))
* **hooks:** add transparent_prefixes config for wrapper commands ([998f1ee](https://github.com/HomeserveFR/rtk/commit/998f1ee0a3cf8d73ea0d6d87c121117f351e4992))
* **init:** add --dry-run flag to preview changes without writing ([172ec54](https://github.com/HomeserveFR/rtk/commit/172ec54580ddb0d737ef3e3be8a075eaeeb0a01b))


### Bug Fixes

* **cicd:** match ":" for body prefix to catch ([5987333](https://github.com/HomeserveFR/rtk/commit/5987333209cd59c1e22f9e0b247ab390cb431dbf))
* **cicd:** match allowed repo list in pr bodies ([b1233ab](https://github.com/HomeserveFR/rtk/commit/b1233ab3fbc0927145d5c0f763725b098fc7dd99))
* **cicd:** pr-target clean msg + git app token ([e4c3ed7](https://github.com/HomeserveFR/rtk/commit/e4c3ed7d889ede726df7986ade94a4714c7c7f99))
* **cicd:** pr-target clean msg + git app token ([4ebda52](https://github.com/HomeserveFR/rtk/commit/4ebda52f5ab898f9c0e8c610cc51b36a63e6eefa))
* **cicd:** use GITHUB_TOKEN instead of upstream GitHub App secrets ([dabd168](https://github.com/HomeserveFR/rtk/commit/dabd168c6ab4b32dcd24cf0aff5c06c8f5900685))
* **cicd:** use GITHUB_TOKEN instead of upstream GitHub App secrets ([b3e1f92](https://github.com/HomeserveFR/rtk/commit/b3e1f920cf4b81306308314a02be86942c560826))
* correct ARCHITECTURE.md path in README links ([2a41e03](https://github.com/HomeserveFR/rtk/commit/2a41e039903049543aa6c69482747eddcce9ee5a))
* correct ARCHITECTURE.md path in README links ([f2da381](https://github.com/HomeserveFR/rtk/commit/f2da381ae2353d31dd7252af6c868c56f6aa3db8))
* **curl:** gate force_tee_hint, extend JSON heuristic, avoid full-body alloc ([2ed53c7](https://github.com/HomeserveFR/rtk/commit/2ed53c7fa26922860af20c445b39cbb66862f180))
* **curl:** JSON passthrough + IsTerminal gate to prevent invalid JSON output ([02da3d0](https://github.com/HomeserveFR/rtk/commit/02da3d070271f800731a94a3249f3feb9dd7c7b8)), closes [#1536](https://github.com/HomeserveFR/rtk/issues/1536) [#1282](https://github.com/HomeserveFR/rtk/issues/1282)
* don't inject -json for go test -bench runs ([380a7c9](https://github.com/HomeserveFR/rtk/commit/380a7c9f1189fafe7d0b878b3821a720ac6ab4b2))
* don't inject -json for go test -bench runs ([b058c96](https://github.com/HomeserveFR/rtk/commit/b058c960f48535227cdec93392a70ee84f3cd2ee)), closes [#1609](https://github.com/HomeserveFR/rtk/issues/1609)
* dotnet cmd test flakiness ([17ffe62](https://github.com/HomeserveFR/rtk/commit/17ffe624d415f05ca4c29e97ca650594778231be))
* **dotnet:** 🐛 format build/test/restore output sections ([106305b](https://github.com/HomeserveFR/rtk/commit/106305b1978ad5fdd47139d3543cfa53a5e8172e))
* **dotnet:** 🐛 format build/test/restore output summaries ([271bc53](https://github.com/HomeserveFR/rtk/commit/271bc53f35c23b39dc42002e8eb3032557f845ec))
* **dotnet:** 🐛 format warnings section in build/test/restore outputs ([c5245d7](https://github.com/HomeserveFR/rtk/commit/c5245d74fafc066072615d804c27d5c2892db7d9))
* **dotnet:** move build/test/restore status line to the bottom ([ed161b0](https://github.com/HomeserveFR/rtk/commit/ed161b0a33a2a784bb933792501aa2747b0df3c3)), closes [#1574](https://github.com/HomeserveFR/rtk/issues/1574)
* **git:** address review feedback on status state surfacing ([316e65e](https://github.com/HomeserveFR/rtk/commit/316e65ef5baa6b926725b8d9a08c8d2ab52c159d))
* **git:** compact in-progress status state ([cff391e](https://github.com/HomeserveFR/rtk/commit/cff391e50b5fa89ae83eed5fd4274c7c444d37f0))
* **git:** drop state-hint extraction in compact status ([e91dee5](https://github.com/HomeserveFR/rtk/commit/e91dee568bdcca0933b137edccc077db9ff006fa))
* **git:** surface in-progress state in compact `rtk git status` ([017d0f9](https://github.com/HomeserveFR/rtk/commit/017d0f9ee6bb799717958d9f3fd3eee4b0e6ca3c))
* **gradlew:** satisfy semgrep dynamic-command-execution rule ([36ec02d](https://github.com/HomeserveFR/rtk/commit/36ec02d132731dbed41dcf4d124bf957f06695d0))
* **gradlew:** use resolved_command for system gradle fallback ([9e3a5ae](https://github.com/HomeserveFR/rtk/commit/9e3a5ae68d4adc3d7fc374f36235cb5164e6efc8))
* **grep:** adjust the command to fall through if the output would already be as small as possible ([09e1c0a](https://github.com/HomeserveFR/rtk/commit/09e1c0ad4b474631b8e058ce69ca2bbd46484c7f))
* head/tail multi-file rewrite falls back to native command ([#1362](https://github.com/HomeserveFR/rtk/issues/1362)) ([f75a10b](https://github.com/HomeserveFR/rtk/commit/f75a10b1a2bd824814247a03bded76fa49ddf663))
* **hooks:** address transparent prefix review ([fdf0ed0](https://github.com/HomeserveFR/rtk/commit/fdf0ed0b597f1ebdc96a2793df2725a1e62bc65c))
* **hooks:** address transparent prefix review comments ([041de2b](https://github.com/HomeserveFR/rtk/commit/041de2b6baa6a27af7d9b429d807fbe887780c90))
* **hooks:** compose env and transparent prefixes ([b234bc6](https://github.com/HomeserveFR/rtk/commit/b234bc6db1ab301334412409a4cfd67fe99c58f0))
* **hooks:** make Cursor preToolUse rewrites work and stay visible ([2d6e10a](https://github.com/HomeserveFR/rtk/commit/2d6e10a923d18e022f5fdc4ed9b69ae0d43b2f79))
* **hooks:** make Cursor preToolUse rewrites work and stay visible ([f00977a](https://github.com/HomeserveFR/rtk/commit/f00977aa338ce6bafe8df69c271679951310b045))
* **init-uninstall:** uninstall removes --claude-md artifacts on Windows ([d395f97](https://github.com/HomeserveFR/rtk/commit/d395f975c3db7e1cbc825006091e1dcc3867844d))
* **init-uninstall:** uninstall removes --claude-md artifacts on Windows ([aad0db8](https://github.com/HomeserveFR/rtk/commit/aad0db8b5213bd0940ca05f684ecda87de0d93af))
* **installer:** support Windows via Git Bash (MINGW/MSYS/Cygwin) ([8801f65](https://github.com/HomeserveFR/rtk/commit/8801f655176a0bdca051e61858572fa9834e9190))
* **json:** expand char boundary truncation test ([7840030](https://github.com/HomeserveFR/rtk/commit/784003055e85b5e6a51f69c2ce0b10662f1b36af))
* **json:** use char boundary when truncating long string values ([533894a](https://github.com/HomeserveFR/rtk/commit/533894a77ec5b8f7374547e994124bcf3a730f0b))
* **ls:** handle all file types (device, pipe, socket) in ls filter ([e456be1](https://github.com/HomeserveFR/rtk/commit/e456be1c1674a32839694446504310a2c16ce7dd))
* **ls:** handle device files (block, char, pipe, socket) in ls filter ([cac8ce7](https://github.com/HomeserveFR/rtk/commit/cac8ce775b695c5837b36ea788ba6812bcae214d)), closes [#844](https://github.com/HomeserveFR/rtk/issues/844)
* **ls:** LC_ALL=C + fallback to raw on unrecognized locale ([bf6d4b2](https://github.com/HomeserveFR/rtk/commit/bf6d4b2ea22f026d3ec4d909aef81156b0436509))
* minor code cleanup, avoid duplicating logic ([20cac8a](https://github.com/HomeserveFR/rtk/commit/20cac8a4e7c2b7e0e2675dbcab4fbd0fb1ad79ed))
* new rewite_command test call after rebase ([5cfb8e1](https://github.com/HomeserveFR/rtk/commit/5cfb8e1d2bdf85d60633868cb420aba9a7b923f4))
* **pnpm:** install don't take a list of packages ([492aa76](https://github.com/HomeserveFR/rtk/commit/492aa76ed3842549d2a453becbf2782caba765f1))
* resolve merge conflict artifacts in init.rs ([4830d50](https://github.com/HomeserveFR/rtk/commit/4830d50f6e3ad7adbd24ba11f3e392869723a020))
* **stream:** add semgrep flag for sh tests ([7cfcdbe](https://github.com/HomeserveFR/rtk/commit/7cfcdbec8681b15b794b6aef982ccb38feb79fd7))
* **stream:** add semgrep flag for sh tests ([d327724](https://github.com/HomeserveFR/rtk/commit/d327724f814b6875903366db0b0616780b454ad1))

## [0.39.0](https://github.com/HomeserveFR/rtk/compare/v0.38.0...v0.39.0) (2026-05-12)


### Features

* **cicd:** add auto next release parser ([bf24972](https://github.com/HomeserveFR/rtk/commit/bf24972e7d463f0432b8315e3035e9eb13ff062f))
* **cicd:** target develop branch ([63da7da](https://github.com/HomeserveFR/rtk/commit/63da7dafd61b5f65115989aeda01f666a64457ff))
* **gradlew:** add Gradle/gradlew support with streaming filters ([71d285f](https://github.com/HomeserveFR/rtk/commit/71d285fc42d2a97d6d1472bb96fff2db9ab39bab))
* **gradlew:** Gradle support for Android/Kotlin developers ([833026b](https://github.com/HomeserveFR/rtk/commit/833026b893822be4e1c64d22d640e979cd9eff51))
* **hermes:** add Hermes Agent support via rtk init --agent hermes ([55f998d](https://github.com/HomeserveFR/rtk/commit/55f998d08cd80ece970fe5e61eaae3533512288b))
* **hermes:** add rtk integration ([9d3b99d](https://github.com/HomeserveFR/rtk/commit/9d3b99dec8516fd32071d151306b5bb6fd4d06e3))
* **hooks:** add transparent_prefixes config for wrapper commands ([998f1ee](https://github.com/HomeserveFR/rtk/commit/998f1ee0a3cf8d73ea0d6d87c121117f351e4992))
* **init:** add --dry-run flag to preview changes without writing ([172ec54](https://github.com/HomeserveFR/rtk/commit/172ec54580ddb0d737ef3e3be8a075eaeeb0a01b))
* **release:** re-enable Linux x86_64 and Windows x86_64 binaries ([9446a17](https://github.com/HomeserveFR/rtk/commit/9446a17213ef2c8a6403db0ebaa98a0d84ef651b))


### Bug Fixes

* **benchmark:** benchmark capture all fd only stream ([c590bd6](https://github.com/HomeserveFR/rtk/commit/c590bd69329bb82608666958c7e06bf169a7d577))
* **benchmark:** capture all fd for stream cmd benchmark ([e6c2523](https://github.com/HomeserveFR/rtk/commit/e6c2523be1180772e40c175e2f9a523d349fb13d))
* **cicd:** match ":" for body prefix to catch ([5987333](https://github.com/HomeserveFR/rtk/commit/5987333209cd59c1e22f9e0b247ab390cb431dbf))
* **cicd:** match allowed repo list in pr bodies ([b1233ab](https://github.com/HomeserveFR/rtk/commit/b1233ab3fbc0927145d5c0f763725b098fc7dd99))
* **cicd:** pr-target clean msg + git app token ([e4c3ed7](https://github.com/HomeserveFR/rtk/commit/e4c3ed7d889ede726df7986ade94a4714c7c7f99))
* **cicd:** pr-target clean msg + git app token ([4ebda52](https://github.com/HomeserveFR/rtk/commit/4ebda52f5ab898f9c0e8c610cc51b36a63e6eefa))
* **cicd:** use GITHUB_TOKEN instead of upstream GitHub App secrets ([dabd168](https://github.com/HomeserveFR/rtk/commit/dabd168c6ab4b32dcd24cf0aff5c06c8f5900685))
* **cicd:** use GITHUB_TOKEN instead of upstream GitHub App secrets ([b3e1f92](https://github.com/HomeserveFR/rtk/commit/b3e1f920cf4b81306308314a02be86942c560826))
* correct ARCHITECTURE.md path in README links ([2a41e03](https://github.com/HomeserveFR/rtk/commit/2a41e039903049543aa6c69482747eddcce9ee5a))
* correct ARCHITECTURE.md path in README links ([f2da381](https://github.com/HomeserveFR/rtk/commit/f2da381ae2353d31dd7252af6c868c56f6aa3db8))
* **curl:** gate force_tee_hint, extend JSON heuristic, avoid full-body alloc ([2ed53c7](https://github.com/HomeserveFR/rtk/commit/2ed53c7fa26922860af20c445b39cbb66862f180))
* **curl:** JSON passthrough + IsTerminal gate to prevent invalid JSON output ([02da3d0](https://github.com/HomeserveFR/rtk/commit/02da3d070271f800731a94a3249f3feb9dd7c7b8)), closes [#1536](https://github.com/HomeserveFR/rtk/issues/1536) [#1282](https://github.com/HomeserveFR/rtk/issues/1282)
* don't inject -json for go test -bench runs ([380a7c9](https://github.com/HomeserveFR/rtk/commit/380a7c9f1189fafe7d0b878b3821a720ac6ab4b2))
* don't inject -json for go test -bench runs ([b058c96](https://github.com/HomeserveFR/rtk/commit/b058c960f48535227cdec93392a70ee84f3cd2ee)), closes [#1609](https://github.com/HomeserveFR/rtk/issues/1609)
* dotnet cmd test flakiness ([17ffe62](https://github.com/HomeserveFR/rtk/commit/17ffe624d415f05ca4c29e97ca650594778231be))
* **dotnet:** 🐛 format build/test/restore output sections ([106305b](https://github.com/HomeserveFR/rtk/commit/106305b1978ad5fdd47139d3543cfa53a5e8172e))
* **dotnet:** 🐛 format build/test/restore output summaries ([271bc53](https://github.com/HomeserveFR/rtk/commit/271bc53f35c23b39dc42002e8eb3032557f845ec))
* **dotnet:** 🐛 format warnings section in build/test/restore outputs ([c5245d7](https://github.com/HomeserveFR/rtk/commit/c5245d74fafc066072615d804c27d5c2892db7d9))
* **dotnet:** move build/test/restore status line to the bottom ([ed161b0](https://github.com/HomeserveFR/rtk/commit/ed161b0a33a2a784bb933792501aa2747b0df3c3)), closes [#1574](https://github.com/HomeserveFR/rtk/issues/1574)
* **formula:** use brew tap install and auto-update formula on release ([c634a92](https://github.com/HomeserveFR/rtk/commit/c634a921268156d421decb820f5dc1be1a4e9eeb))
* **git:** address review feedback on status state surfacing ([316e65e](https://github.com/HomeserveFR/rtk/commit/316e65ef5baa6b926725b8d9a08c8d2ab52c159d))
* **git:** compact in-progress status state ([cff391e](https://github.com/HomeserveFR/rtk/commit/cff391e50b5fa89ae83eed5fd4274c7c444d37f0))
* **git:** drop state-hint extraction in compact status ([e91dee5](https://github.com/HomeserveFR/rtk/commit/e91dee568bdcca0933b137edccc077db9ff006fa))
* **git:** surface in-progress state in compact `rtk git status` ([017d0f9](https://github.com/HomeserveFR/rtk/commit/017d0f9ee6bb799717958d9f3fd3eee4b0e6ca3c))
* **gradlew:** satisfy semgrep dynamic-command-execution rule ([36ec02d](https://github.com/HomeserveFR/rtk/commit/36ec02d132731dbed41dcf4d124bf957f06695d0))
* **gradlew:** use resolved_command for system gradle fallback ([9e3a5ae](https://github.com/HomeserveFR/rtk/commit/9e3a5ae68d4adc3d7fc374f36235cb5164e6efc8))
* **grep:** adjust the command to fall through if the output would already be as small as possible ([09e1c0a](https://github.com/HomeserveFR/rtk/commit/09e1c0ad4b474631b8e058ce69ca2bbd46484c7f))
* head/tail multi-file rewrite falls back to native command ([#1362](https://github.com/HomeserveFR/rtk/issues/1362)) ([f75a10b](https://github.com/HomeserveFR/rtk/commit/f75a10b1a2bd824814247a03bded76fa49ddf663))
* **hooks:** address transparent prefix review ([fdf0ed0](https://github.com/HomeserveFR/rtk/commit/fdf0ed0b597f1ebdc96a2793df2725a1e62bc65c))
* **hooks:** address transparent prefix review comments ([041de2b](https://github.com/HomeserveFR/rtk/commit/041de2b6baa6a27af7d9b429d807fbe887780c90))
* **hooks:** compose env and transparent prefixes ([b234bc6](https://github.com/HomeserveFR/rtk/commit/b234bc6db1ab301334412409a4cfd67fe99c58f0))
* **hooks:** make Cursor preToolUse rewrites work and stay visible ([2d6e10a](https://github.com/HomeserveFR/rtk/commit/2d6e10a923d18e022f5fdc4ed9b69ae0d43b2f79))
* **hooks:** make Cursor preToolUse rewrites work and stay visible ([f00977a](https://github.com/HomeserveFR/rtk/commit/f00977aa338ce6bafe8df69c271679951310b045))
* **init-uninstall:** uninstall removes --claude-md artifacts on Windows ([d395f97](https://github.com/HomeserveFR/rtk/commit/d395f975c3db7e1cbc825006091e1dcc3867844d))
* **init-uninstall:** uninstall removes --claude-md artifacts on Windows ([aad0db8](https://github.com/HomeserveFR/rtk/commit/aad0db8b5213bd0940ca05f684ecda87de0d93af))
* **installer:** support Windows via Git Bash (MINGW/MSYS/Cygwin) ([8801f65](https://github.com/HomeserveFR/rtk/commit/8801f655176a0bdca051e61858572fa9834e9190))
* **json:** expand char boundary truncation test ([7840030](https://github.com/HomeserveFR/rtk/commit/784003055e85b5e6a51f69c2ce0b10662f1b36af))
* **json:** use char boundary when truncating long string values ([533894a](https://github.com/HomeserveFR/rtk/commit/533894a77ec5b8f7374547e994124bcf3a730f0b))
* **ls:** handle all file types (device, pipe, socket) in ls filter ([e456be1](https://github.com/HomeserveFR/rtk/commit/e456be1c1674a32839694446504310a2c16ce7dd))
* **ls:** handle device files (block, char, pipe, socket) in ls filter ([cac8ce7](https://github.com/HomeserveFR/rtk/commit/cac8ce775b695c5837b36ea788ba6812bcae214d)), closes [#844](https://github.com/HomeserveFR/rtk/issues/844)
* **ls:** LC_ALL=C + fallback to raw on unrecognized locale ([bf6d4b2](https://github.com/HomeserveFR/rtk/commit/bf6d4b2ea22f026d3ec4d909aef81156b0436509))
* minor code cleanup, avoid duplicating logic ([20cac8a](https://github.com/HomeserveFR/rtk/commit/20cac8a4e7c2b7e0e2675dbcab4fbd0fb1ad79ed))
* new rewite_command test call after rebase ([5cfb8e1](https://github.com/HomeserveFR/rtk/commit/5cfb8e1d2bdf85d60633868cb420aba9a7b923f4))
* **pnpm:** install don't take a list of packages ([492aa76](https://github.com/HomeserveFR/rtk/commit/492aa76ed3842549d2a453becbf2782caba765f1))
* resolve merge conflict artifacts in init.rs ([4830d50](https://github.com/HomeserveFR/rtk/commit/4830d50f6e3ad7adbd24ba11f3e392869723a020))
* **stream:** add semgrep flag for sh tests ([7cfcdbe](https://github.com/HomeserveFR/rtk/commit/7cfcdbec8681b15b794b6aef982ccb38feb79fd7))
* **stream:** add semgrep flag for sh tests ([d327724](https://github.com/HomeserveFR/rtk/commit/d327724f814b6875903366db0b0616780b454ad1))
* **stream:** route to respective fd ([605e335](https://github.com/HomeserveFR/rtk/commit/605e335f0546d2ed8554a95e7749a0b494c510e3))
* **stream:** route to respective fd ([81a1be6](https://github.com/HomeserveFR/rtk/commit/81a1be6a744942515347dd296ddcf7d9f126200d))

## [0.39.1](https://github.com/HomeserveFR/rtk/compare/v0.39.0...v0.39.1) (2026-04-29)


### Bug Fixes

* **installer:** support Windows via Git Bash (MINGW/MSYS/Cygwin) ([8801f65](https://github.com/HomeserveFR/rtk/commit/8801f655176a0bdca051e61858572fa9834e9190))

## [0.39.0](https://github.com/HomeserveFR/rtk/compare/v0.38.1...v0.39.0) (2026-04-29)


### Features

* **release:** re-enable Linux x86_64 and Windows x86_64 binaries ([9446a17](https://github.com/HomeserveFR/rtk/commit/9446a17213ef2c8a6403db0ebaa98a0d84ef651b))

## [0.38.1](https://github.com/HomeserveFR/rtk/compare/v0.38.0...v0.38.1) (2026-04-28)


### Bug Fixes

* **formula:** use brew tap install and auto-update formula on release ([c634a92](https://github.com/HomeserveFR/rtk/commit/c634a921268156d421decb820f5dc1be1a4e9eeb))

## [0.38.0](https://github.com/HomeserveFR/rtk/compare/v0.37.2...v0.38.0) (2026-04-28)


### Features

* 9-tool AI agent support + emoji removal ([#704](https://github.com/HomeserveFR/rtk/issues/704)) ([737dada](https://github.com/HomeserveFR/rtk/commit/737dada4a56c0d7a482cc438e7280340d634f75d))
* add 11 new TOML built-in filters (xcodebuild, jq, basedpyright, ty, skopeo, stat, biome, oxlint, jj, ssh, gcc) ([#490](https://github.com/HomeserveFR/rtk/issues/490)) ([e5e2f87](https://github.com/HomeserveFR/rtk/commit/e5e2f8760679a01388235efd3f43a0a0ae82f1f6))
* add 32 TOML-filtered commands to hook rewrite rules ([#475](https://github.com/HomeserveFR/rtk/issues/475)) ([91289d7](https://github.com/HomeserveFR/rtk/commit/91289d761b289c4f85556db4c667bf1d8ebe6ce5))
* add Claude Code skills for PR and issue triage ([#343](https://github.com/HomeserveFR/rtk/issues/343)) ([6ad6ffe](https://github.com/HomeserveFR/rtk/commit/6ad6ffeccee9b622013f8e1357b6ca4c94aacb59))
* add Cline/Roo Code support via rtk init --agent cline ([#701](https://github.com/HomeserveFR/rtk/issues/701)) ([#702](https://github.com/HomeserveFR/rtk/issues/702)) ([d921cc4](https://github.com/HomeserveFR/rtk/commit/d921cc4fa0324843c82523085cca2014b075a12e))
* add Cursor Agent support via --agent flag ([#595](https://github.com/HomeserveFR/rtk/issues/595)) ([c3917e4](https://github.com/HomeserveFR/rtk/commit/c3917e4de2a21f9507abf73b09921a6be36a9aed))
* add Gemini CLI support via rtk init --gemini ([#573](https://github.com/HomeserveFR/rtk/issues/573)) ([f16853a](https://github.com/HomeserveFR/rtk/commit/f16853ae8a539d6095b8e3693d64a82708d427ae))
* add OpenCode plugin support ([#300](https://github.com/HomeserveFR/rtk/issues/300)) ([064cb3e](https://github.com/HomeserveFR/rtk/commit/064cb3ea65fd499ac0d58c2e76004f06ca1a6e1e))
* add rtk session command for adoption overview ([be67d66](https://github.com/HomeserveFR/rtk/commit/be67d660100c06a0751c08d943dc884ad5bff6a3))
* add rtk session command for adoption overview ([12d44c4](https://github.com/HomeserveFR/rtk/commit/12d44c4068d7d4f65d5bd7551af29ab5a2352ed1)), closes [#487](https://github.com/HomeserveFR/rtk/issues/487)
* add structured dotnet support (build/test/restore/format) ([a8dbe33](https://github.com/HomeserveFR/rtk/commit/a8dbe33b84320207323c738d76d6ef3dbb470298))
* add Windsurf support via rtk init --agent windsurf ([#695](https://github.com/HomeserveFR/rtk/issues/695)) ([#697](https://github.com/HomeserveFR/rtk/issues/697)) ([86d5069](https://github.com/HomeserveFR/rtk/commit/86d50698c18279c0c5e448ebeaaa5d6f62836cba))
* add worktree slash commands for isolated development ([#364](https://github.com/HomeserveFR/rtk/issues/364)) ([ab83e79](https://github.com/HomeserveFR/rtk/commit/ab83e7933ebc26ca76f843d33285729875efb913))
* **aws:** expand CLI filters from 8 to 25 subcommands ([402c48e](https://github.com/HomeserveFR/rtk/commit/402c48e66988e638a5b4f4dd193238fc1d0fe18f))
* **aws:** expand CLI filters from 8 to 25 subcommands ([d1b37ce](https://github.com/HomeserveFR/rtk/commit/d1b37ced0154ad2d78409191bf5be3215a93a18a))
* **benchmark:** add multipass VM integration test suite ([6e7863b](https://github.com/HomeserveFR/rtk/commit/6e7863bf313b0d18a47cf0ca2cdaea03cc2ed900))
* **benchmark:** add multipass VM integration test suite ([d22759b](https://github.com/HomeserveFR/rtk/commit/d22759b8c5254ad9c4a455f10cb7de75e92df581))
* **benchmark:** add Swift ecosystem tests (6 commands + savings) ([1fbb6d9](https://github.com/HomeserveFR/rtk/commit/1fbb6d935b4a0d031a7862cba312eebe1303ba9b))
* Claude Code tooling — 2 agents, 7 commands, 2 rules, 4 skills ([#491](https://github.com/HomeserveFR/rtk/issues/491)) ([7b7a5ae](https://github.com/HomeserveFR/rtk/commit/7b7a5ae4b6d23fbb882ed7d5e815e2ed0672c46c))
* **copilot:** add Copilot hook support (VS Code + CLI) ([#605](https://github.com/HomeserveFR/rtk/issues/605)) ([0800bbe](https://github.com/HomeserveFR/rtk/commit/0800bbecef3c1744336aaab36f6888066a258c2e))
* **core:** binary hook w/ native cmd exec + streaming ([7b0f5e1](https://github.com/HomeserveFR/rtk/commit/7b0f5e1ba9b83ff6ce214cd481f7c9eac1d5f87b))
* **discover:** handle more npm/npx/pnpm/pnpx patterns ([9e96caa](https://github.com/HomeserveFR/rtk/commit/9e96caa0a18a95c84da82ba57716a9d3ef86d0c8))
* **discover:** handle more npm/npx/pnpm/pnpx patterns ([bab3a53](https://github.com/HomeserveFR/rtk/commit/bab3a53f24f95a4a5821b23712f0b7f2ce3e0445))
* **discover:** treat yadm commands like git ([ffec420](https://github.com/HomeserveFR/rtk/commit/ffec42078994d668995a2ccca7ae905528b9e189)), closes [#567](https://github.com/HomeserveFR/rtk/issues/567)
* **go:** Support golangci-lint via go tool ([8ab0f3d](https://github.com/HomeserveFR/rtk/commit/8ab0f3da47578e80086aaa29f072aa703fec79a0))
* **go:** Support golangci-lint via go tool ([8f985a2](https://github.com/HomeserveFR/rtk/commit/8f985a22d19a335ffb173f206ea69d4cf2d896ae))
* **gt:** add Graphite CLI support ([#290](https://github.com/HomeserveFR/rtk/issues/290)) ([7fbc4ef](https://github.com/HomeserveFR/rtk/commit/7fbc4ef4b553d5e61feeb6e73d8f6a96b6df3dd9))
* **homeserve:** mirror upstream as macOS-only build from homeserve/main ([1216b15](https://github.com/HomeserveFR/rtk/commit/1216b15c89bf4415683b08235542a98f0de94c26))
* **homeserve:** mirror upstream as macOS-only build from homeserve/main ([b252a39](https://github.com/HomeserveFR/rtk/commit/b252a39429666e639a3f158617badd39d3ea4561))
* **hooks:** native hook handlers, remove bash scripts ([22892f0](https://github.com/HomeserveFR/rtk/commit/22892f02439fbd85593b0925e558852dafcb5da0))
* **init:** add --copilot flag for GitHub Copilot integration ([9e19aac](https://github.com/HomeserveFR/rtk/commit/9e19aac75e790ecbfd1dc5b2d01786f6b9edf506)), closes [#823](https://github.com/HomeserveFR/rtk/issues/823)
* **init:** add Codex CLI support via AGENTS.md + RTK.md workflow ([#377](https://github.com/HomeserveFR/rtk/issues/377)) ([7d04b48](https://github.com/HomeserveFR/rtk/commit/7d04b485a7a9e6ef77ff447ccf34340c359524e6))
* **init:** add native support for Kilo Code and Google Antigravity ([d0a3797](https://github.com/HomeserveFR/rtk/commit/d0a3797ec580f96948489d1e7c3329ac22a6c4eb))
* **init:** add support for kilocode and antigravity agents ([66b90f1](https://github.com/HomeserveFR/rtk/commit/66b90f1ed3de81acdce61164c068c24ed7ef29db))
* **js:** distinguish between `jest` and `vitest` and don't rewrite `npm test` commands as we don't know which test framework is used under the hood ([45938b2](https://github.com/HomeserveFR/rtk/commit/45938b2a4d3fe76685a6e008f210bb276df50319))
* OpenClaw plugin for transparent exec rewriting ([#358](https://github.com/HomeserveFR/rtk/issues/358)) ([56160d8](https://github.com/HomeserveFR/rtk/commit/56160d839998941dfc608b48652792f68d4fec11))
* **pnpm:** Add filter argument support ([2ba8d37](https://github.com/HomeserveFR/rtk/commit/2ba8d372df186b4056a3b8906fc25cde8586dd42))
* **pnpm:** Add filter argument support ([a39ac43](https://github.com/HomeserveFR/rtk/commit/a39ac4382a3d118b281ffd5e532cf93aeae2e3f0)), closes [#259](https://github.com/HomeserveFR/rtk/issues/259)
* **pnpm:** handle pnpm build rewrite ([f936138](https://github.com/HomeserveFR/rtk/commit/f93613881939bc278261e9143bd328c82c696a33))
* **refacto-codebase-onboarding:** partie 1 - folders and technical docs ([2efe860](https://github.com/HomeserveFR/rtk/commit/2efe860f45efa1be319949f0385655e21d9f4cbb))
* **refacto-core:** binary hook w/ native cmd exec + streaming ([e7b7f9a](https://github.com/HomeserveFR/rtk/commit/e7b7f9ab665a0f7303d41d23ad156d24e5e8964e))
* rewrite engine, OpenCode support, hook system improvements ([#539](https://github.com/HomeserveFR/rtk/issues/539)) ([c1de10d](https://github.com/HomeserveFR/rtk/commit/c1de10d94c0a35f825b71713e2db4624310c03d1))
* **ruby:** add Ruby on Rails support (rspec, rubocop, rake, bundle) ([#724](https://github.com/HomeserveFR/rtk/issues/724)) ([15bc0f8](https://github.com/HomeserveFR/rtk/commit/15bc0f8d6e135371688d5fd42decc6d8a99454f0))
* **skills:** add /pr-review skill for batch PR review ([21e67a1](https://github.com/HomeserveFR/rtk/commit/21e67a1113041b74542d0285e5f74587dfb30b65))
* **skills:** add /pr-review skill for systematic batch PR review ([fb33202](https://github.com/HomeserveFR/rtk/commit/fb332022925bbb69b4a40f0276589e0a9cdfef23))
* **stream:** P1 fixes from PR [#956](https://github.com/HomeserveFR/rtk/issues/956) review ([71eeeda](https://github.com/HomeserveFR/rtk/commit/71eeedab4d771986b3d3dc5c439f5646135ff96c))
* **stream:** standardize command execution with exec_capture() ([a2312df](https://github.com/HomeserveFR/rtk/commit/a2312df5f2533639afd937686d94e12eab7760bd))
* take review into account ([bad5fe9](https://github.com/HomeserveFR/rtk/commit/bad5fe90f42b939ccf832fbb94bbe068bbc3e89d))
* **telemetry:** add retention, ecosystem, economics, and config metrics ([450ed10](https://github.com/HomeserveFR/rtk/commit/450ed107abb1f27270f3c968f7cde0fe8d817c0d))
* **telemetry:** enrich daily ping with gap detection and quality metrics ([644c50f](https://github.com/HomeserveFR/rtk/commit/644c50f786e5c567617e7ea907c5f312797b1265))
* **telemetry:** enrich daily ping with gap detection and quality metrics ([d57de86](https://github.com/HomeserveFR/rtk/commit/d57de86d88533413fe2b8a560713fe981de481c6))
* TOML Part 1 — filter DSL engine + 14 built-in filters ([#349](https://github.com/HomeserveFR/rtk/issues/349)) ([adda253](https://github.com/HomeserveFR/rtk/commit/adda2537be1fe69625ac280f15e8c8067d08c711))
* TOML Part 2 — user-global config, shadow warning, rtk init templates, 4 new built-in filters ([#351](https://github.com/HomeserveFR/rtk/issues/351)) ([926e6a0](https://github.com/HomeserveFR/rtk/commit/926e6a0dd4512c4cbb0f5ac133e60cb6134a3174))
* TOML Part 3 — 15 additional built-in filters (ping, rsync, dotnet, swift, shellcheck, hadolint, poetry, composer, brew, df, ps, systemctl, yamllint, markdownlint, uv) ([#386](https://github.com/HomeserveFR/rtk/issues/386)) ([b71a8d2](https://github.com/HomeserveFR/rtk/commit/b71a8d24e2dbd3ff9bb423c849638bfa23830c0b))
* warn when installed hook is outdated ([#344](https://github.com/HomeserveFR/rtk/issues/344)) ([#350](https://github.com/HomeserveFR/rtk/issues/350)) ([3141fec](https://github.com/HomeserveFR/rtk/commit/3141fecf958af5ae98c232543b913f3ca388254f))


### Bug Fixes

* 4 critical bugs + telemetry enrichment ([#462](https://github.com/HomeserveFR/rtk/issues/462)) ([7d76af8](https://github.com/HomeserveFR/rtk/commit/7d76af84b95e0f040e8b91a154edb89f80e5c380))
* 6 critical bugs — exit codes, unwrap, lazy regex ([#626](https://github.com/HomeserveFR/rtk/issues/626)) ([3005ebd](https://github.com/HomeserveFR/rtk/commit/3005ebd0ad07912ae919687f6d3d49482aabaeac))
* add telemetry documentation and init notice ([#640](https://github.com/HomeserveFR/rtk/issues/640)) ([#788](https://github.com/HomeserveFR/rtk/issues/788)) ([0eecee5](https://github.com/HomeserveFR/rtk/commit/0eecee5bf35ffd8b13f36a59ec39bd52626948d3))
* add tokens_saved to telemetry payload ([#471](https://github.com/HomeserveFR/rtk/issues/471)) ([#472](https://github.com/HomeserveFR/rtk/issues/472)) ([f8b7d52](https://github.com/HomeserveFR/rtk/commit/f8b7d52d2d25d09a44f391576bad6a7b271f1f8c))
* address code review — hook_check edge cases ([ba50491](https://github.com/HomeserveFR/rtk/commit/ba50491cd615838c4f93455e94cdc32b7cb33d9b))
* align 7 TOML filter tests with on_empty behavior ([04ed6d8](https://github.com/HomeserveFR/rtk/commit/04ed6d8c314dcbf86b147903b5a7f1cd956dc980))
* align 7 TOML filter tests with on_empty behavior ([9a499b9](https://github.com/HomeserveFR/rtk/commit/9a499b9714e97a553d5603680ab1f843034acf28))
* apply clippy suggestions ([c6f35c9](https://github.com/HomeserveFR/rtk/commit/c6f35c9771e47e25f6284f292e9f9ddc27875de6))
* **automod:** add auto discovery for cmds ([234909d](https://github.com/HomeserveFR/rtk/commit/234909d2c754ade2fdc939b0a1435a8e34ffc305))
* **benchmark:** address PR review feedback ([87ee81f](https://github.com/HomeserveFR/rtk/commit/87ee81f08be5e7b1ca79513b1a91925d455f4f5c))
* **benchmark:** address review feedback from @FlorianBruniaux ([d13c185](https://github.com/HomeserveFR/rtk/commit/d13c185aac64d14288b574df44623723a69e7b95))
* bugs [#196](https://github.com/HomeserveFR/rtk/issues/196) [#344](https://github.com/HomeserveFR/rtk/issues/344) [#345](https://github.com/HomeserveFR/rtk/issues/345) [#346](https://github.com/HomeserveFR/rtk/issues/346) [#347](https://github.com/HomeserveFR/rtk/issues/347) — gh --json, hook check, RTK_DISABLED, 2&gt;&1, json TOML ([8953af0](https://github.com/HomeserveFR/rtk/commit/8953af0fc06759b37f16743ef383af0a52af2bed))
* **build:** increase Windows startup stack ([12276c1](https://github.com/HomeserveFR/rtk/commit/12276c174378d5fdbd7deb37f921bd8a46806cd4))
* **cargo:** preserve test compile diagnostics ([97b6878](https://github.com/HomeserveFR/rtk/commit/97b68783f50d209c2c599ae42cc638520749e668))
* **cargo:** show clippy error details in compact output ([def3424](https://github.com/HomeserveFR/rtk/commit/def3424eb470aeeac2570921b2d40a839690fe70))
* **ccusage:** add --yes flag and warn when falling back to npx ([f68fa00](https://github.com/HomeserveFR/rtk/commit/f68fa0087c03d6882993b7b3eaee98e1dbab41b4))
* **cicd-docs:** add agent reviewer + some contribute guidelines ([de710f4](https://github.com/HomeserveFR/rtk/commit/de710f4ea30c333130c46f8a2e2c5b6b9edd4889))
* **cicd-docs:** some logs to understand what is happening when check docs ([191ea9a](https://github.com/HomeserveFR/rtk/commit/191ea9af9f99ee78d74385fe1952ce83045e4afe))
* **cicd:** Clean cicd, rework depends and add pre-release ([d24a765](https://github.com/HomeserveFR/rtk/commit/d24a7650e26aca89224a3ec5d263f1ce7c7121d6))
* **cicd:** Clean cicd, rework depends and add pre-release ([6303e95](https://github.com/HomeserveFR/rtk/commit/6303e9530a379a8e3939e6c122ab4cf07cb16751))
* **cicd:** clippy - do not treat warn as error ([5da5db2](https://github.com/HomeserveFR/rtk/commit/5da5db222d9927394995ccaeb3afc103e80c22bd))
* **cicd:** dev- prefix for pre-release tags ([522bd64](https://github.com/HomeserveFR/rtk/commit/522bd648c8cae41f6cadedcd40a96d879c6ecf0a))
* **cicd:** explicit fetch tag ([3b94b60](https://github.com/HomeserveFR/rtk/commit/3b94b602ed24b9ecec597ce001e59f325caaadd4))
* **cicd:** gete release like tag for pre-release ([53bc81e](https://github.com/HomeserveFR/rtk/commit/53bc81e9e6d3d0876fb1a23dbf6f08bc074b68be))
* **cicd:** issue 668 - pre release tag ([200af43](https://github.com/HomeserveFR/rtk/commit/200af436d48dd2539cb00652b082f25c57873c9c))
* **cicd:** missing doc ([8657494](https://github.com/HomeserveFR/rtk/commit/865749438e67f6da7f719d054bf377d857925ad3))
* **cicd:** pre-release correct tag ([1536667](https://github.com/HomeserveFR/rtk/commit/15366678adeece701f38e91204128b070c0e3fc4))
* **cicd:** use dev- prefix for pre-release tags ([9c21275](https://github.com/HomeserveFR/rtk/commit/9c212752fc0401820f8665198f00882684496175))
* **cicd:** use dev- prefix for pre-release tags to avoid polluting release-please ([32c67e0](https://github.com/HomeserveFR/rtk/commit/32c67e01326374f0365602f61542a3639a8f121b))
* **ci:** fix validate-docs.sh broken module count check ([2b2163d](https://github.com/HomeserveFR/rtk/commit/2b2163d653de6d600318b40e2f8c8f72acd12b28))
* **ci:** fix validate-docs.sh broken module count check ([bbe3da6](https://github.com/HomeserveFR/rtk/commit/bbe3da642b5fc4b065b13a65647ea0ebf5264e65))
* **claude:** restore performance skill as directory ([b3cdde6](https://github.com/HomeserveFR/rtk/commit/b3cdde6a62c3cd2b2b8215e3e01099cc33589b95))
* **cleaning:** constant extract ([aabc016](https://github.com/HomeserveFR/rtk/commit/aabc0167bc013fd2d0c61a687580f6e69305500a))
* **clippy:** show full error blocks instead of truncated headline ([95d9d13](https://github.com/HomeserveFR/rtk/commit/95d9d134b0b76d83b6162614b0a79269b2135f40))
* **clippy:** show full error blocks instead of truncated headline ([f4074f8](https://github.com/HomeserveFR/rtk/commit/f4074f898a9b73b72bbcd8b18afab4831dcda406)), closes [#602](https://github.com/HomeserveFR/rtk/issues/602)
* **cloud:** reuse early exit for edge case ([23c0b7e](https://github.com/HomeserveFR/rtk/commit/23c0b7e433f3afad41eccf1d227c9f9bedf27325))
* **cmd:** read/cat multiple file and consistent behavior ([3f58018](https://github.com/HomeserveFR/rtk/commit/3f58018f4af1d7206457929cf80bb4534203c3ee))
* **cmds:** add run_filtered wrapper to remaining cmd ([078ad1d](https://github.com/HomeserveFR/rtk/commit/078ad1d5032ddb8acc89c8e6e9b967ccf252592d))
* **cmds:** exit code unified return code flow ([32ff466](https://github.com/HomeserveFR/rtk/commit/32ff4663cda97297bd6996fcab48c4e338bda66f))
* **cmds:** migrate remaining exit_code to exit_code_from_output ([ba9fa34](https://github.com/HomeserveFR/rtk/commit/ba9fa345f3d1d14bd0af236ec9aa8a9a0e5581d6))
* **cmds:** more covering for run_filtered ([e48485a](https://github.com/HomeserveFR/rtk/commit/e48485adc6a33d12b70664598020595cf7dfcd7e))
* **cmds:** shared cmd execution flow + clean & update docs ([77a0951](https://github.com/HomeserveFR/rtk/commit/77a09514337ca89afdc502c76d39e86e156d9fee))
* **core:** error handl, RAW_CAP, recursion guard, atomic writes ([0d07f04](https://github.com/HomeserveFR/rtk/commit/0d07f04d03dd5f09b10dd7aea5a5479f0612da71))
* **core:** review 956 various fix ([840571f](https://github.com/HomeserveFR/rtk/commit/840571fe90ed14fb7e96f9b9000a1bac6d196d23))
* curl JSON size guard ([#297](https://github.com/HomeserveFR/rtk/issues/297)) + exclude_commands config ([#243](https://github.com/HomeserveFR/rtk/issues/243)) ([#342](https://github.com/HomeserveFR/rtk/issues/342)) ([a8d6106](https://github.com/HomeserveFR/rtk/commit/a8d6106f736e049013ecb77f0f413167266dd40e))
* **curl:** skip JSON schema conversion for internal/localhost URLs ([577c311](https://github.com/HomeserveFR/rtk/commit/577c311ecaaa8ae94f22dbe252152424d4333d04))
* detect and warn RTK_DISABLED=1 overuse ([#508](https://github.com/HomeserveFR/rtk/issues/508)) ([ae96e74](https://github.com/HomeserveFR/rtk/commit/ae96e74580884137611b0ce155940484d27d07ad))
* **diff:** correct truncation overflow count in condense_unified_diff ([5399f83](https://github.com/HomeserveFR/rtk/commit/5399f836a5c642121f0f6e7812ff4131d84d0509))
* **diff:** never truncate diff content — show all changes in full ([80fc29a](https://github.com/HomeserveFR/rtk/commit/80fc29a839f51ef605474037e1a8fd86b4aac05a)), closes [#827](https://github.com/HomeserveFR/rtk/issues/827)
* disable help flag for psql command to allow -h host argument ([41e0897](https://github.com/HomeserveFR/rtk/commit/41e089759a13eae04535d1429ab7332d161a0e53))
* **discover:** exclude_commands bypass for env-prefix, sub cmd + regex ([ca4c59c](https://github.com/HomeserveFR/rtk/commit/ca4c59c230306d310069bed3c0ba930068dc4dc4))
* **discover:** exclude_commands bypass for env-prefix, sub cmd + regex ([42d3161](https://github.com/HomeserveFR/rtk/commit/42d3161872713bc0b20ef49b0714add40c40d5e3))
* **discover:** preserve golangci-lint flags in rewrite ([d85303e](https://github.com/HomeserveFR/rtk/commit/d85303ec4893deb904260f5dc11b7df906a50c07))
* **discover:** weighted savings rate per bucket, decimal already_rtk percent ([82c62eb](https://github.com/HomeserveFR/rtk/commit/82c62eb893966b8f170ea22ec72e79f14789e12e))
* **discover:** word boundary in exclude_commands ([0ea115b](https://github.com/HomeserveFR/rtk/commit/0ea115bca5fa66daa69fda2f0eeaaf103346b3a4))
* **docs:** add documentation ([2f7278a](https://github.com/HomeserveFR/rtk/commit/2f7278ac5992bf2e84b763fb05642d89900ba495))
* **docs:** add maintainers docs ([14265b4](https://github.com/HomeserveFR/rtk/commit/14265b48c3a15e459a31da11250a51ab5830a508))
* **docs:** add missing docs for exclude commands patterns ([2e401ac](https://github.com/HomeserveFR/rtk/commit/2e401ac38feec88de8d5e46f0301c8a532b95614))
* **docs:** clean some docs + disclaimer ([deda44f](https://github.com/HomeserveFR/rtk/commit/deda44f73607981f3d27ecc6341ce927aab34d37))
* **docs:** last review ([0925cf2](https://github.com/HomeserveFR/rtk/commit/0925cf21e0dd8cfac928ffb4220e8358b2474199))
* **docs:** update TELEMETRY.md to match code after review fixes ([be5c057](https://github.com/HomeserveFR/rtk/commit/be5c0576d95566f37f266fd9f92e2a1b263697bd))
* **docs:** use release please changelog no manual ([7591a14](https://github.com/HomeserveFR/rtk/commit/7591a14e4ceb732ab7ca160ac01a852926abe77a))
* **docs:** user facing docs ([c8d6878](https://github.com/HomeserveFR/rtk/commit/c8d68787fb8b31c52125e9fc7ea62e0aa590485f))
* **dotnet:** TRX injection for Microsoft.Testing.Platform projects ([8eefef1](https://github.com/HomeserveFR/rtk/commit/8eefef1b496035ce898effc5446e6851084d6fa4))
* **emots:** replace 📊 with "Summary:" ([495a152](https://github.com/HomeserveFR/rtk/commit/495a152059feabc7b516b96e804757608b87a10a))
* failing context for doc analyze -&gt; cat from files ([c6b7db2](https://github.com/HomeserveFR/rtk/commit/c6b7db2e5a6cd9a05262e934b4fc7a44c699c3b0))
* **find:** include hidden files when pattern targets dotfiles ([#1101](https://github.com/HomeserveFR/rtk/issues/1101)) ([dbeeaed](https://github.com/HomeserveFR/rtk/commit/dbeeaed16aee79674ec2fd3778b7b11b10b847c6))
* fix gh pr status invalid field and forward args correctly ([a5d6a72](https://github.com/HomeserveFR/rtk/commit/a5d6a72f48fb0468e83ccdb33a486a4cbc077243))
* fix ls -la output parsing ([e6b87d4](https://github.com/HomeserveFR/rtk/commit/e6b87d4eb28b9a6349ad7d805edbb5fd723cb89c))
* **formatter:** show full error message for test failures ([#690](https://github.com/HomeserveFR/rtk/issues/690)) ([dc6b026](https://github.com/HomeserveFR/rtk/commit/dc6b0260ab4c1bdbccb4b775d879eb473b212c21))
* **formatter:** show full error message for test failures ([#690](https://github.com/HomeserveFR/rtk/issues/690)) ([f7b09fc](https://github.com/HomeserveFR/rtk/commit/f7b09fc86a693acf2b52954215ff0c4e6c5d03f9))
* **gain:** convert history timestamps from UTC to local timezone ([140e1f5](https://github.com/HomeserveFR/rtk/commit/140e1f5958152ad170984bc4337a1206abeab15b))
* gh pr edit/comment pass correct subcommand to gh ([#332](https://github.com/HomeserveFR/rtk/issues/332)) ([799f085](https://github.com/HomeserveFR/rtk/commit/799f0856e4547318230fe150a43f50ab82e1cf03))
* gh run view --job flag loses its value ([#416](https://github.com/HomeserveFR/rtk/issues/416)) ([#477](https://github.com/HomeserveFR/rtk/issues/477)) ([3f37f5a](https://github.com/HomeserveFR/rtk/commit/3f37f5a78f7d4faa2900455a57fee645cf0d651f))
* **gh:** pass through gh pr merge instead of canned response ([#938](https://github.com/HomeserveFR/rtk/issues/938)) ([8465ca9](https://github.com/HomeserveFR/rtk/commit/8465ca953fa9d70dcc971a941c19465d456eb7d4))
* **gh:** pass through gh pr merge instead of canned response ([#938](https://github.com/HomeserveFR/rtk/issues/938)) ([e1f2845](https://github.com/HomeserveFR/rtk/commit/e1f2845df06a8d8b8325945dc4940ec5f530e4cc))
* **gh:** passthrough --comments flag in issue/pr view ([75cd223](https://github.com/HomeserveFR/rtk/commit/75cd2232e274f898d8a335ba866fc507ce64b949))
* **gh:** passthrough --comments flag in issue/pr view ([fdeb09f](https://github.com/HomeserveFR/rtk/commit/fdeb09fb93564e795711e9a531d2e2e20187c3a7)), closes [#720](https://github.com/HomeserveFR/rtk/issues/720)
* **gh:** show "No Pull Requests" / "No Issues" for empty lists ([ec4d243](https://github.com/HomeserveFR/rtk/commit/ec4d24380dae9b3e472e5abd0f435b0854c437de)), closes [#764](https://github.com/HomeserveFR/rtk/issues/764)
* **gh:** skip compact_diff for --name-only/--stat flags in pr diff ([2ef0690](https://github.com/HomeserveFR/rtk/commit/2ef0690767eb733c705e4de56d02c64696a4acc6)), closes [#730](https://github.com/HomeserveFR/rtk/issues/730)
* **gh:** skip compact_diff for --name-only/--stat in pr diff ([c576249](https://github.com/HomeserveFR/rtk/commit/c57624931a96181f869645817fdd96bc056da044))
* git log --oneline no longer silently truncated to 10 entries ([#461](https://github.com/HomeserveFR/rtk/issues/461)) ([#478](https://github.com/HomeserveFR/rtk/issues/478)) ([b2c2914](https://github.com/HomeserveFR/rtk/commit/b2c2914b90d87ffc05d0afe65fe3288ff5f05f4a))
* git log --oneline regression drops commits ([#619](https://github.com/HomeserveFR/rtk/issues/619)) ([8e85d67](https://github.com/HomeserveFR/rtk/commit/8e85d676d78b12d2c421bb892f93971fc222fb39))
* **git:** inherit stdin for commit and push to preserve SSH signing ([#733](https://github.com/HomeserveFR/rtk/issues/733)) ([eefeae4](https://github.com/HomeserveFR/rtk/commit/eefeae45656ff2607c3f519c8eae235e3f0fe411))
* **git:** inherit stdin for commit and push to preserve SSH signing ([#733](https://github.com/HomeserveFR/rtk/issues/733)) ([6cee6c6](https://github.com/HomeserveFR/rtk/commit/6cee6c60b80f914ed9505e3925d85cadec43ab97))
* **git:** preserve full diff hunk headers ([62f4452](https://github.com/HomeserveFR/rtk/commit/62f445227679f3df293fe35e9b18cc5ab39d7963))
* **git:** preserve full diff hunk headers ([09b3ff9](https://github.com/HomeserveFR/rtk/commit/09b3ff9424e055f5fe25e535e5b60e077f8344f9))
* **git:** re-insert -- separator when clap consumes it from git diff args ([#1215](https://github.com/HomeserveFR/rtk/issues/1215)) ([9979c69](https://github.com/HomeserveFR/rtk/commit/9979c699307a4adad2c2df0f2bc3b663df653311))
* **git:** remove -u short alias from --ultra-compact to fix git push -u ([6b76fdb](https://github.com/HomeserveFR/rtk/commit/6b76fdb87d7c54cfc2a1b0e6117dd78b8430910b))
* **git:** replace vague truncation markers with exact counts ([185fb97](https://github.com/HomeserveFR/rtk/commit/185fb97061517922ea5844d8c6008f2eb86fd55d))
* **go:** align go tool golangci-lint with Result&lt;i32&gt; ([48ec28d](https://github.com/HomeserveFR/rtk/commit/48ec28d53148a08ff9eba16c998e83991ebaf107))
* **go:** avoid false build errors from download logs ([9c1cf2f](https://github.com/HomeserveFR/rtk/commit/9c1cf2f403534fa7874638b1b983c2d7f918a185))
* **go:** avoid false build errors from download logs ([d44fd3e](https://github.com/HomeserveFR/rtk/commit/d44fd3e034208e3bcd59c2c46f7720eec4f10c98))
* **go:** cover more build failure shapes ([2425ad6](https://github.com/HomeserveFR/rtk/commit/2425ad68e5386d19e5ec9ff1ca151a6d2c9a56d3))
* **golangci-lint:** add v2 compatibility with runtime version detection ([95a4961](https://github.com/HomeserveFR/rtk/commit/95a4961e4aa3ba5307b3dfad246c6168c4caeab8))
* **golangci-lint:** add v2 compatibility with runtime version detection ([3480ce5](https://github.com/HomeserveFR/rtk/commit/3480ce5e4ee588033b295a8d136aee1bef153468))
* **golangci-lint:** restore run wrapper and align guidance ([4f4e4d2](https://github.com/HomeserveFR/rtk/commit/4f4e4d2b5a3529030fe4089f60d2f4b8740b5d53))
* **golangci-lint:** support inline global flags before run ([24f2ada](https://github.com/HomeserveFR/rtk/commit/24f2adaf8fb541c2564fa7dfb423947932e68fb4))
* **golangci:** use resolved_command for version detection, move test fixture to file ([6aa5e90](https://github.com/HomeserveFR/rtk/commit/6aa5e90dc466f87c88a2401b4eb2aa0f323379f4))
* **go:** preserve failing test location context ([1481bc5](https://github.com/HomeserveFR/rtk/commit/1481bc590924031456a6022510275c29c09e330e))
* **go:** preserve failing test location context ([374fe64](https://github.com/HomeserveFR/rtk/commit/374fe64cfbedcd676733973e81a63a6dfecbb1b7))
* **go:** prevent double-counted failures when test-level fail also triggers package-level fail ([#958](https://github.com/HomeserveFR/rtk/issues/958)) ([4fc15ef](https://github.com/HomeserveFR/rtk/commit/4fc15ef2c1c80336ffaafa4179db4cee6f39236a))
* **go:** prevent double-counting failures when package-level fail cascades from test failures ([#958](https://github.com/HomeserveFR/rtk/issues/958)) ([9722d5e](https://github.com/HomeserveFR/rtk/commit/9722d5ebd8916f9b398bdc01b1102d42ab2b8795))
* **go:** restore build error coverage ([1177c9c](https://github.com/HomeserveFR/rtk/commit/1177c9c873ac63b6c0bcc9e1b664a705baa0ad7a))
* **grep:** close subprocess stdin to prevent memory leak ([#897](https://github.com/HomeserveFR/rtk/issues/897)) ([7217562](https://github.com/HomeserveFR/rtk/commit/72175623551f40b581b4a7f6ed966c1e4a9c7358))
* **grep:** close subprocess stdin to prevent memory leak ([#897](https://github.com/HomeserveFR/rtk/issues/897)) ([09979cf](https://github.com/HomeserveFR/rtk/commit/09979cf29701a1b775bcac761d24ec0e055d1bec))
* handle -n N and --max-count=N forms in git log limit parsing ([e67f52c](https://github.com/HomeserveFR/rtk/commit/e67f52ce48be57ce38bbcfe0e232758fb201893a))
* handle tail rewrites with read tail-lines ([a314927](https://github.com/HomeserveFR/rtk/commit/a314927051e76b2334abbad0b834329faa2b45c5))
* handle tail rewrites with read tail-lines ([02502d1](https://github.com/HomeserveFR/rtk/commit/02502d1366b61438ffbdbe52b235cb81b25fe3f8))
* hook security + stderr redirects + version bump ([#807](https://github.com/HomeserveFR/rtk/issues/807)) ([0649e97](https://github.com/HomeserveFR/rtk/commit/0649e974fb8f27778ef0d22aa97905d9ebc8f03c))
* **hook_check:** detect missing integrations ([9cf9ccc](https://github.com/HomeserveFR/rtk/commit/9cf9ccc1ac39f8bba37e932c7d318a3aa7a34ae9))
* **hook:** reduce rewrite hook spawn overhead ([b3a7e75](https://github.com/HomeserveFR/rtk/commit/b3a7e753fe97f9265be94c8bfeffd62099abb83c)), closes [#968](https://github.com/HomeserveFR/rtk/issues/968)
* **hook:** respect Claude Code deny/ask permission rules on rewrite ([a051a6f](https://github.com/HomeserveFR/rtk/commit/a051a6f5e56c7ee59375a365580bced634e29c02))
* **hook:** respect Claude Code deny/ask permission rules on rewrite ([a9c610a](https://github.com/HomeserveFR/rtk/commit/a9c610a9afedd748c8184ecb18911598a943da0e)), closes [#260](https://github.com/HomeserveFR/rtk/issues/260)
* **hook:** rewrite wc commands to rtk wc ([099a8f3](https://github.com/HomeserveFR/rtk/commit/099a8f3e6da4a81f280d1aa0ebf15ce6153b5c9d))
* **hooks:** add regression test for windows native ([115e448](https://github.com/HomeserveFR/rtk/commit/115e44853b8cdd2d7af3af2b52c9c31e924a45d3))
* **hooks:** ensure default permission verdict prompts user for confirmation ([40462c0](https://github.com/HomeserveFR/rtk/commit/40462c05e66f116928de365a0d271bdfd61cec72))
* **hooks:** permission checks, audit log injection, stdin limits ([41ebf0b](https://github.com/HomeserveFR/rtk/commit/41ebf0babbf6aee21a267230e8c101cc67f6b6a2))
* **hooks:** reduce jq invocations in rtk-rewrite\n\nFixes [#968](https://github.com/HomeserveFR/rtk/issues/968) ([74a1fd2](https://github.com/HomeserveFR/rtk/commit/74a1fd2765b235267aacf9a55aa6024c0590f003))
* **hooks:** require all segments to match allow rules ([#1213](https://github.com/HomeserveFR/rtk/issues/1213)) ([40c9dbc](https://github.com/HomeserveFR/rtk/commit/40c9dbc7dbbf9332d6859060765c582a880f0fde))
* **hooks:** windows use 'rtk hook claude' no fallback ([da3c432](https://github.com/HomeserveFR/rtk/commit/da3c432201240f0da9627d8cc6bc70e5b7f8bdfe))
* **hooks:** windows use 'rtk hook claude' no fallback ([0e29650](https://github.com/HomeserveFR/rtk/commit/0e29650e11959730f4c4a2e6d6c0519e14dc8595))
* improve adoption metric by detecting hook-rewritten commands ([eb8a2c4](https://github.com/HomeserveFR/rtk/commit/eb8a2c4a71072870fca4b64e90189a4453acff84))
* include Finished line in cargo build success output ([72b1e59](https://github.com/HomeserveFR/rtk/commit/72b1e592d91355b061a6dc317f27f90b66a03f97))
* increase signal in git diff, git log, and json filters ([#621](https://github.com/HomeserveFR/rtk/issues/621)) ([#708](https://github.com/HomeserveFR/rtk/issues/708)) ([4edc3fc](https://github.com/HomeserveFR/rtk/commit/4edc3fc0838e25ee6d1754c7e987b5507742f600))
* **init:** honor CODEX_HOME for Codex global paths ([d442799](https://github.com/HomeserveFR/rtk/commit/d442799e34d522c87a6eb60c2ff373385d201315))
* **init:** install Codex global instructions in CODEX_HOME ([a257688](https://github.com/HomeserveFR/rtk/commit/a2576883a27c5f915ba0ae7883a51006411b3ae5))
* **init:** remove opt-out instruction from telemetry message ([7571c8e](https://github.com/HomeserveFR/rtk/commit/7571c8e101c41ee64c51e2bd64697f85f9142423))
* **init:** remove telemetry info lines from init output ([7dbef2c](https://github.com/HomeserveFR/rtk/commit/7dbef2ce00824d26f2057e4c3c76e429e2e23088))
* isolate cursor hook tests from local settings (determinist) ([d8ddefe](https://github.com/HomeserveFR/rtk/commit/d8ddefe78efe25c35bb2a2f9083f2eacb9dd7274))
* **json:** rename --schema to --keys-only for clearer opt-in semantics ([097456e](https://github.com/HomeserveFR/rtk/commit/097456e525bc8b635faca8fd505957e1df0ba8f0))
* **json:** rename --schema to --keys-only, closes [#621](https://github.com/HomeserveFR/rtk/issues/621) ([c16713a](https://github.com/HomeserveFR/rtk/commit/c16713a973b563a6cba283c830b67c8c470e419f))
* **lexer:** re-add strip_quotes ([54861ab](https://github.com/HomeserveFR/rtk/commit/54861ab5b1de2bc0dc047d7ab6ea066bd8afb0eb))
* **ls:** filter quality wrong truncation ([aa6317f](https://github.com/HomeserveFR/rtk/commit/aa6317fb83a5d9883623a4d3bee7a25bc99dcb4c))
* **ls:** suppress summary line when stdout is piped ([b79623c](https://github.com/HomeserveFR/rtk/commit/b79623c3a66d6ab606e400711ee6c0fd2f80527c))
* **ls:** suppress summary line when stdout is piped ([b79623c](https://github.com/HomeserveFR/rtk/commit/b79623c3a66d6ab606e400711ee6c0fd2f80527c))
* **ls:** suppress summary line when stdout is piped ([3e1f75a](https://github.com/HomeserveFR/rtk/commit/3e1f75a8d5e1d89610319d469d51e377c4cb3cbe)), closes [#482](https://github.com/HomeserveFR/rtk/issues/482)
* **main:** kill zombie processes + path for rtk md ([d16fc6d](https://github.com/HomeserveFR/rtk/commit/d16fc6dacbfec912c21522939b15b7bbd9719487))
* **main:** kill zombie processes + path for rtk md + missing intergrations ([a919335](https://github.com/HomeserveFR/rtk/commit/a919335519ed4a5259a212e56407cb312aa99bac))
* **merge:** changelog conflicts ([d92c5d2](https://github.com/HomeserveFR/rtk/commit/d92c5d264a49483c8d6079e04d946a79bc990a74))
* **merge:** resolve conflict with develop in diff_cmd.rs ([6a5ae14](https://github.com/HomeserveFR/rtk/commit/6a5ae1484b32c38bd99baca925175ae610e3d1e3))
* normalize binlogs CRLF ([5344af9](https://github.com/HomeserveFR/rtk/commit/5344af9a51f06b5dc42692e42c948ff11a3173c6))
* npm routing, discover cat redirect, proxy quoted args ([#480](https://github.com/HomeserveFR/rtk/issues/480)) ([a2e07a5](https://github.com/HomeserveFR/rtk/commit/a2e07a5c8bc6dddd3429b28ab885bd1a39b93d61))
* only rewrite docker compose ps/logs/build, skip unsupported subcommands ([#336](https://github.com/HomeserveFR/rtk/issues/336)) ([#363](https://github.com/HomeserveFR/rtk/issues/363)) ([dbc9503](https://github.com/HomeserveFR/rtk/commit/dbc950395e31b4b0bc48710dc52ad01d4d73f9ba))
* P0+P1 fixes from pre-merge review of hook engine ([df8e035](https://github.com/HomeserveFR/rtk/commit/df8e03558d4d6cc2f5cbac91c63ab1b3b51d3bcd))
* P0+P1 fixes from pre-merge review of hook engine ([d34389c](https://github.com/HomeserveFR/rtk/commit/d34389c3d0936c2b0790e14f450bb50a28a7edf7))
* pass through -R/--repo flag in gh view commands ([#328](https://github.com/HomeserveFR/rtk/issues/328)) ([0a1bcb0](https://github.com/HomeserveFR/rtk/commit/0a1bcb05e5737311211369dcb92b3f756a6230c6)), closes [#223](https://github.com/HomeserveFR/rtk/issues/223)
* **permissions:** check deny rules before rewrite + flush stdout ([e303fe1](https://github.com/HomeserveFR/rtk/commit/e303fe1b6372bf1896527eb55a12c327f5d3c11d))
* **permissions:** glob_matches middle-wildcard matches commands without trailing args ([#1105](https://github.com/HomeserveFR/rtk/issues/1105)) ([3db8070](https://github.com/HomeserveFR/rtk/commit/3db8070b51b9a312fcca20a8460d3d6259cc38b7))
* **permissions:** support *:* and leading/middle wildcards ([49fac62](https://github.com/HomeserveFR/rtk/commit/49fac625f4f147c4f9c713882dade1d304da2b0c))
* **playwright:** add tee_and_hint pass-through on failure ([#690](https://github.com/HomeserveFR/rtk/issues/690)) ([b4ccf04](https://github.com/HomeserveFR/rtk/commit/b4ccf046f59ce6ed1396e4d8c46f8a35152d6d09))
* **pnpm:** list command not working ([ba235d8](https://github.com/HomeserveFR/rtk/commit/ba235d85974c0a85b25e290a8bb83648800438a6))
* preserve -- separator for cargo commands and silence fallback ([#326](https://github.com/HomeserveFR/rtk/issues/326)) ([45f9344](https://github.com/HomeserveFR/rtk/commit/45f9344f033d27bc370ff54c4fc0c61e52446076)), closes [#286](https://github.com/HomeserveFR/rtk/issues/286) [#287](https://github.com/HomeserveFR/rtk/issues/287)
* preserve cargo test compile diagnostics ([15d5beb](https://github.com/HomeserveFR/rtk/commit/15d5beb9f70caf1f84e9b506faaf840c70c1cf4e))
* preserve commit body in git log output ([e189bbb](https://github.com/HomeserveFR/rtk/commit/e189bbbe749120eda4d98a2130937269d8c0e92a))
* preserve first line of commit body in git log output ([c3416eb](https://github.com/HomeserveFR/rtk/commit/c3416eb45f2f97297ec149d296a6a500697d302b))
* preserve trailing newline in tail_lines + add missing test ([1448914](https://github.com/HomeserveFR/rtk/commit/144891472a186df79585924ab599744cc3ad87f8))
* prettier false positive when not installed ([#221](https://github.com/HomeserveFR/rtk/issues/221)) ([#359](https://github.com/HomeserveFR/rtk/issues/359)) ([85b0b3e](https://github.com/HomeserveFR/rtk/commit/85b0b3eb0bad9cbacdc32d2e9ba525728acd7cbe))
* **proxy:** kill child process on SIGINT/SIGTERM to prevent orphans ([d813919](https://github.com/HomeserveFR/rtk/commit/d813919a24546e044e7844fc7ed05fef4ec24033))
* **proxy:** kill child process on SIGINT/SIGTERM to prevent orphans ([3318510](https://github.com/HomeserveFR/rtk/commit/33185101fc122d0c11a25a4e02ac9f3a7dc7e3bb))
* **pytest:** -q mode summary line not detected ([57502a5](https://github.com/HomeserveFR/rtk/commit/57502a5bef1fb56109a57cf2ea7377fd271253a7))
* **pytest:** -q mode summary line not detected, reports "No tests collected" ([ecc34d7](https://github.com/HomeserveFR/rtk/commit/ecc34d7c89fe818d7446592d6695edd48890150a)), closes [#565](https://github.com/HomeserveFR/rtk/issues/565)
* **read:** default to no filtering — show full file content ([5e0f3ba](https://github.com/HomeserveFR/rtk/commit/5e0f3ba774eab52f8ca2ac603e2ae4eae79b2edc)), closes [#822](https://github.com/HomeserveFR/rtk/issues/822)
* **read:** detect binary files and prevent empty output on filter failure ([8886c14](https://github.com/HomeserveFR/rtk/commit/8886c14c9cf97fb4413efec3be8e50fdb84824e9)), closes [#822](https://github.com/HomeserveFR/rtk/issues/822)
* reduce gh diff / git diff / gh api truncation ([#354](https://github.com/HomeserveFR/rtk/issues/354)) ([#370](https://github.com/HomeserveFR/rtk/issues/370)) ([e356c12](https://github.com/HomeserveFR/rtk/commit/e356c1280da9896195d0dff91e152c5f20347a65))
* **refacto-codebase:** technical docs & sub folders ([927daef](https://github.com/HomeserveFR/rtk/commit/927daef49b8f771d195201d196378e27e0ee8a2b))
* **refacto-p1:** unified cmds execution flow  (+ rm dead code) ([75bd607](https://github.com/HomeserveFR/rtk/commit/75bd607d55235f313855f5fe8c9eceafd73700a7))
* **refacto-p2:** more standardize ([47a76ea](https://github.com/HomeserveFR/rtk/commit/47a76ea35ed2fe02a3600792163f727fa3a94ff2))
* **refacto-p2:** more standardize ([92c671a](https://github.com/HomeserveFR/rtk/commit/92c671a175a5e2bf09720fd1a8591140bcb473a0))
* **refacto:** conflict w/ dev ([135fea6](https://github.com/HomeserveFR/rtk/commit/135fea693e9cd0949226178e3e5823e7a71ad82a))
* **refacto:** rm old tmp file ([91992fd](https://github.com/HomeserveFR/rtk/commit/91992fd8dc4c7c87f4fd744672f9bf0909c67ba9))
* **refacto:** wrappers for standardization, exit codes lexer tokenizer, constants, code clean ([bff0258](https://github.com/HomeserveFR/rtk/commit/bff02584243f1b73418418b0c05365acf56fbb36))
* **registry:** quoted env prefix + inline regex cleanup + routing docs ([f3217a4](https://github.com/HomeserveFR/rtk/commit/f3217a467b543a3181605b257162f2b3ab5d5df0))
* remove all decorative emojis from CLI output ([#687](https://github.com/HomeserveFR/rtk/issues/687)) ([4d799b0](https://github.com/HomeserveFR/rtk/commit/4d799b0e0af5aaf654a8b89edf26c25bcdeac6b3))
* remove all decorative emojis from CLI output ([#687](https://github.com/HomeserveFR/rtk/issues/687)) ([#686](https://github.com/HomeserveFR/rtk/issues/686)) ([4792008](https://github.com/HomeserveFR/rtk/commit/4792008fc15553cbb9aeaa602f773a5f8f7f7afe))
* remove dead code ([6878819](https://github.com/HomeserveFR/rtk/commit/6878819798b3cb4b8ff53ce501464525d1922347))
* remove pnpx -&gt; rtk pnpx rule as rtk pnpx command doesn't exist ([325a42e](https://github.com/HomeserveFR/rtk/commit/325a42e09fd8de6d0c26914ff29ab11d8680f354))
* remove version check from validate-docs CI ([#476](https://github.com/HomeserveFR/rtk/issues/476)) ([#543](https://github.com/HomeserveFR/rtk/issues/543)) ([6e61c24](https://github.com/HomeserveFR/rtk/commit/6e61c2447cc03af94220ce6ce83686f155e18086))
* rename ship.md to ship/SKILL.md to match develop ([5916ecd](https://github.com/HomeserveFR/rtk/commit/5916ecd86fb319c2519a0b4fb2891309833a3bb4))
* report package-level failures (timeouts, signals) in go test summary ([0b1c32b](https://github.com/HomeserveFR/rtk/commit/0b1c32b3cc9a3e73418d401d1d481c1611c7ec0b))
* report package-level failures (timeouts, signals) in go test summary ([c85a387](https://github.com/HomeserveFR/rtk/commit/c85a387363e2079234b6141aad26418172c0e61a)), closes [#958](https://github.com/HomeserveFR/rtk/issues/958)
* resolve Windows command wrapper execution ([#269](https://github.com/HomeserveFR/rtk/issues/269)) ([2e194ef](https://github.com/HomeserveFR/rtk/commit/2e194efb3ac5e4cba51e13ec64d3f09196f772cf))
* respect user-specified git log limits ([#461](https://github.com/HomeserveFR/rtk/issues/461)) ([e06d77e](https://github.com/HomeserveFR/rtk/commit/e06d77ec92eba19074ff7b3a512067924ca763f2))
* respect user-specified git log limits instead of silently truncating ([07901c8](https://github.com/HomeserveFR/rtk/commit/07901c8249be03145c3495c4cb9969be80f8aad5)), closes [#461](https://github.com/HomeserveFR/rtk/issues/461)
* restore lost telemetry install_method enrichment ([#469](https://github.com/HomeserveFR/rtk/issues/469)) ([0c5cde9](https://github.com/HomeserveFR/rtk/commit/0c5cde9ec234a2b7b0376adbcb78f2be48a98e86))
* review iteration 2 — double-warning, case-sensitive test, ssh truncate ([7921e96](https://github.com/HomeserveFR/rtk/commit/7921e96dae7147c18f8e25437d61111700bc0224))
* **review:** address ChildGuard disarm, stdin dedup, hook masking ([d85fe33](https://github.com/HomeserveFR/rtk/commit/d85fe3384b87c16fafd25ec7bcadbff6e69f3f1f))
* **review:** address PR [#910](https://github.com/HomeserveFR/rtk/issues/910) review feedback ([0a8b8fd](https://github.com/HomeserveFR/rtk/commit/0a8b8fd0693fa504f376146cbbcafe9ddf4632c8))
* **review:** PR [#934](https://github.com/HomeserveFR/rtk/issues/934) ([5bd35a3](https://github.com/HomeserveFR/rtk/commit/5bd35a33ad6abe5278749726bed19912664531c2))
* **review:** PR [#934](https://github.com/HomeserveFR/rtk/issues/934) ([bae7930](https://github.com/HomeserveFR/rtk/commit/bae79301194bbb48d1cbb39554096c3225f7cb73))
* rewrite swift test commands ([599ad25](https://github.com/HomeserveFR/rtk/commit/599ad25deb0f8dc9ecab37f4bbe26324dac07b2e))
* rewrite swift test commands ([941a057](https://github.com/HomeserveFR/rtk/commit/941a057016c1d9b1c6ca9b887cf8c93e9c6e5be1)), closes [#765](https://github.com/HomeserveFR/rtk/issues/765)
* **rewrite:** skip cat rewrite when incompatible flags are present ([2fce6bf](https://github.com/HomeserveFR/rtk/commit/2fce6bfee7cd31fcd78282e696f586a3eeb1f810))
* rtk read no longer corrupts JSON files with glob patterns ([#464](https://github.com/HomeserveFR/rtk/issues/464)) ([#479](https://github.com/HomeserveFR/rtk/issues/479)) ([18f4401](https://github.com/HomeserveFR/rtk/commit/18f4401a939e5d64e3a658c9f9ee27b25e2de45c))
* rtk rewrite accepts multiple args without quotes ([#504](https://github.com/HomeserveFR/rtk/issues/504)) ([cb79b4c](https://github.com/HomeserveFR/rtk/commit/cb79b4c701cd29a3b84e21827250c9220b726e88))
* RTK_DISABLED ignored, 2&gt;&1 broken, json TOML error ([#345](https://github.com/HomeserveFR/rtk/issues/345), [#346](https://github.com/HomeserveFR/rtk/issues/346), [#347](https://github.com/HomeserveFR/rtk/issues/347)) ([6c13d23](https://github.com/HomeserveFR/rtk/commit/6c13d234364d314f53b6698c282a621019635fd6))
* **ruby:** use rails test for positional file args in rtk rake ([ec92c43](https://github.com/HomeserveFR/rtk/commit/ec92c43f231eb2321a4b423b0eb8487f98161aac))
* **ruby:** use rails test for positional file args in rtk rake ([138e914](https://github.com/HomeserveFR/rtk/commit/138e91411b4802e445a97429056cca73282d09e1))
* **rules:** add wc RtkRule with pattern field for develop compat ([d75e864](https://github.com/HomeserveFR/rtk/commit/d75e864f20451a5e17918c75f2ea32672f65e1f4))
* **runner:** preserve fd separation on command failure ([e92d099](https://github.com/HomeserveFR/rtk/commit/e92d0993c93f0b732316dfa932d265aeca7488d6))
* **scripts:** remove broken module count check from validate-docs.sh ([61e1d7b](https://github.com/HomeserveFR/rtk/commit/61e1d7b03a6446a7c178bb47ce0171295f4b1153))
* **security:** correct email domain from .dev to .app ([47383e8](https://github.com/HomeserveFR/rtk/commit/47383e80197fc56e38f880f33a6b54261b82523c))
* **security:** default to ask when no permission rule matches ([#886](https://github.com/HomeserveFR/rtk/issues/886)) ([158c745](https://github.com/HomeserveFR/rtk/commit/158c74527f6591d372e40a78cd604d73a20649a9))
* **security:** default to ask when no permission rule matches ([#886](https://github.com/HomeserveFR/rtk/issues/886)) ([41a6c6b](https://github.com/HomeserveFR/rtk/commit/41a6c6bf6da78a4754794fdc6a1469df2e327920))
* **security:** missing toml pkg ([51f9c88](https://github.com/HomeserveFR/rtk/commit/51f9c888b81169309df92f7fa3a6f705d44adcab))
* **security:** missing toml pkg ([eae2fee](https://github.com/HomeserveFR/rtk/commit/eae2fee0c251aab25315a9db8464f8ae1035c356))
* **security:** salt device hash for telemetry ([32fdbbb](https://github.com/HomeserveFR/rtk/commit/32fdbbbb6923c70d343fab14b4b0ce70424e610f))
* **security:** salt device hash for telemetry ([2d2f199](https://github.com/HomeserveFR/rtk/commit/2d2f1999830ab0925931de6b486bbf48da37d14e))
* **security:** salt device hash for telemetry ([60cba0f](https://github.com/HomeserveFR/rtk/commit/60cba0f5d840010d44cc899f443b65bb1ff608be))
* **security:** set 0600 permissions on salt file ([5eae11d](https://github.com/HomeserveFR/rtk/commit/5eae11d16410dc4ff26e97672e5367b14efaab76))
* **security:** set 0600 permissions on salt file ([8e42120](https://github.com/HomeserveFR/rtk/commit/8e42120ea397213682e031584fa352c713a713d5))
* **skill/rtk-triage:** increase PR/issue limit to 200 with pagination hint ([#717](https://github.com/HomeserveFR/rtk/issues/717)) ([5e1fc20](https://github.com/HomeserveFR/rtk/commit/5e1fc20cb0da68b73bf87c92ac74248a0df0ce30))
* skip rewrite for gh --json/--jq/--template ([#196](https://github.com/HomeserveFR/rtk/issues/196)) ([079ee9a](https://github.com/HomeserveFR/rtk/commit/079ee9a4ea868ecf4e7beffcbc681ca1ba8b165c))
* split chained commands in adoption metric ([127f85c](https://github.com/HomeserveFR/rtk/commit/127f85c02efd52a64e461005fa142d05f81615f8))
* **standardize:** git+kube sub wrappers run_filtered ([7fd221f](https://github.com/HomeserveFR/rtk/commit/7fd221f44660bcf411aa333d2c35a49ff89e7961))
* **standardize:** merge pattern into rues ([08aabb9](https://github.com/HomeserveFR/rtk/commit/08aabb95c3ae6e0b734f696264e1e1a8c0f0b22e))
* start folder & docs refacto ([f1ac236](https://github.com/HomeserveFR/rtk/commit/f1ac236e46204140845e5882ee58e907bcfad0f4))
* **stream:** missing stderr fields ([a1d46f3](https://github.com/HomeserveFR/rtk/commit/a1d46f39c291e3356b9c26a062bde05ba1de591a))
* **stream:** P0 fixes from PR [#956](https://github.com/HomeserveFR/rtk/issues/956) review ([2bb5265](https://github.com/HomeserveFR/rtk/commit/2bb5265595c4a80fe1ad7e9ab3ffc8dd013b019c))
* **stream:** skip printf-based tests on Win ([63313a2](https://github.com/HomeserveFR/rtk/commit/63313a25b6e15749fe047376414a9bd6bdf811a7))
* **stream:** stream engine & template + BlockHandler, RegexBlockFilter, signal guard, pipe rewrite ([b3936b8](https://github.com/HomeserveFR/rtk/commit/b3936b8e5d5fc2b5036b90aada61917fa3f3f7de))
* **stream:** wire run_streaming as standard exec for filter commands ([02e3a6f](https://github.com/HomeserveFR/rtk/commit/02e3a6f8f4639c86a585701cf5ed03c0f853e752))
* strip npx/bunx/pnpm prefixes in lint linter detection ([#186](https://github.com/HomeserveFR/rtk/issues/186)) ([#366](https://github.com/HomeserveFR/rtk/issues/366)) ([27b35d8](https://github.com/HomeserveFR/rtk/commit/27b35d84a341622aa4bf686c2ce8867f8feeb742))
* strip trailing stderr redirects before rewrite matching ([#530](https://github.com/HomeserveFR/rtk/issues/530)) ([edd9c02](https://github.com/HomeserveFR/rtk/commit/edd9c02e892b297a7e349031b61ef971c982b53d))
* strip trailing stderr redirects before rewrite matching ([#530](https://github.com/HomeserveFR/rtk/issues/530)) ([36a6f48](https://github.com/HomeserveFR/rtk/commit/36a6f482296d6fc85f8116040a16de2e128733f8))
* support git -C &lt;path&gt; in rewrite registry ([c916bab](https://github.com/HomeserveFR/rtk/commit/c916bab33ae9760b234fd720c944a849141f0d2e)), closes [#555](https://github.com/HomeserveFR/rtk/issues/555)
* support git commit -am, --amend and other flags ([#327](https://github.com/HomeserveFR/rtk/issues/327)) ([#360](https://github.com/HomeserveFR/rtk/issues/360)) ([409aed6](https://github.com/HomeserveFR/rtk/commit/409aed6dbcdd7cac2a48ec5655e6f1fd8d5248e3))
* **tee:** prevent panic on UTF-8 multi-byte truncation boundary ([da486bf](https://github.com/HomeserveFR/rtk/commit/da486bf394330c804cd1cd12e4b6835f18de5205))
* **telemetry:** 7 bugs in enrichment — privacy leak, broken meta_usage, pricing ([15f666d](https://github.com/HomeserveFR/rtk/commit/15f666dd8dbd18648cb7bd14a6f9f3cac2f7d10b))
* **telemetry:** cache salt in-process ([22dc059](https://github.com/HomeserveFR/rtk/commit/22dc059310b0408adedc2d1228de339e16ea6c0a))
* **telemetry:** cache salt in-process ([699f682](https://github.com/HomeserveFR/rtk/commit/699f68236ba3c13f8effdea39022dae1497ed9df))
* **telemetry:** clean code ([8156081](https://github.com/HomeserveFR/rtk/commit/81560812610686fa5ca3633c2bf0b79c05eaa7d9))
* **telemetry:** consent, erasure, auth, docs ([2e4cc4b](https://github.com/HomeserveFR/rtk/commit/2e4cc4bb5226444c8c0bfc827baf0c101c3759e8))
* **telemetry:** docs + real info from "rtk init -g" ([33195cc](https://github.com/HomeserveFR/rtk/commit/33195cc686318ddcca54edfdd1215bd9fd28f891))
* **telemetry:** docs + real info from "rtk init -g" ([f7ec883](https://github.com/HomeserveFR/rtk/commit/f7ec883a7816d645f6bfebb795c25638bc91586c))
* **telemetry:** hash + salt ([92996b1](https://github.com/HomeserveFR/rtk/commit/92996b127257eae16d3e17179592b2899f19254f))
* **telemetry:** non-terminal consent, single config load ([7821e98](https://github.com/HomeserveFR/rtk/commit/7821e9872fd1f1ae9b40eb8a4458049869acc36b))
* **telemetry:** RGPD-compliant, consent gate, erasure, privacy controls ([6a5bc84](https://github.com/HomeserveFR/rtk/commit/6a5bc847e06cf6066e6f4aeed5a3ad0803a3649b))
* test-all.sh aborts when gt not installed ([#500](https://github.com/HomeserveFR/rtk/issues/500)) ([#544](https://github.com/HomeserveFR/rtk/issues/544)) ([26f5473](https://github.com/HomeserveFR/rtk/commit/26f547371798ad32aed3569965303bc4857789ed))
* **tests:** windows regression test fix path ([13a73dd](https://github.com/HomeserveFR/rtk/commit/13a73ddfd78460560a1f5fde94b54b1f848b41b5))
* **tracking:** use std::env::temp_dir() for compatibility (instead of unix tmp) ([e918661](https://github.com/HomeserveFR/rtk/commit/e918661440d7b50321f0535032f52c5e87aaf3cb))
* truncation accuracy + Copilot init + binary file detection ([966bcbe](https://github.com/HomeserveFR/rtk/commit/966bcbe638be18bbaba4298df985804643f82c85))
* **truncation:** accurate overflow counts and omission indicators ([58a9633](https://github.com/HomeserveFR/rtk/commit/58a963347467613d48db05ad56bc8f1f3a06b65d))
* trust boundary followup — TOML key typo + missing meta commands ([#625](https://github.com/HomeserveFR/rtk/issues/625)) ([8d8e188](https://github.com/HomeserveFR/rtk/commit/8d8e188705e5784829693a83b2076d6118154764))
* update Discord invite link ([#711](https://github.com/HomeserveFR/rtk/issues/711)) ([#786](https://github.com/HomeserveFR/rtk/issues/786)) ([af56573](https://github.com/HomeserveFR/rtk/commit/af56573ae2b234123e4685fd945980e644f40fa3))
* use /usr/bin/env shebangs for portability across systems ([bec18c4](https://github.com/HomeserveFR/rtk/commit/bec18c40a2b6a730d380b5919590eacb7c734750))
* use rtk &lt;cmd&gt; instead of rtk proxy for TOML-filtered commands ([#507](https://github.com/HomeserveFR/rtk/issues/507)) ([e9eb152](https://github.com/HomeserveFR/rtk/commit/e9eb152c21e25762cecfbda6be2317d3e3e1def8))
* **vitest:** rework command to handle differences between vitest and jest ([70610da](https://github.com/HomeserveFR/rtk/commit/70610da4bbf0fd8f4226fc61895af61377eafcc8))
* warn when no hook installed + rtk gain hook status + PR [#499](https://github.com/HomeserveFR/rtk/issues/499) fixes ([22deca1](https://github.com/HomeserveFR/rtk/commit/22deca14ad393acbe6a0ec45f47d853c1339b87e))
* windows path fix for git tests ([0a904e2](https://github.com/HomeserveFR/rtk/commit/0a904e264d58f8f4b5f10e37ec3b11f717458fe0))

## [0.37.2](https://github.com/rtk-ai/rtk/compare/v0.37.1...v0.37.2) (2026-04-20)


### Bug Fixes

* **discover:** exclude_commands bypass for env-prefix, sub cmd + regex ([ca4c59c](https://github.com/rtk-ai/rtk/commit/ca4c59c230306d310069bed3c0ba930068dc4dc4))
* **discover:** exclude_commands bypass for env-prefix, sub cmd + regex ([42d3161](https://github.com/rtk-ai/rtk/commit/42d3161872713bc0b20ef49b0714add40c40d5e3))
* **discover:** word boundary in exclude_commands ([0ea115b](https://github.com/rtk-ai/rtk/commit/0ea115bca5fa66daa69fda2f0eeaaf103346b3a4))
* **docs:** add missing docs for exclude commands patterns ([2e401ac](https://github.com/rtk-ai/rtk/commit/2e401ac38feec88de8d5e46f0301c8a532b95614))
* **hooks:** add regression test for windows native ([115e448](https://github.com/rtk-ai/rtk/commit/115e44853b8cdd2d7af3af2b52c9c31e924a45d3))
* **hooks:** windows use 'rtk hook claude' no fallback ([da3c432](https://github.com/rtk-ai/rtk/commit/da3c432201240f0da9627d8cc6bc70e5b7f8bdfe))
* **hooks:** windows use 'rtk hook claude' no fallback ([0e29650](https://github.com/rtk-ai/rtk/commit/0e29650e11959730f4c4a2e6d6c0519e14dc8595))
* **tests:** windows regression test fix path ([13a73dd](https://github.com/rtk-ai/rtk/commit/13a73ddfd78460560a1f5fde94b54b1f848b41b5))

## [0.37.1](https://github.com/rtk-ai/rtk/compare/v0.37.0...v0.37.1) (2026-04-18)


### Bug Fixes

* **docs:** user facing docs ([c8d6878](https://github.com/rtk-ai/rtk/commit/c8d68787fb8b31c52125e9fc7ea62e0aa590485f))

## [0.37.0](https://github.com/rtk-ai/rtk/compare/v0.36.0...v0.37.0) (2026-04-17)


### Features

* **discover:** handle more npm/npx/pnpm/pnpx patterns ([9e96caa](https://github.com/rtk-ai/rtk/commit/9e96caa0a18a95c84da82ba57716a9d3ef86d0c8))
* **refacto-core:** binary hook w/ native cmd exec + streaming ([e7b7f9a](https://github.com/rtk-ai/rtk/commit/e7b7f9ab665a0f7303d41d23ad156d24e5e8964e))


### Bug Fixes

* **docs:** use release please changelog no manual ([7591a14](https://github.com/rtk-ai/rtk/commit/7591a14e4ceb732ab7ca160ac01a852926abe77a))
* isolate cursor hook tests from local settings (determinist) ([d8ddefe](https://github.com/rtk-ai/rtk/commit/d8ddefe78efe25c35bb2a2f9083f2eacb9dd7274))
* P0+P1 fixes from pre-merge review of hook engine ([df8e035](https://github.com/rtk-ai/rtk/commit/df8e03558d4d6cc2f5cbac91c63ab1b3b51d3bcd))
* P0+P1 fixes from pre-merge review of hook engine ([d34389c](https://github.com/rtk-ai/rtk/commit/d34389c3d0936c2b0790e14f450bb50a28a7edf7))
* rename ship.md to ship/SKILL.md to match develop ([5916ecd](https://github.com/rtk-ai/rtk/commit/5916ecd86fb319c2519a0b4fb2891309833a3bb4))
* **runner:** preserve fd separation on command failure ([e92d099](https://github.com/rtk-ai/rtk/commit/e92d0993c93f0b732316dfa932d265aeca7488d6))
* **stream:** missing stderr fields ([a1d46f3](https://github.com/rtk-ai/rtk/commit/a1d46f39c291e3356b9c26a062bde05ba1de591a))

## [0.36.0](https://github.com/rtk-ai/rtk/compare/v0.35.0...v0.36.0) (2026-04-13)


### Features

* **benchmark:** add multipass VM integration test suite ([6e7863b](https://github.com/rtk-ai/rtk/commit/6e7863bf313b0d18a47cf0ca2cdaea03cc2ed900))
* **benchmark:** add multipass VM integration test suite ([d22759b](https://github.com/rtk-ai/rtk/commit/d22759b8c5254ad9c4a455f10cb7de75e92df581))
* **benchmark:** add Swift ecosystem tests (6 commands + savings) ([1fbb6d9](https://github.com/rtk-ai/rtk/commit/1fbb6d935b4a0d031a7862cba312eebe1303ba9b))
* **init:** add native support for Kilo Code and Google Antigravity ([d0a3797](https://github.com/rtk-ai/rtk/commit/d0a3797ec580f96948489d1e7c3329ac22a6c4eb))
* **init:** add support for kilocode and antigravity agents ([66b90f1](https://github.com/rtk-ai/rtk/commit/66b90f1ed3de81acdce61164c068c24ed7ef29db))
* **pnpm:** Add filter argument support ([2ba8d37](https://github.com/rtk-ai/rtk/commit/2ba8d372df186b4056a3b8906fc25cde8586dd42))
* **skills:** add /pr-review skill for batch PR review ([21e67a1](https://github.com/rtk-ai/rtk/commit/21e67a1113041b74542d0285e5f74587dfb30b65))
* **telemetry:** enrich daily ping with gap detection and quality metrics ([644c50f](https://github.com/rtk-ai/rtk/commit/644c50f786e5c567617e7ea907c5f312797b1265))


### Bug Fixes

* **benchmark:** address PR review feedback ([87ee81f](https://github.com/rtk-ai/rtk/commit/87ee81f08be5e7b1ca79513b1a91925d455f4f5c))
* **benchmark:** address review feedback from @FlorianBruniaux ([d13c185](https://github.com/rtk-ai/rtk/commit/d13c185aac64d14288b574df44623723a69e7b95))
* **ccusage:** add --yes flag and warn when falling back to npx ([f68fa00](https://github.com/rtk-ai/rtk/commit/f68fa0087c03d6882993b7b3eaee98e1dbab41b4))
* **clippy:** show full error blocks instead of truncated headline ([95d9d13](https://github.com/rtk-ai/rtk/commit/95d9d134b0b76d83b6162614b0a79269b2135f40))
* **clippy:** show full error blocks instead of truncated headline ([f4074f8](https://github.com/rtk-ai/rtk/commit/f4074f898a9b73b72bbcd8b18afab4831dcda406)), closes [#602](https://github.com/rtk-ai/rtk/issues/602)
* **curl:** skip JSON schema conversion for internal/localhost URLs ([577c311](https://github.com/rtk-ai/rtk/commit/577c311ecaaa8ae94f22dbe252152424d4333d04))
* **discover:** preserve golangci-lint flags in rewrite ([d85303e](https://github.com/rtk-ai/rtk/commit/d85303ec4893deb904260f5dc11b7df906a50c07))
* **docs:** update TELEMETRY.md to match code after review fixes ([be5c057](https://github.com/rtk-ai/rtk/commit/be5c0576d95566f37f266fd9f92e2a1b263697bd))
* **find:** include hidden files when pattern targets dotfiles ([#1101](https://github.com/rtk-ai/rtk/issues/1101)) ([dbeeaed](https://github.com/rtk-ai/rtk/commit/dbeeaed16aee79674ec2fd3778b7b11b10b847c6))
* **git:** re-insert -- separator when clap consumes it from git diff args ([#1215](https://github.com/rtk-ai/rtk/issues/1215)) ([9979c69](https://github.com/rtk-ai/rtk/commit/9979c699307a4adad2c2df0f2bc3b663df653311))
* **git:** remove -u short alias from --ultra-compact to fix git push -u ([6b76fdb](https://github.com/rtk-ai/rtk/commit/6b76fdb87d7c54cfc2a1b0e6117dd78b8430910b))
* **golangci-lint:** restore run wrapper and align guidance ([4f4e4d2](https://github.com/rtk-ai/rtk/commit/4f4e4d2b5a3529030fe4089f60d2f4b8740b5d53))
* **golangci-lint:** support inline global flags before run ([24f2ada](https://github.com/rtk-ai/rtk/commit/24f2adaf8fb541c2564fa7dfb423947932e68fb4))
* **go:** prevent double-counted failures when test-level fail also triggers package-level fail ([#958](https://github.com/rtk-ai/rtk/issues/958)) ([4fc15ef](https://github.com/rtk-ai/rtk/commit/4fc15ef2c1c80336ffaafa4179db4cee6f39236a))
* **go:** prevent double-counting failures when package-level fail cascades from test failures ([#958](https://github.com/rtk-ai/rtk/issues/958)) ([9722d5e](https://github.com/rtk-ai/rtk/commit/9722d5ebd8916f9b398bdc01b1102d42ab2b8795))
* **hooks:** ensure default permission verdict prompts user for confirmation ([40462c0](https://github.com/rtk-ai/rtk/commit/40462c05e66f116928de365a0d271bdfd61cec72))
* **hooks:** require all segments to match allow rules ([#1213](https://github.com/rtk-ai/rtk/issues/1213)) ([40c9dbc](https://github.com/rtk-ai/rtk/commit/40c9dbc7dbbf9332d6859060765c582a880f0fde))
* **init:** honor CODEX_HOME for Codex global paths ([d442799](https://github.com/rtk-ai/rtk/commit/d442799e34d522c87a6eb60c2ff373385d201315))
* **init:** install Codex global instructions in CODEX_HOME ([a257688](https://github.com/rtk-ai/rtk/commit/a2576883a27c5f915ba0ae7883a51006411b3ae5))
* **json:** rename --schema to --keys-only, closes [#621](https://github.com/rtk-ai/rtk/issues/621) ([c16713a](https://github.com/rtk-ai/rtk/commit/c16713a973b563a6cba283c830b67c8c470e419f))
* **ls:** filter quality wrong truncation ([aa6317f](https://github.com/rtk-ai/rtk/commit/aa6317fb83a5d9883623a4d3bee7a25bc99dcb4c))
* **permissions:** glob_matches middle-wildcard matches commands without trailing args ([#1105](https://github.com/rtk-ai/rtk/issues/1105)) ([3db8070](https://github.com/rtk-ai/rtk/commit/3db8070b51b9a312fcca20a8460d3d6259cc38b7))
* **pnpm:** list command not working ([ba235d8](https://github.com/rtk-ai/rtk/commit/ba235d85974c0a85b25e290a8bb83648800438a6))
* **pytest:** -q mode summary line not detected ([57502a5](https://github.com/rtk-ai/rtk/commit/57502a5bef1fb56109a57cf2ea7377fd271253a7))
* report package-level failures (timeouts, signals) in go test summary ([0b1c32b](https://github.com/rtk-ai/rtk/commit/0b1c32b3cc9a3e73418d401d1d481c1611c7ec0b))
* report package-level failures (timeouts, signals) in go test summary ([c85a387](https://github.com/rtk-ai/rtk/commit/c85a387363e2079234b6141aad26418172c0e61a)), closes [#958](https://github.com/rtk-ai/rtk/issues/958)
* **security:** correct email domain from .dev to .app ([47383e8](https://github.com/rtk-ai/rtk/commit/47383e80197fc56e38f880f33a6b54261b82523c))
* **tee:** prevent panic on UTF-8 multi-byte truncation boundary ([da486bf](https://github.com/rtk-ai/rtk/commit/da486bf394330c804cd1cd12e4b6835f18de5205))
* **telemetry:** 7 bugs in enrichment — privacy leak, broken meta_usage, pricing ([15f666d](https://github.com/rtk-ai/rtk/commit/15f666dd8dbd18648cb7bd14a6f9f3cac2f7d10b))
* **telemetry:** clean code ([8156081](https://github.com/rtk-ai/rtk/commit/81560812610686fa5ca3633c2bf0b79c05eaa7d9))
* **telemetry:** consent, erasure, auth, docs ([2e4cc4b](https://github.com/rtk-ai/rtk/commit/2e4cc4bb5226444c8c0bfc827baf0c101c3759e8))
* **telemetry:** non-terminal consent, single config load ([7821e98](https://github.com/rtk-ai/rtk/commit/7821e9872fd1f1ae9b40eb8a4458049869acc36b))
* **telemetry:** RGPD-compliant, consent gate, erasure, privacy controls ([6a5bc84](https://github.com/rtk-ai/rtk/commit/6a5bc847e06cf6066e6f4aeed5a3ad0803a3649b))

## [0.35.0](https://github.com/rtk-ai/rtk/compare/v0.34.3...v0.35.0) (2026-04-06)


### Features

* **aws:** expand CLI filters from 8 to 25 subcommands ([402c48e](https://github.com/rtk-ai/rtk/commit/402c48e66988e638a5b4f4dd193238fc1d0fe18f))


### Bug Fixes

* **cmd:** read/cat multiple file and consistent behavior ([3f58018](https://github.com/rtk-ai/rtk/commit/3f58018f4af1d7206457929cf80bb4534203c3ee))
* **docs:** clean some docs + disclaimer ([deda44f](https://github.com/rtk-ai/rtk/commit/deda44f73607981f3d27ecc6341ce927aab34d37))
* **gh:** pass through gh pr merge instead of canned response ([#938](https://github.com/rtk-ai/rtk/issues/938)) ([8465ca9](https://github.com/rtk-ai/rtk/commit/8465ca953fa9d70dcc971a941c19465d456eb7d4))
* **gh:** pass through gh pr merge instead of canned response ([#938](https://github.com/rtk-ai/rtk/issues/938)) ([e1f2845](https://github.com/rtk-ai/rtk/commit/e1f2845df06a8d8b8325945dc4940ec5f530e4cc))
* **git:** inherit stdin for commit and push to preserve SSH signing ([#733](https://github.com/rtk-ai/rtk/issues/733)) ([eefeae4](https://github.com/rtk-ai/rtk/commit/eefeae45656ff2607c3f519c8eae235e3f0fe411))
* **git:** inherit stdin for commit and push to preserve SSH signing ([#733](https://github.com/rtk-ai/rtk/issues/733)) ([6cee6c6](https://github.com/rtk-ai/rtk/commit/6cee6c60b80f914ed9505e3925d85cadec43ab97))
* **git:** preserve full diff hunk headers ([62f4452](https://github.com/rtk-ai/rtk/commit/62f445227679f3df293fe35e9b18cc5ab39d7963))
* **git:** preserve full diff hunk headers ([09b3ff9](https://github.com/rtk-ai/rtk/commit/09b3ff9424e055f5fe25e535e5b60e077f8344f9))
* **go:** avoid false build errors from download logs ([9c1cf2f](https://github.com/rtk-ai/rtk/commit/9c1cf2f403534fa7874638b1b983c2d7f918a185))
* **go:** avoid false build errors from download logs ([d44fd3e](https://github.com/rtk-ai/rtk/commit/d44fd3e034208e3bcd59c2c46f7720eec4f10c98))
* **go:** cover more build failure shapes ([2425ad6](https://github.com/rtk-ai/rtk/commit/2425ad68e5386d19e5ec9ff1ca151a6d2c9a56d3))
* **go:** preserve failing test location context ([1481bc5](https://github.com/rtk-ai/rtk/commit/1481bc590924031456a6022510275c29c09e330e))
* **go:** preserve failing test location context ([374fe64](https://github.com/rtk-ai/rtk/commit/374fe64cfbedcd676733973e81a63a6dfecbb1b7))
* **go:** restore build error coverage ([1177c9c](https://github.com/rtk-ai/rtk/commit/1177c9c873ac63b6c0bcc9e1b664a705baa0ad7a))
* **grep:** close subprocess stdin to prevent memory leak ([#897](https://github.com/rtk-ai/rtk/issues/897)) ([7217562](https://github.com/rtk-ai/rtk/commit/72175623551f40b581b4a7f6ed966c1e4a9c7358))
* **grep:** close subprocess stdin to prevent memory leak ([#897](https://github.com/rtk-ai/rtk/issues/897)) ([09979cf](https://github.com/rtk-ai/rtk/commit/09979cf29701a1b775bcac761d24ec0e055d1bec))
* **hook_check:** detect missing integrations ([9cf9ccc](https://github.com/rtk-ai/rtk/commit/9cf9ccc1ac39f8bba37e932c7d318a3aa7a34ae9))
* **init:** remove opt-out instruction from telemetry message ([7571c8e](https://github.com/rtk-ai/rtk/commit/7571c8e101c41ee64c51e2bd64697f85f9142423))
* **init:** remove telemetry info lines from init output ([7dbef2c](https://github.com/rtk-ai/rtk/commit/7dbef2ce00824d26f2057e4c3c76e429e2e23088))
* **main:** kill zombie processes + path for rtk md ([d16fc6d](https://github.com/rtk-ai/rtk/commit/d16fc6dacbfec912c21522939b15b7bbd9719487))
* **main:** kill zombie processes + path for rtk md + missing intergrations ([a919335](https://github.com/rtk-ai/rtk/commit/a919335519ed4a5259a212e56407cb312aa99bac))
* **merge:** changelog conflicts ([d92c5d2](https://github.com/rtk-ai/rtk/commit/d92c5d264a49483c8d6079e04d946a79bc990a74))
* **proxy:** kill child process on SIGINT/SIGTERM to prevent orphans ([d813919](https://github.com/rtk-ai/rtk/commit/d813919a24546e044e7844fc7ed05fef4ec24033))
* **proxy:** kill child process on SIGINT/SIGTERM to prevent orphans ([3318510](https://github.com/rtk-ai/rtk/commit/33185101fc122d0c11a25a4e02ac9f3a7dc7e3bb))
* **review:** address ChildGuard disarm, stdin dedup, hook masking ([d85fe33](https://github.com/rtk-ai/rtk/commit/d85fe3384b87c16fafd25ec7bcadbff6e69f3f1f))
* **security:** default to ask when no permission rule matches ([#886](https://github.com/rtk-ai/rtk/issues/886)) ([158c745](https://github.com/rtk-ai/rtk/commit/158c74527f6591d372e40a78cd604d73a20649a9))
* **security:** default to ask when no permission rule matches ([#886](https://github.com/rtk-ai/rtk/issues/886)) ([41a6c6b](https://github.com/rtk-ai/rtk/commit/41a6c6bf6da78a4754794fdc6a1469df2e327920))
* **tracking:** use std::env::temp_dir() for compatibility (instead of unix tmp) ([e918661](https://github.com/rtk-ai/rtk/commit/e918661440d7b50321f0535032f52c5e87aaf3cb))

## [Unreleased]

### Bug Fixes

* **git:** remove `-u` short alias from `--ultra-compact` to fix `git push -u` upstream tracking ([#1086](https://github.com/rtk-ai/rtk/issues/1086))

## [0.35.0](https://github.com/rtk-ai/rtk/compare/v0.34.3...v0.35.0) (2026-04-06)


### Features

* **aws:** expand CLI filters from 8 to 25 subcommands ([402c48e](https://github.com/rtk-ai/rtk/commit/402c48e66988e638a5b4f4dd193238fc1d0fe18f))


### Bug Fixes

* **cmd:** read/cat multiple file and consistent behavior ([3f58018](https://github.com/rtk-ai/rtk/commit/3f58018f4af1d7206457929cf80bb4534203c3ee))
* **docs:** clean some docs + disclaimer ([deda44f](https://github.com/rtk-ai/rtk/commit/deda44f73607981f3d27ecc6341ce927aab34d37))
* **gh:** pass through gh pr merge instead of canned response ([#938](https://github.com/rtk-ai/rtk/issues/938)) ([8465ca9](https://github.com/rtk-ai/rtk/commit/8465ca953fa9d70dcc971a941c19465d456eb7d4))
* **gh:** pass through gh pr merge instead of canned response ([#938](https://github.com/rtk-ai/rtk/issues/938)) ([e1f2845](https://github.com/rtk-ai/rtk/commit/e1f2845df06a8d8b8325945dc4940ec5f530e4cc))
* **git:** inherit stdin for commit and push to preserve SSH signing ([#733](https://github.com/rtk-ai/rtk/issues/733)) ([eefeae4](https://github.com/rtk-ai/rtk/commit/eefeae45656ff2607c3f519c8eae235e3f0fe411))
* **git:** inherit stdin for commit and push to preserve SSH signing ([#733](https://github.com/rtk-ai/rtk/issues/733)) ([6cee6c6](https://github.com/rtk-ai/rtk/commit/6cee6c60b80f914ed9505e3925d85cadec43ab97))
* **git:** preserve full diff hunk headers ([62f4452](https://github.com/rtk-ai/rtk/commit/62f445227679f3df293fe35e9b18cc5ab39d7963))
* **git:** preserve full diff hunk headers ([09b3ff9](https://github.com/rtk-ai/rtk/commit/09b3ff9424e055f5fe25e535e5b60e077f8344f9))
* **go:** avoid false build errors from download logs ([9c1cf2f](https://github.com/rtk-ai/rtk/commit/9c1cf2f403534fa7874638b1b983c2d7f918a185))
* **go:** avoid false build errors from download logs ([d44fd3e](https://github.com/rtk-ai/rtk/commit/d44fd3e034208e3bcd59c2c46f7720eec4f10c98))
* **go:** cover more build failure shapes ([2425ad6](https://github.com/rtk-ai/rtk/commit/2425ad68e5386d19e5ec9ff1ca151a6d2c9a56d3))
* **go:** preserve failing test location context ([1481bc5](https://github.com/rtk-ai/rtk/commit/1481bc590924031456a6022510275c29c09e330e))
* **go:** preserve failing test location context ([374fe64](https://github.com/rtk-ai/rtk/commit/374fe64cfbedcd676733973e81a63a6dfecbb1b7))
* **go:** restore build error coverage ([1177c9c](https://github.com/rtk-ai/rtk/commit/1177c9c873ac63b6c0bcc9e1b664a705baa0ad7a))
* **grep:** close subprocess stdin to prevent memory leak ([#897](https://github.com/rtk-ai/rtk/issues/897)) ([7217562](https://github.com/rtk-ai/rtk/commit/72175623551f40b581b4a7f6ed966c1e4a9c7358))
* **grep:** close subprocess stdin to prevent memory leak ([#897](https://github.com/rtk-ai/rtk/issues/897)) ([09979cf](https://github.com/rtk-ai/rtk/commit/09979cf29701a1b775bcac761d24ec0e055d1bec))
* **hook_check:** detect missing integrations ([9cf9ccc](https://github.com/rtk-ai/rtk/commit/9cf9ccc1ac39f8bba37e932c7d318a3aa7a34ae9))
* **init:** remove opt-out instruction from telemetry message ([7571c8e](https://github.com/rtk-ai/rtk/commit/7571c8e101c41ee64c51e2bd64697f85f9142423))
* **init:** remove telemetry info lines from init output ([7dbef2c](https://github.com/rtk-ai/rtk/commit/7dbef2ce00824d26f2057e4c3c76e429e2e23088))
* **main:** kill zombie processes + path for rtk md ([d16fc6d](https://github.com/rtk-ai/rtk/commit/d16fc6dacbfec912c21522939b15b7bbd9719487))
* **main:** kill zombie processes + path for rtk md + missing intergrations ([a919335](https://github.com/rtk-ai/rtk/commit/a919335519ed4a5259a212e56407cb312aa99bac))
* **merge:** changelog conflicts ([d92c5d2](https://github.com/rtk-ai/rtk/commit/d92c5d264a49483c8d6079e04d946a79bc990a74))
* **proxy:** kill child process on SIGINT/SIGTERM to prevent orphans ([d813919](https://github.com/rtk-ai/rtk/commit/d813919a24546e044e7844fc7ed05fef4ec24033))
* **proxy:** kill child process on SIGINT/SIGTERM to prevent orphans ([3318510](https://github.com/rtk-ai/rtk/commit/33185101fc122d0c11a25a4e02ac9f3a7dc7e3bb))
* **review:** address ChildGuard disarm, stdin dedup, hook masking ([d85fe33](https://github.com/rtk-ai/rtk/commit/d85fe3384b87c16fafd25ec7bcadbff6e69f3f1f))
* **security:** default to ask when no permission rule matches ([#886](https://github.com/rtk-ai/rtk/issues/886)) ([158c745](https://github.com/rtk-ai/rtk/commit/158c74527f6591d372e40a78cd604d73a20649a9))
* **security:** default to ask when no permission rule matches ([#886](https://github.com/rtk-ai/rtk/issues/886)) ([41a6c6b](https://github.com/rtk-ai/rtk/commit/41a6c6bf6da78a4754794fdc6a1469df2e327920))
* **tracking:** use std::env::temp_dir() for compatibility (instead of unix tmp) ([e918661](https://github.com/rtk-ai/rtk/commit/e918661440d7b50321f0535032f52c5e87aaf3cb))

## [Unreleased]

### Features

* **aws:** expand CLI filters from 8 to 25 subcommands — CloudWatch Logs, CloudFormation events, Lambda, IAM, DynamoDB (with type unwrapping), ECS tasks, EC2 security groups, S3API objects, S3 sync/cp, EKS, SQS, Secrets Manager ([#885](https://github.com/rtk-ai/rtk/pull/885))
* **aws:** add shared runner `run_aws_filtered()` eliminating per-handler boilerplate
* **tee:** add `force_tee_hint()` — truncated output saves full data to file with recovery hint

## [0.34.3](https://github.com/rtk-ai/rtk/compare/v0.34.2...v0.34.3) (2026-04-02)


### Bug Fixes

* **automod:** add auto discovery for cmds ([234909d](https://github.com/rtk-ai/rtk/commit/234909d2c754ade2fdc939b0a1435a8e34ffc305))
* **ci:** fix validate-docs.sh broken module count check ([bbe3da6](https://github.com/rtk-ai/rtk/commit/bbe3da642b5fc4b065b13a65647ea0ebf5264e65))
* **cleaning:** constant extract ([aabc016](https://github.com/rtk-ai/rtk/commit/aabc0167bc013fd2d0c61a687580f6e69305500a))
* **cmds:** migrate remaining exit_code to exit_code_from_output ([ba9fa34](https://github.com/rtk-ai/rtk/commit/ba9fa345f3d1d14bd0af236ec9aa8a9a0e5581d6))
* **cmds:** more covering for run_filtered ([e48485a](https://github.com/rtk-ai/rtk/commit/e48485adc6a33d12b70664598020595cf7dfcd7e))
* **docs:** add documentation ([2f7278a](https://github.com/rtk-ai/rtk/commit/2f7278ac5992bf2e84b763fb05642d89900ba495))
* **docs:** add maintainers docs ([14265b4](https://github.com/rtk-ai/rtk/commit/14265b48c3a15e459a31da11250a51ab5830a508))
* **refacto-p1:** unified cmds execution flow  (+ rm dead code) ([75bd607](https://github.com/rtk-ai/rtk/commit/75bd607d55235f313855f5fe8c9eceafd73700a7))
* **refacto-p2:** more standardize ([47a76ea](https://github.com/rtk-ai/rtk/commit/47a76ea35ed2fe02a3600792163f727fa3a94ff2))
* **refacto-p2:** more standardize ([92c671a](https://github.com/rtk-ai/rtk/commit/92c671a175a5e2bf09720fd1a8591140bcb473a0))
* **refacto:** wrappers for standardization, exit codes lexer tokenizer, constants, code clean ([bff0258](https://github.com/rtk-ai/rtk/commit/bff02584243f1b73418418b0c05365acf56fbb36))
* **registry:** quoted env prefix + inline regex cleanup + routing docs ([f3217a4](https://github.com/rtk-ai/rtk/commit/f3217a467b543a3181605b257162f2b3ab5d5df0))
* **review:** address PR [#910](https://github.com/rtk-ai/rtk/issues/910) review feedback ([0a8b8fd](https://github.com/rtk-ai/rtk/commit/0a8b8fd0693fa504f376146cbbcafe9ddf4632c8))
* **review:** PR [#934](https://github.com/rtk-ai/rtk/issues/934) ([5bd35a3](https://github.com/rtk-ai/rtk/commit/5bd35a33ad6abe5278749726bed19912664531c2))
* **review:** PR [#934](https://github.com/rtk-ai/rtk/issues/934) ([bae7930](https://github.com/rtk-ai/rtk/commit/bae79301194bbb48d1cbb39554096c3225f7cb73))
* **rules:** add wc RtkRule with pattern field for develop compat ([d75e864](https://github.com/rtk-ai/rtk/commit/d75e864f20451a5e17918c75f2ea32672f65e1f4))
* **standardize:** git+kube sub wrappers run_filtered ([7fd221f](https://github.com/rtk-ai/rtk/commit/7fd221f44660bcf411aa333d2c35a49ff89e7961))
* **standardize:** merge pattern into rues ([08aabb9](https://github.com/rtk-ai/rtk/commit/08aabb95c3ae6e0b734f696264e1e1a8c0f0b22e))

## [0.34.2](https://github.com/rtk-ai/rtk/compare/v0.34.1...v0.34.2) (2026-03-30)


### Bug Fixes

* **emots:** replace 📊 with "Summary:" ([495a152](https://github.com/rtk-ai/rtk/commit/495a152059feabc7b516b96e804757608b87a10a))
* **refacto-codebase:** technical docs & sub folders ([927daef](https://github.com/rtk-ai/rtk/commit/927daef49b8f771d195201d196378e27e0ee8a2b))

## [0.34.1](https://github.com/rtk-ai/rtk/compare/v0.34.0...v0.34.1) (2026-03-28)


### Bug Fixes

* **security:** missing toml pkg ([51f9c88](https://github.com/rtk-ai/rtk/commit/51f9c888b81169309df92f7fa3a6f705d44adcab))
* **security:** salt device hash for telemetry ([32fdbbb](https://github.com/rtk-ai/rtk/commit/32fdbbbb6923c70d343fab14b4b0ce70424e610f))
* **security:** set 0600 permissions on salt file ([5eae11d](https://github.com/rtk-ai/rtk/commit/5eae11d16410dc4ff26e97672e5367b14efaab76))
* **telemetry:** cache salt in-process ([22dc059](https://github.com/rtk-ai/rtk/commit/22dc059310b0408adedc2d1228de339e16ea6c0a))
* **telemetry:** docs + real info from "rtk init -g" ([33195cc](https://github.com/rtk-ai/rtk/commit/33195cc686318ddcca54edfdd1215bd9fd28f891))
* **telemetry:** hash + salt ([92996b1](https://github.com/rtk-ai/rtk/commit/92996b127257eae16d3e17179592b2899f19254f))

## [0.34.0](https://github.com/rtk-ai/rtk/compare/v0.33.1...v0.34.0) (2026-03-26)


### Features

* **init:** add --copilot flag for GitHub Copilot integration ([9e19aac](https://github.com/rtk-ai/rtk/commit/9e19aac75e790ecbfd1dc5b2d01786f6b9edf506)), closes [#823](https://github.com/rtk-ai/rtk/issues/823)


### Bug Fixes

* **diff:** correct truncation overflow count in condense_unified_diff ([5399f83](https://github.com/rtk-ai/rtk/commit/5399f836a5c642121f0f6e7812ff4131d84d0509))
* **diff:** never truncate diff content — show all changes in full ([80fc29a](https://github.com/rtk-ai/rtk/commit/80fc29a839f51ef605474037e1a8fd86b4aac05a)), closes [#827](https://github.com/rtk-ai/rtk/issues/827)
* **git:** replace vague truncation markers with exact counts ([185fb97](https://github.com/rtk-ai/rtk/commit/185fb97061517922ea5844d8c6008f2eb86fd55d))
* **merge:** resolve conflict with develop in diff_cmd.rs ([6a5ae14](https://github.com/rtk-ai/rtk/commit/6a5ae1484b32c38bd99baca925175ae610e3d1e3))
* **read:** default to no filtering — show full file content ([5e0f3ba](https://github.com/rtk-ai/rtk/commit/5e0f3ba774eab52f8ca2ac603e2ae4eae79b2edc)), closes [#822](https://github.com/rtk-ai/rtk/issues/822)
* **read:** detect binary files and prevent empty output on filter failure ([8886c14](https://github.com/rtk-ai/rtk/commit/8886c14c9cf97fb4413efec3be8e50fdb84824e9)), closes [#822](https://github.com/rtk-ai/rtk/issues/822)
* rewrite swift test commands ([599ad25](https://github.com/rtk-ai/rtk/commit/599ad25deb0f8dc9ecab37f4bbe26324dac07b2e))
* truncation accuracy + Copilot init + binary file detection ([966bcbe](https://github.com/rtk-ai/rtk/commit/966bcbe638be18bbaba4298df985804643f82c85))
* **truncation:** accurate overflow counts and omission indicators ([58a9633](https://github.com/rtk-ai/rtk/commit/58a963347467613d48db05ad56bc8f1f3a06b65d))

## [Unreleased]

### Bug Fixes

* **wc:** `wc` filter was never invoked by the hook — removed `"wc "` from `IGNORED_PREFIXES` and added registry entry so `wc` commands are rewritten to `rtk wc`
* **diff:** correct truncation overflow count in condense_unified_diff ([#833](https://github.com/rtk-ai/rtk/pull/833)) ([5399f83](https://github.com/rtk-ai/rtk/commit/5399f83))
* **git:** replace vague truncation markers with exact counts in log and grep output ([#833](https://github.com/rtk-ai/rtk/pull/833)) ([185fb97](https://github.com/rtk-ai/rtk/commit/185fb97))

## [0.33.1](https://github.com/rtk-ai/rtk/compare/v0.33.0...v0.33.1) (2026-03-25)


### Bug Fixes

* **cicd:** dev- prefix for pre-release tags ([522bd64](https://github.com/rtk-ai/rtk/commit/522bd648c8cae41f6cadedcd40a96d879c6ecf0a))
* **cicd:** use dev- prefix for pre-release tags ([9c21275](https://github.com/rtk-ai/rtk/commit/9c212752fc0401820f8665198f00882684496175))
* **cicd:** use dev- prefix for pre-release tags to avoid polluting release-please ([32c67e0](https://github.com/rtk-ai/rtk/commit/32c67e01326374f0365602f61542a3639a8f121b))
* hook security + stderr redirects + version bump ([#807](https://github.com/rtk-ai/rtk/issues/807)) ([0649e97](https://github.com/rtk-ai/rtk/commit/0649e974fb8f27778ef0d22aa97905d9ebc8f03c))
* **hook:** respect Claude Code deny/ask permission rules on rewrite ([a051a6f](https://github.com/rtk-ai/rtk/commit/a051a6f5e56c7ee59375a365580bced634e29c02))
* strip trailing stderr redirects before rewrite matching ([#530](https://github.com/rtk-ai/rtk/issues/530)) ([edd9c02](https://github.com/rtk-ai/rtk/commit/edd9c02e892b297a7e349031b61ef971c982b53d))
* strip trailing stderr redirects before rewrite matching ([#530](https://github.com/rtk-ai/rtk/issues/530)) ([36a6f48](https://github.com/rtk-ai/rtk/commit/36a6f482296d6fc85f8116040a16de2e128733f8))

## [0.33.0-rc.54](https://github.com/rtk-ai/rtk/compare/v0.32.0-rc.54...v0.33.0-rc.54) (2026-03-24)


### Features

* **ruby:** add Ruby on Rails support (rspec, rubocop, rake, bundle) ([#724](https://github.com/rtk-ai/rtk/issues/724)) ([15bc0f8](https://github.com/rtk-ai/rtk/commit/15bc0f8d6e135371688d5fd42decc6d8a99454f0))


### Bug Fixes

* add telemetry documentation and init notice ([#640](https://github.com/rtk-ai/rtk/issues/640)) ([#788](https://github.com/rtk-ai/rtk/issues/788)) ([0eecee5](https://github.com/rtk-ai/rtk/commit/0eecee5bf35ffd8b13f36a59ec39bd52626948d3))
* **cargo:** preserve test compile diagnostics ([97b6878](https://github.com/rtk-ai/rtk/commit/97b68783f50d209c2c599ae42cc638520749e668))
* **cicd:** explicit fetch tag ([3b94b60](https://github.com/rtk-ai/rtk/commit/3b94b602ed24b9ecec597ce001e59f325caaadd4))
* **cicd:** gete release like tag for pre-release ([53bc81e](https://github.com/rtk-ai/rtk/commit/53bc81e9e6d3d0876fb1a23dbf6f08bc074b68be))
* **cicd:** issue 668 - pre release tag ([200af43](https://github.com/rtk-ai/rtk/commit/200af436d48dd2539cb00652b082f25c57873c9c))
* **cicd:** missing doc ([8657494](https://github.com/rtk-ai/rtk/commit/865749438e67f6da7f719d054bf377d857925ad3))
* **cicd:** pre-release correct tag ([1536667](https://github.com/rtk-ai/rtk/commit/15366678adeece701f38e91204128b070c0e3fc4))
* **dotnet:** TRX injection for Microsoft.Testing.Platform projects ([8eefef1](https://github.com/rtk-ai/rtk/commit/8eefef1b496035ce898effc5446e6851084d6fa4))
* **formatter:** show full error message for test failures ([#690](https://github.com/rtk-ai/rtk/issues/690)) ([dc6b026](https://github.com/rtk-ai/rtk/commit/dc6b0260ab4c1bdbccb4b775d879eb473b212c21))
* **formatter:** show full error message for test failures ([#690](https://github.com/rtk-ai/rtk/issues/690)) ([f7b09fc](https://github.com/rtk-ai/rtk/commit/f7b09fc86a693acf2b52954215ff0c4e6c5d03f9))
* **gh:** passthrough --comments flag in issue/pr view ([75cd223](https://github.com/rtk-ai/rtk/commit/75cd2232e274f898d8a335ba866fc507ce64b949))
* **gh:** passthrough --comments flag in issue/pr view ([fdeb09f](https://github.com/rtk-ai/rtk/commit/fdeb09fb93564e795711e9a531d2e2e20187c3a7)), closes [#720](https://github.com/rtk-ai/rtk/issues/720)
* **gh:** skip compact_diff for --name-only/--stat flags in pr diff ([2ef0690](https://github.com/rtk-ai/rtk/commit/2ef0690767eb733c705e4de56d02c64696a4acc6)), closes [#730](https://github.com/rtk-ai/rtk/issues/730)
* **gh:** skip compact_diff for --name-only/--stat in pr diff ([c576249](https://github.com/rtk-ai/rtk/commit/c57624931a96181f869645817fdd96bc056da044))
* **golangci-lint:** add v2 compatibility with runtime version detection ([95a4961](https://github.com/rtk-ai/rtk/commit/95a4961e4aa3ba5307b3dfad246c6168c4caeab8))
* **golangci:** use resolved_command for version detection, move test fixture to file ([6aa5e90](https://github.com/rtk-ai/rtk/commit/6aa5e90dc466f87c88a2401b4eb2aa0f323379f4))
* increase signal in git diff, git log, and json filters ([#621](https://github.com/rtk-ai/rtk/issues/621)) ([#708](https://github.com/rtk-ai/rtk/issues/708)) ([4edc3fc](https://github.com/rtk-ai/rtk/commit/4edc3fc0838e25ee6d1754c7e987b5507742f600))
* **playwright:** add tee_and_hint pass-through on failure ([#690](https://github.com/rtk-ai/rtk/issues/690)) ([b4ccf04](https://github.com/rtk-ai/rtk/commit/b4ccf046f59ce6ed1396e4d8c46f8a35152d6d09))
* preserve cargo test compile diagnostics ([15d5beb](https://github.com/rtk-ai/rtk/commit/15d5beb9f70caf1f84e9b506faaf840c70c1cf4e))
* **ruby:** use rails test for positional file args in rtk rake ([ec92c43](https://github.com/rtk-ai/rtk/commit/ec92c43f231eb2321a4b423b0eb8487f98161aac))
* **ruby:** use rails test for positional file args in rtk rake ([138e914](https://github.com/rtk-ai/rtk/commit/138e91411b4802e445a97429056cca73282d09e1))
* update Discord invite link ([#711](https://github.com/rtk-ai/rtk/issues/711)) ([#786](https://github.com/rtk-ai/rtk/issues/786)) ([af56573](https://github.com/rtk-ai/rtk/commit/af56573ae2b234123e4685fd945980e644f40fa3))

## [Unreleased]

### Bug Fixes

* **hook:** respect Claude Code deny/ask permission rules on rewrite — hook now checks settings.json before rewriting commands, preventing bypass of user-configured deny/ask permissions
* **git:** replace symbol prefixes (`* branch`, `+ Staged:`, `~ Modified:`, `? Untracked:`) with plain lowercase labels (`branch:`, `staged:`, `modified:`, `untracked:`) in git status output
* **ruby:** use `rails test` instead of `rake test` when positional file args are passed — `rake test` ignores positional files and only supports `TEST=path`

### Features

* **ruby:** add RSpec test runner filter with JSON parsing and text fallback (60%+ reduction)
* **ruby:** add RuboCop linter filter with JSON parsing, grouped by cop/severity (60%+ reduction)
* **ruby:** add Minitest filter for `rake test` / `rails test` with state machine parser (85-90% reduction)
* **ruby:** add TOML filter for `bundle install/update` — strip `Using` lines (90%+ reduction)
* **ruby:** add `ruby_exec()` shared utility for auto-detecting `bundle exec` when Gemfile exists
* **ruby:** add discover/rewrite rules for rake, rails, rspec, rubocop, and bundle commands

### Bug Fixes

* **cargo:** preserve compile diagnostics when `cargo test` fails before any test suites run
## [0.31.0](https://github.com/rtk-ai/rtk/compare/v0.30.1...v0.31.0) (2026-03-19)


### Features

* 9-tool AI agent support + emoji removal ([#704](https://github.com/rtk-ai/rtk/issues/704)) ([737dada](https://github.com/rtk-ai/rtk/commit/737dada4a56c0d7a482cc438e7280340d634f75d))

## [0.30.1](https://github.com/rtk-ai/rtk/compare/v0.30.0...v0.30.1) (2026-03-18)


### Bug Fixes

* remove all decorative emojis from CLI output ([#687](https://github.com/rtk-ai/rtk/issues/687)) ([#686](https://github.com/rtk-ai/rtk/issues/686)) ([4792008](https://github.com/rtk-ai/rtk/commit/4792008fc15553cbb9aeaa602f773a5f8f7f7afe))

## [0.30.0](https://github.com/rtk-ai/rtk/compare/v0.29.0...v0.30.0) (2026-03-16)


### Features

* add rtk session command for adoption overview ([be67d66](https://github.com/rtk-ai/rtk/commit/be67d660100c06a0751c08d943dc884ad5bff6a3))
* add rtk session command for adoption overview ([12d44c4](https://github.com/rtk-ai/rtk/commit/12d44c4068d7d4f65d5bd7551af29ab5a2352ed1)), closes [#487](https://github.com/rtk-ai/rtk/issues/487)
* add worktree slash commands for isolated development ([#364](https://github.com/rtk-ai/rtk/issues/364)) ([ab83e79](https://github.com/rtk-ai/rtk/commit/ab83e7933ebc26ca76f843d33285729875efb913))
* Claude Code tooling — 2 agents, 7 commands, 2 rules, 4 skills ([#491](https://github.com/rtk-ai/rtk/issues/491)) ([7b7a5ae](https://github.com/rtk-ai/rtk/commit/7b7a5ae4b6d23fbb882ed7d5e815e2ed0672c46c))


### Bug Fixes

* 6 critical bugs — exit codes, unwrap, lazy regex ([#626](https://github.com/rtk-ai/rtk/issues/626)) ([3005ebd](https://github.com/rtk-ai/rtk/commit/3005ebd0ad07912ae919687f6d3d49482aabaeac))
* align 7 TOML filter tests with on_empty behavior ([04ed6d8](https://github.com/rtk-ai/rtk/commit/04ed6d8c314dcbf86b147903b5a7f1cd956dc980))
* align 7 TOML filter tests with on_empty behavior ([9a499b9](https://github.com/rtk-ai/rtk/commit/9a499b9714e97a553d5603680ab1f843034acf28))
* **cicd-docs:** add agent reviewer + some contribute guidelines ([de710f4](https://github.com/rtk-ai/rtk/commit/de710f4ea30c333130c46f8a2e2c5b6b9edd4889))
* **cicd-docs:** some logs to understand what is happening when check docs ([191ea9a](https://github.com/rtk-ai/rtk/commit/191ea9af9f99ee78d74385fe1952ce83045e4afe))
* **cicd:** Clean cicd, rework depends and add pre-release ([d24a765](https://github.com/rtk-ai/rtk/commit/d24a7650e26aca89224a3ec5d263f1ce7c7121d6))
* **cicd:** Clean cicd, rework depends and add pre-release ([6303e95](https://github.com/rtk-ai/rtk/commit/6303e9530a379a8e3939e6c122ab4cf07cb16751))
* **cicd:** clippy - do not treat warn as error ([5da5db2](https://github.com/rtk-ai/rtk/commit/5da5db222d9927394995ccaeb3afc103e80c22bd))
* failing context for doc analyze -&gt; cat from files ([c6b7db2](https://github.com/rtk-ai/rtk/commit/c6b7db2e5a6cd9a05262e934b4fc7a44c699c3b0))
* git log --oneline regression drops commits ([#619](https://github.com/rtk-ai/rtk/issues/619)) ([8e85d67](https://github.com/rtk-ai/rtk/commit/8e85d676d78b12d2c421bb892f93971fc222fb39))
* improve adoption metric by detecting hook-rewritten commands ([eb8a2c4](https://github.com/rtk-ai/rtk/commit/eb8a2c4a71072870fca4b64e90189a4453acff84))
* normalize binlogs CRLF ([5344af9](https://github.com/rtk-ai/rtk/commit/5344af9a51f06b5dc42692e42c948ff11a3173c6))
* preserve commit body in git log output ([e189bbb](https://github.com/rtk-ai/rtk/commit/e189bbbe749120eda4d98a2130937269d8c0e92a))
* preserve first line of commit body in git log output ([c3416eb](https://github.com/rtk-ai/rtk/commit/c3416eb45f2f97297ec149d296a6a500697d302b))
* remove version check from validate-docs CI ([#476](https://github.com/rtk-ai/rtk/issues/476)) ([#543](https://github.com/rtk-ai/rtk/issues/543)) ([6e61c24](https://github.com/rtk-ai/rtk/commit/6e61c2447cc03af94220ce6ce83686f155e18086))
* split chained commands in adoption metric ([127f85c](https://github.com/rtk-ai/rtk/commit/127f85c02efd52a64e461005fa142d05f81615f8))
* support git -C &lt;path&gt; in rewrite registry ([c916bab](https://github.com/rtk-ai/rtk/commit/c916bab33ae9760b234fd720c944a849141f0d2e)), closes [#555](https://github.com/rtk-ai/rtk/issues/555)
* test-all.sh aborts when gt not installed ([#500](https://github.com/rtk-ai/rtk/issues/500)) ([#544](https://github.com/rtk-ai/rtk/issues/544)) ([26f5473](https://github.com/rtk-ai/rtk/commit/26f547371798ad32aed3569965303bc4857789ed))
* trust boundary followup — TOML key typo + missing meta commands ([#625](https://github.com/rtk-ai/rtk/issues/625)) ([8d8e188](https://github.com/rtk-ai/rtk/commit/8d8e188705e5784829693a83b2076d6118154764))
* windows path fix for git tests ([0a904e2](https://github.com/rtk-ai/rtk/commit/0a904e264d58f8f4b5f10e37ec3b11f717458fe0))

## [0.29.0](https://github.com/rtk-ai/rtk/compare/v0.28.2...v0.29.0) (2026-03-12)


### Features

* rewrite engine, OpenCode support, hook system improvements ([#539](https://github.com/rtk-ai/rtk/issues/539)) ([c1de10d](https://github.com/rtk-ai/rtk/commit/c1de10d94c0a35f825b71713e2db4624310c03d1))

## [0.28.2](https://github.com/rtk-ai/rtk/compare/v0.28.1...v0.28.2) (2026-03-10)


### Bug Fixes

* add tokens_saved to telemetry payload ([#471](https://github.com/rtk-ai/rtk/issues/471)) ([#472](https://github.com/rtk-ai/rtk/issues/472)) ([f8b7d52](https://github.com/rtk-ai/rtk/commit/f8b7d52d2d25d09a44f391576bad6a7b271f1f8c))

## [0.28.1](https://github.com/rtk-ai/rtk/compare/v0.28.0...v0.28.1) (2026-03-10)


### Bug Fixes

* 4 critical bugs + telemetry enrichment ([#462](https://github.com/rtk-ai/rtk/issues/462)) ([7d76af8](https://github.com/rtk-ai/rtk/commit/7d76af84b95e0f040e8b91a154edb89f80e5c380))
* restore lost telemetry install_method enrichment ([#469](https://github.com/rtk-ai/rtk/issues/469)) ([0c5cde9](https://github.com/rtk-ai/rtk/commit/0c5cde9ec234a2b7b0376adbcb78f2be48a98e86))

## [0.28.0](https://github.com/rtk-ai/rtk/compare/v0.27.2...v0.28.0) (2026-03-10)


### Features

* **gt:** add Graphite CLI support ([#290](https://github.com/rtk-ai/rtk/issues/290)) ([7fbc4ef](https://github.com/rtk-ai/rtk/commit/7fbc4ef4b553d5e61feeb6e73d8f6a96b6df3dd9))
* TOML Part 1 — filter DSL engine + 14 built-in filters ([#349](https://github.com/rtk-ai/rtk/issues/349)) ([adda253](https://github.com/rtk-ai/rtk/commit/adda2537be1fe69625ac280f15e8c8067d08c711))
* TOML Part 2 — user-global config, shadow warning, rtk init templates, 4 new built-in filters ([#351](https://github.com/rtk-ai/rtk/issues/351)) ([926e6a0](https://github.com/rtk-ai/rtk/commit/926e6a0dd4512c4cbb0f5ac133e60cb6134a3174))
* TOML Part 3 — 15 additional built-in filters (ping, rsync, dotnet, swift, shellcheck, hadolint, poetry, composer, brew, df, ps, systemctl, yamllint, markdownlint, uv) ([#386](https://github.com/rtk-ai/rtk/issues/386)) ([b71a8d2](https://github.com/rtk-ai/rtk/commit/b71a8d24e2dbd3ff9bb423c849638bfa23830c0b))

## [0.27.2](https://github.com/rtk-ai/rtk/compare/v0.27.1...v0.27.2) (2026-03-06)


### Bug Fixes

* gh pr edit/comment pass correct subcommand to gh ([#332](https://github.com/rtk-ai/rtk/issues/332)) ([799f085](https://github.com/rtk-ai/rtk/commit/799f0856e4547318230fe150a43f50ab82e1cf03))
* pass through -R/--repo flag in gh view commands ([#328](https://github.com/rtk-ai/rtk/issues/328)) ([0a1bcb0](https://github.com/rtk-ai/rtk/commit/0a1bcb05e5737311211369dcb92b3f756a6230c6)), closes [#223](https://github.com/rtk-ai/rtk/issues/223)
* reduce gh diff / git diff / gh api truncation ([#354](https://github.com/rtk-ai/rtk/issues/354)) ([#370](https://github.com/rtk-ai/rtk/issues/370)) ([e356c12](https://github.com/rtk-ai/rtk/commit/e356c1280da9896195d0dff91e152c5f20347a65))
* strip npx/bunx/pnpm prefixes in lint linter detection ([#186](https://github.com/rtk-ai/rtk/issues/186)) ([#366](https://github.com/rtk-ai/rtk/issues/366)) ([27b35d8](https://github.com/rtk-ai/rtk/commit/27b35d84a341622aa4bf686c2ce8867f8feeb742))

## [0.27.1](https://github.com/rtk-ai/rtk/compare/v0.27.0...v0.27.1) (2026-03-06)


### Bug Fixes

* only rewrite docker compose ps/logs/build, skip unsupported subcommands ([#336](https://github.com/rtk-ai/rtk/issues/336)) ([#363](https://github.com/rtk-ai/rtk/issues/363)) ([dbc9503](https://github.com/rtk-ai/rtk/commit/dbc950395e31b4b0bc48710dc52ad01d4d73f9ba))
* preserve -- separator for cargo commands and silence fallback ([#326](https://github.com/rtk-ai/rtk/issues/326)) ([45f9344](https://github.com/rtk-ai/rtk/commit/45f9344f033d27bc370ff54c4fc0c61e52446076)), closes [#286](https://github.com/rtk-ai/rtk/issues/286) [#287](https://github.com/rtk-ai/rtk/issues/287)
* prettier false positive when not installed ([#221](https://github.com/rtk-ai/rtk/issues/221)) ([#359](https://github.com/rtk-ai/rtk/issues/359)) ([85b0b3e](https://github.com/rtk-ai/rtk/commit/85b0b3eb0bad9cbacdc32d2e9ba525728acd7cbe))
* support git commit -am, --amend and other flags ([#327](https://github.com/rtk-ai/rtk/issues/327)) ([#360](https://github.com/rtk-ai/rtk/issues/360)) ([409aed6](https://github.com/rtk-ai/rtk/commit/409aed6dbcdd7cac2a48ec5655e6f1fd8d5248e3))

## [0.27.0](https://github.com/rtk-ai/rtk/compare/v0.26.0...v0.27.0) (2026-03-05)


### Features

* warn when installed hook is outdated ([#344](https://github.com/rtk-ai/rtk/issues/344)) ([#350](https://github.com/rtk-ai/rtk/issues/350)) ([3141fec](https://github.com/rtk-ai/rtk/commit/3141fecf958af5ae98c232543b913f3ca388254f))


### Bug Fixes

* bugs [#196](https://github.com/rtk-ai/rtk/issues/196) [#344](https://github.com/rtk-ai/rtk/issues/344) [#345](https://github.com/rtk-ai/rtk/issues/345) [#346](https://github.com/rtk-ai/rtk/issues/346) [#347](https://github.com/rtk-ai/rtk/issues/347) — gh --json, hook check, RTK_DISABLED, 2&gt;&1, json TOML ([8953af0](https://github.com/rtk-ai/rtk/commit/8953af0fc06759b37f16743ef383af0a52af2bed))
* RTK_DISABLED ignored, 2&gt;&1 broken, json TOML error ([#345](https://github.com/rtk-ai/rtk/issues/345), [#346](https://github.com/rtk-ai/rtk/issues/346), [#347](https://github.com/rtk-ai/rtk/issues/347)) ([6c13d23](https://github.com/rtk-ai/rtk/commit/6c13d234364d314f53b6698c282a621019635fd6))
* skip rewrite for gh --json/--jq/--template ([#196](https://github.com/rtk-ai/rtk/issues/196)) ([079ee9a](https://github.com/rtk-ai/rtk/commit/079ee9a4ea868ecf4e7beffcbc681ca1ba8b165c))

## [0.26.0](https://github.com/rtk-ai/rtk/compare/v0.25.0...v0.26.0) (2026-03-05)


### Features

* add Claude Code skills for PR and issue triage ([#343](https://github.com/rtk-ai/rtk/issues/343)) ([6ad6ffe](https://github.com/rtk-ai/rtk/commit/6ad6ffeccee9b622013f8e1357b6ca4c94aacb59))
* anonymous telemetry ping (1/day, opt-out) ([#334](https://github.com/rtk-ai/rtk/issues/334)) ([baff6a2](https://github.com/rtk-ai/rtk/commit/baff6a2334b155c0d68f38dba85bd8d6fe9e20af))


### Bug Fixes

* curl JSON size guard ([#297](https://github.com/rtk-ai/rtk/issues/297)) + exclude_commands config ([#243](https://github.com/rtk-ai/rtk/issues/243)) ([#342](https://github.com/rtk-ai/rtk/issues/342)) ([a8d6106](https://github.com/rtk-ai/rtk/commit/a8d6106f736e049013ecb77f0f413167266dd40e))

## [Unreleased]

### Features

* **toml-dsl:** declarative TOML filter engine — add command filters without writing Rust ([#299](https://github.com/rtk-ai/rtk/issues/299))
  * 8 primitives: `strip_ansi`, `replace`, `match_output`, `strip/keep_lines_matching`, `truncate_lines_at`, `head/tail_lines`, `max_lines`, `on_empty`
  * lookup chain: `.rtk/filters.toml` (project-local) → `~/.config/rtk/filters.toml` (user-global) → built-in filters
  * `RTK_NO_TOML=1` bypass, `RTK_TOML_DEBUG=1` debug mode
  * shadow warning when a TOML filter's match_command overlaps a Rust-handled command
  * `rtk init` generates commented filter templates at both project and global level
  * `rtk verify` command with `--require-all` for inline test validation
  * 18 built-in filters: `tofu-plan/init/validate/fmt` ([#240](https://github.com/rtk-ai/rtk/issues/240)), `du` ([#284](https://github.com/rtk-ai/rtk/issues/284)), `fail2ban-client` ([#281](https://github.com/rtk-ai/rtk/issues/281)), `iptables` ([#282](https://github.com/rtk-ai/rtk/issues/282)), `mix-format/compile` ([#310](https://github.com/rtk-ai/rtk/issues/310)), `shopify-theme` ([#280](https://github.com/rtk-ai/rtk/issues/280)), `pio-run` ([#231](https://github.com/rtk-ai/rtk/issues/231)), `mvn-build` ([#338](https://github.com/rtk-ai/rtk/issues/338)), `pre-commit`, `helm`, `gcloud`, `ansible-playbook`
* **hooks:** `exclude_commands` config — exclude specific commands from auto-rewrite ([#243](https://github.com/rtk-ai/rtk/issues/243))

### Bug Fixes

* **cargo clippy:** include actionable error details in compact output instead of summary-only counts ([#602](https://github.com/rtk-ai/rtk/issues/602))
* **curl:** skip JSON schema replacement when schema is larger than original payload ([#297](https://github.com/rtk-ai/rtk/issues/297))
* **init:** `rtk init -g --uninstall` now removes `<!-- rtk-instructions -->` block from CLAUDE.md ([#384](https://github.com/rtk-ai/rtk/issues/384))
* **toml-dsl:** fix regex overmatch on `tofu-plan/init/validate/fmt` and `mix-format/compile` — add `(\s|$)` word boundary to prevent matching subcommands (e.g. `tofu planet`, `mix formats`) ([#349](https://github.com/rtk-ai/rtk/issues/349))
* **toml-dsl:** remove 3 dead built-in filters (`docker-inspect`, `docker-compose-ps`, `pnpm-build`) — Clap routes these commands before `run_fallback`, so the TOML filters never fire ([#351](https://github.com/rtk-ai/rtk/issues/351))
* **toml-dsl:** `uv-sync` — remove `Resolved` short-circuit; it fires before the package list is printed, hiding installed packages ([#386](https://github.com/rtk-ai/rtk/issues/386))
* **toml-dsl:** `dotnet-build` — short-circuit only when both warning and error counts are zero; builds with warnings now pass through ([#386](https://github.com/rtk-ai/rtk/issues/386))
* **toml-dsl:** `poetry-install` — support Poetry 2.x bullet syntax (`•`) and `No changes.` up-to-date message ([#386](https://github.com/rtk-ai/rtk/issues/386))
* **toml-dsl:** `ping` — add Windows format support (`Pinging` header, `Reply from` per-packet lines) ([#386](https://github.com/rtk-ai/rtk/issues/386))

## [0.25.0](https://github.com/rtk-ai/rtk/compare/v0.24.0...v0.25.0) (2026-03-05)


### Features

* `rtk rewrite` — single source of truth for LLM hook rewrites ([#241](https://github.com/rtk-ai/rtk/issues/241)) ([f447a3d](https://github.com/rtk-ai/rtk/commit/f447a3d5b136dd5b1df3d5cc4969e29a68ba3f89))


### Bug Fixes

* **find:** accept native find flags (-name, -type, etc.) ([#211](https://github.com/rtk-ai/rtk/issues/211)) ([7ac5bc4](https://github.com/rtk-ai/rtk/commit/7ac5bc4bd3942841cc1abb53399025b4fcae10c9))

## [Unreleased]

### ⚠️ Migration Required

**Hook must be updated after upgrading** (`rtk init --global`).

The Claude Code hook is now a thin delegator: all rewrite logic lives in the
`rtk rewrite` command (single source of truth). The old hook embedded the full
if-else mapping inline — it still works after upgrading, but won't pick up new
commands automatically.

**Upgrade path:**
```bash
cargo install rtk          # upgrade binary
rtk init --global          # replace old hook with thin delegator
```

Running `rtk init` without `--global` updates the project-level hook only.
Users who skip this step keep the old hook working as before — no immediate
breakage, but future rule additions won't take effect until they migrate.

### Features

* **rewrite**: add `rtk rewrite` command — single source of truth for hook rewrites ([#241](https://github.com/rtk-ai/rtk/pull/241))
  - New `src/discover/registry.rs` handles all command → RTK mapping
  - Hook reduced to ~50 lines (thin delegator), no duplicate logic
  - New commands automatically available in hook without hook file changes
  - Supports compound commands (`&&`, `||`, `;`, `|`, `&`) and env prefixes
* **discover**: extract rules/patterns into `src/discover/rules.rs` — adding a command now means editing one file only
* **fix**: add `aws` and `psql` to rewrite registry (were missing despite modules existing since 0.24.0)

### Tests

* +48 regression tests covering all command categories: aws, psql, Python, Go, JS/TS,
  compound operators, sudo/env prefixes, registry invariants (607 total, was 559)
* +5 tests for uninstall `--claude-md` artifact cleanup (614 total)

## [0.24.0](https://github.com/rtk-ai/rtk/compare/v0.23.0...v0.24.0) (2026-03-04)


### Features

* add AWS CLI and psql modules with token-optimized output ([#216](https://github.com/rtk-ai/rtk/issues/216)) ([b934466](https://github.com/rtk-ai/rtk/commit/b934466364c131de2656eefabe933965f8424e18))
* passthrough fallback when Clap parse fails + review fixes ([#200](https://github.com/rtk-ai/rtk/issues/200)) ([772b501](https://github.com/rtk-ai/rtk/commit/772b5012ede833c3f156816f212d469560449a30))
* **security:** add SHA-256 hook integrity verification ([f2caca3](https://github.com/rtk-ai/rtk/commit/f2caca3abc330fb45a466af6a837ed79c3b00b40))


### Bug Fixes

* **git:** propagate exit codes in push/pull/fetch/stash/worktree ([#234](https://github.com/rtk-ai/rtk/issues/234)) ([5cfaecc](https://github.com/rtk-ai/rtk/commit/5cfaeccaba2fc6e1fe5284f57b7af7ec7c0a224d))
* **playwright:** fix JSON parser to match real Playwright output format ([#193](https://github.com/rtk-ai/rtk/issues/193)) ([4eb6cf4](https://github.com/rtk-ai/rtk/commit/4eb6cf4b1a2333cb710970e40a96f1004d4ab0fa))
* support additional git global options (--no-pager, --no-optional-locks, --bare, --literal-pathspecs) ([68ca712](https://github.com/rtk-ai/rtk/commit/68ca7126d45609a41dbff95e2770d58a11ebc0a3))
* support git global options (-C, -c, --git-dir, --work-tree, --no-pager, --no-optional-locks, --bare, --literal-pathspecs) ([a6ccefe](https://github.com/rtk-ai/rtk/commit/a6ccefe8e71372b61e6e556f0d36a944d1bcbd70))
* support git global options (-C, -c, --git-dir, --work-tree) ([982084e](https://github.com/rtk-ai/rtk/commit/982084ee34c17d2fe89ff9f4839374bf0caa2d19))
* update version refs to 0.23.0, module count to 51, fmt upstream files ([eed0188](https://github.com/rtk-ai/rtk/commit/eed018814b141ada8140f350adc26d9f104cf368))

## [0.23.0](https://github.com/rtk-ai/rtk/compare/v0.22.2...v0.23.0) (2026-02-28)


### Features

* add mypy command with grouped error output ([#109](https://github.com/rtk-ai/rtk/issues/109)) ([e8ef341](https://github.com/rtk-ai/rtk/commit/e8ef3418537247043808dc3c88bfd189b717a0a1))
* **gain:** add per-project token savings with -p flag ([#128](https://github.com/rtk-ai/rtk/issues/128)) ([2b550ee](https://github.com/rtk-ai/rtk/commit/2b550eebd6219a4844488d8fde1842ba3c6dec25))


### Bug Fixes

* eliminate duplicate output when grep-ing function names from git show ([#248](https://github.com/rtk-ai/rtk/issues/248)) ([a6f65f1](https://github.com/rtk-ai/rtk/commit/a6f65f11da71936d148a2562216ab45b4c4b04a0))
* filter docker compose hook rewrites to supported subcommands ([#245](https://github.com/rtk-ai/rtk/issues/245)) ([dbbf980](https://github.com/rtk-ai/rtk/commit/dbbf980f3ba9a51d0f7eb703e7b3c52fde2b784f)), closes [#244](https://github.com/rtk-ai/rtk/issues/244)
* **registry:** "fi" in IGNORED_PREFIXES shadows find commands ([#246](https://github.com/rtk-ai/rtk/issues/246)) ([48965c8](https://github.com/rtk-ai/rtk/commit/48965c85d2dd274bbdcf27b11850ccd38909e6f4))
* remove personal preferences from project CLAUDE.md ([3a8044e](https://github.com/rtk-ai/rtk/commit/3a8044ef6991b2208d904b7401975fcfcb165cdb))
* remove personal preferences from project CLAUDE.md ([d362ad0](https://github.com/rtk-ai/rtk/commit/d362ad0e4968cfc6aa93f9ef163512a692ca5d1b))
* remove remaining personal project reference from CLAUDE.md ([5b59700](https://github.com/rtk-ai/rtk/commit/5b597002dcd99029cb9c0da9b6d38b44021bdb3a))
* remove remaining personal project reference from CLAUDE.md ([dc09265](https://github.com/rtk-ai/rtk/commit/dc092655fb84a7c19a477e731eed87df5ad0b89f))
* surface build failures in go test summary ([#274](https://github.com/rtk-ai/rtk/issues/274)) ([b405e48](https://github.com/rtk-ai/rtk/commit/b405e48ca6c4be3ba702a5d9092fa4da4dff51dc))

## [0.22.2](https://github.com/rtk-ai/rtk/compare/v0.22.1...v0.22.2) (2026-02-20)


### Bug Fixes

* **grep:** accept -n flag for grep/rg compatibility ([7d561cc](https://github.com/rtk-ai/rtk/commit/7d561cca51e4e177d353e6514a618e5bb09eebc6))
* **playwright:** fix JSON parser and binary resolution ([#215](https://github.com/rtk-ai/rtk/issues/215)) ([461856c](https://github.com/rtk-ai/rtk/commit/461856c8fd78cce8e2d875ae878111d7cb3610cd))
* propagate rg exit code in rtk grep for CLI parity ([#227](https://github.com/rtk-ai/rtk/issues/227)) ([f1be885](https://github.com/rtk-ai/rtk/commit/f1be88565e602d3b6777f629d417e957a62daae2)), closes [#162](https://github.com/rtk-ai/rtk/issues/162)

## [0.22.1](https://github.com/rtk-ai/rtk/compare/v0.22.0...v0.22.1) (2026-02-19)


### Bug Fixes

* git branch creation silently swallowed by list mode ([#194](https://github.com/rtk-ai/rtk/issues/194)) ([88dc752](https://github.com/rtk-ai/rtk/commit/88dc752220dc79dfa09b871065b28ae6ef907231))
* **git:** support multiple -m flags in git commit ([292225f](https://github.com/rtk-ai/rtk/commit/292225f2dd09bfc5274cc8b4ed92d1a519929629))
* **git:** support multiple -m flags in git commit ([c18553a](https://github.com/rtk-ai/rtk/commit/c18553a55c1192610525a5341a183da46c59d50c))
* **grep:** translate BRE \| alternation and strip -r flag for rg ([#206](https://github.com/rtk-ai/rtk/issues/206)) ([70d1b04](https://github.com/rtk-ai/rtk/commit/70d1b04093a3dfcc99991502f1530cbb13bae872))
* propagate linter exit code in rtk lint ([#207](https://github.com/rtk-ai/rtk/issues/207)) ([8e826fc](https://github.com/rtk-ai/rtk/commit/8e826fc89fe7350df82ee2b1bae8104da609f2b2)), closes [#185](https://github.com/rtk-ai/rtk/issues/185)
* smart markdown body filter for gh issue/pr view ([#188](https://github.com/rtk-ai/rtk/issues/188)) ([#214](https://github.com/rtk-ai/rtk/issues/214)) ([4208015](https://github.com/rtk-ai/rtk/commit/4208015cce757654c150f3d71ddd004d22b4dd25))

## [0.22.0](https://github.com/rtk-ai/rtk/compare/v0.21.1...v0.22.0) (2026-02-18)


### Features

* add `rtk wc` command for compact word/line/byte counts ([#175](https://github.com/rtk-ai/rtk/issues/175)) ([393fa5b](https://github.com/rtk-ai/rtk/commit/393fa5ba2bda0eb1f8655a34084ea4c1e08070ae))

## [0.21.1](https://github.com/rtk-ai/rtk/compare/v0.21.0...v0.21.1) (2026-02-17)


### Bug Fixes

* gh run view drops --log-failed, --log, --json flags ([#159](https://github.com/rtk-ai/rtk/issues/159)) ([d196c2d](https://github.com/rtk-ai/rtk/commit/d196c2d2df9b7a807e02ace557a4eea45cfee77d))

## [0.21.0](https://github.com/rtk-ai/rtk/compare/v0.20.1...v0.21.0) (2026-02-17)


### Features

* **docker:** add docker compose support ([#110](https://github.com/rtk-ai/rtk/issues/110)) ([510c491](https://github.com/rtk-ai/rtk/commit/510c491238731b71b58923a0f20443ade6df5ae7))

## [0.20.1](https://github.com/rtk-ai/rtk/compare/v0.20.0...v0.20.1) (2026-02-17)


### Bug Fixes

* install to ~/.local/bin instead of /usr/local/bin (closes [#155](https://github.com/rtk-ai/rtk/issues/155)) ([#161](https://github.com/rtk-ai/rtk/issues/161)) ([0b34772](https://github.com/rtk-ai/rtk/commit/0b34772a679f3c6b5dd9609af2f6eec6d79e4a64))

## [0.20.0](https://github.com/rtk-ai/rtk/compare/v0.19.0...v0.20.0) (2026-02-16)


### Features

* add hook audit mode for verifiable rewrite metrics ([#151](https://github.com/rtk-ai/rtk/issues/151)) ([70c3786](https://github.com/rtk-ai/rtk/commit/70c37867e7282ee0ccf200022ecef8c6e4ab52f4))

## [0.19.0](https://github.com/rtk-ai/rtk/compare/v0.18.1...v0.19.0) (2026-02-16)


### Features

* tee raw output to file for LLM re-read without re-run ([#134](https://github.com/rtk-ai/rtk/issues/134)) ([a08a62b](https://github.com/rtk-ai/rtk/commit/a08a62b4e3b3c6a2ad933978b1143dcfc45cf891))

## [0.18.1](https://github.com/rtk-ai/rtk/compare/v0.18.0...v0.18.1) (2026-02-15)


### Bug Fixes

* update ARCHITECTURE.md version to 0.18.0 ([398cb08](https://github.com/rtk-ai/rtk/commit/398cb08125410a4de11162720cf3499d3c76f12d))
* update version references to 0.16.0 in README.md and CLAUDE.md ([ec54833](https://github.com/rtk-ai/rtk/commit/ec54833621c8ca666735e1a08ed5583624b250c1))
* update version references to 0.18.0 in docs ([c73ed47](https://github.com/rtk-ai/rtk/commit/c73ed470a79ab9e4771d2ad65394859e672b4123))

## [0.18.0](https://github.com/rtk-ai/rtk/compare/v0.17.0...v0.18.0) (2026-02-15)


### Features

* **gain:** colored dashboard with efficiency meter and impact bars ([#129](https://github.com/rtk-ai/rtk/issues/129)) ([606b86e](https://github.com/rtk-ai/rtk/commit/606b86ed43902dc894e6f1711f6fe7debedc2530))

## [0.17.0](https://github.com/rtk-ai/rtk/compare/v0.16.0...v0.17.0) (2026-02-15)


### Features

* **cargo:** add cargo nextest support with failures-only output ([#107](https://github.com/rtk-ai/rtk/issues/107)) ([68fd570](https://github.com/rtk-ai/rtk/commit/68fd570f2b7d5aaae7b37b07eb24eae21542595e))
* **hook:** handle global options before subcommands ([#99](https://github.com/rtk-ai/rtk/issues/99)) ([7401f10](https://github.com/rtk-ai/rtk/commit/7401f1099f3ef14598f11947262756e3f19fce8f))

## [0.16.0](https://github.com/rtk-ai/rtk/compare/v0.15.4...v0.16.0) (2026-02-14)


### Features

* **python:** add lint dispatcher + universal format command ([#100](https://github.com/rtk-ai/rtk/issues/100)) ([4cae6b6](https://github.com/rtk-ai/rtk/commit/4cae6b6c9a4fbc91c56a99f640d217478b92e6d9))

## [0.15.4](https://github.com/rtk-ai/rtk/compare/v0.15.3...v0.15.4) (2026-02-14)


### Bug Fixes

* **git:** fix for issue [#82](https://github.com/rtk-ai/rtk/issues/82) ([04e6bb0](https://github.com/rtk-ai/rtk/commit/04e6bb032ccd67b51fb69e326e27eff66c934043))
* **git:** Returns "Not a git repository" when git status is executed in a non-repo folder [#82](https://github.com/rtk-ai/rtk/issues/82) ([d4cb2c0](https://github.com/rtk-ai/rtk/commit/d4cb2c08100d04755fa776ec8000c0b9673e4370))

## [0.15.3](https://github.com/rtk-ai/rtk/compare/v0.15.2...v0.15.3) (2026-02-13)


### Bug Fixes

* prevent UTF-8 panics on multi-byte characters ([#93](https://github.com/rtk-ai/rtk/issues/93)) ([155e264](https://github.com/rtk-ai/rtk/commit/155e26423d1fe2acbaed3dc1aab8c365324d53e0))

## [0.15.2](https://github.com/rtk-ai/rtk/compare/v0.15.1...v0.15.2) (2026-02-13)


### Bug Fixes

* **hook:** use POSIX character classes for cross-platform grep compatibility ([#98](https://github.com/rtk-ai/rtk/issues/98)) ([4aafc83](https://github.com/rtk-ai/rtk/commit/4aafc832d4bdd438609358e2737a96bee4bb2467))

## [0.15.1](https://github.com/rtk-ai/rtk/compare/v0.15.0...v0.15.1) (2026-02-12)


### Bug Fixes

* improve CI reliability and hook coverage ([#95](https://github.com/rtk-ai/rtk/issues/95)) ([ac80bfa](https://github.com/rtk-ai/rtk/commit/ac80bfa88f91dfaf562cdd786ecd3048c554e4f7))
* **vitest:** robust JSON extraction for pnpm/dotenv prefixes ([#92](https://github.com/rtk-ai/rtk/issues/92)) ([e5adba8](https://github.com/rtk-ai/rtk/commit/e5adba8b214a6609cf1a2cda05f21bcf2a1adb94))

## [0.15.0](https://github.com/rtk-ai/rtk/compare/v0.14.0...v0.15.0) (2026-02-12)


### Features

* add Python and Go support ([#88](https://github.com/rtk-ai/rtk/issues/88)) ([a005bb1](https://github.com/rtk-ai/rtk/commit/a005bb15c030e16b7b87062317bddf50e12c6f32))
* **cargo:** aggregate test output into single line ([#83](https://github.com/rtk-ai/rtk/issues/83)) ([#85](https://github.com/rtk-ai/rtk/issues/85)) ([06b1049](https://github.com/rtk-ai/rtk/commit/06b10491f926f9eca4323c80d00530a1598ec649))
* make install-local.sh self-contained ([#89](https://github.com/rtk-ai/rtk/issues/89)) ([b82ad16](https://github.com/rtk-ai/rtk/commit/b82ad168533881757f45e28826cb0c4bd4cc6f97))

## [0.14.0](https://github.com/rtk-ai/rtk/compare/v0.13.1...v0.14.0) (2026-02-12)


### Features

* **ci:** automate Homebrew formula update on release ([#80](https://github.com/rtk-ai/rtk/issues/80)) ([a0d2184](https://github.com/rtk-ai/rtk/commit/a0d2184bfef4d0a05225df5a83eedba3c35865b3))


### Bug Fixes

* add website URL (rtk-ai.app) across project metadata ([#81](https://github.com/rtk-ai/rtk/issues/81)) ([c84fa3c](https://github.com/rtk-ai/rtk/commit/c84fa3c060c7acccaedb617852938c894f30f81e))
* update stale repo URLs from pszymkowiak/rtk to rtk-ai/rtk ([#78](https://github.com/rtk-ai/rtk/issues/78)) ([55d010a](https://github.com/rtk-ai/rtk/commit/55d010ad5eced14f525e659f9f35d051644a1246))

## [0.13.1](https://github.com/rtk-ai/rtk/compare/v0.13.0...v0.13.1) (2026-02-12)


### Bug Fixes

* **ci:** fix release artifacts not uploading ([#73](https://github.com/rtk-ai/rtk/issues/73)) ([bb20b1e](https://github.com/rtk-ai/rtk/commit/bb20b1e9e1619e0d824eb0e0b87109f30bf4f513))
* **ci:** fix release workflow not uploading artifacts to GitHub releases ([bd76b36](https://github.com/rtk-ai/rtk/commit/bd76b361908d10cce508aff6ac443340dcfbdd76))

## [0.13.0](https://github.com/rtk-ai/rtk/compare/v0.12.0...v0.13.0) (2026-02-12)


### Features

* **sqlite:** add custom sqlite db location ([6e181ae](https://github.com/rtk-ai/rtk/commit/6e181aec087edb50625e08b72fe7abdadbb6c72b))
* **sqlite:** add custom sqlite db location ([93364b5](https://github.com/rtk-ai/rtk/commit/93364b5457619201c656fc2423763fea77633f15))

## [0.12.0](https://github.com/rtk-ai/rtk/compare/v0.11.0...v0.12.0) (2026-02-09)


### Features

* **cargo:** add `cargo install` filtering with 80-90% token reduction ([645a773](https://github.com/rtk-ai/rtk/commit/645a773a65bb57dc2635aa405a6e2b87534491e3)), closes [#69](https://github.com/rtk-ai/rtk/issues/69)
* **cargo:** add cargo install filtering ([447002f](https://github.com/rtk-ai/rtk/commit/447002f8ba3bbd2b398f85db19b50982df817a02))

## [0.11.0](https://github.com/rtk-ai/rtk/compare/v0.10.0...v0.11.0) (2026-02-07)


### Features

* **init:** auto-patch settings.json for frictionless hook installation ([2db7197](https://github.com/rtk-ai/rtk/commit/2db7197e020857c02857c8ef836279c3fd660baf))

## [Unreleased]

### Added
- **settings.json auto-patch** for frictionless hook installation
  - Default `rtk init -g` now prompts to patch settings.json [y/N]
  - `--auto-patch`: Patch immediately without prompting (CI/CD workflows)
  - `--no-patch`: Skip patching, print manual instructions instead
  - Automatic backup: creates `settings.json.bak` before modification
  - Idempotent: detects existing hook, skips modification if present
  - `rtk init --show` now displays settings.json status
- **Uninstall command** for complete RTK removal
  - `rtk init -g --uninstall` removes hook, RTK.md, CLAUDE.md reference, and settings.json entry
  - Restores clean state for fresh installation or testing
- **Improved error handling** with detailed context messages
  - All error messages now include file paths and actionable hints
  - UTF-8 validation for hook paths
  - Disk space hints on write failures

### Changed
- Refactored `insert_hook_entry()` to use idiomatic Rust `entry()` API
- Simplified `hook_already_present()` logic with iterator chains
- Improved atomic write error messages for better debugging
## [0.10.0](https://github.com/rtk-ai/rtk/compare/v0.9.4...v0.10.0) (2026-02-07)


### Features

* Hook-first installation with 99.5% token reduction ([e7f80ad](https://github.com/rtk-ai/rtk/commit/e7f80ad29481393d16d19f55b3c2171a4b8b7915))
* **init:** refactor to hook-first with slim RTK.md ([9620f66](https://github.com/rtk-ai/rtk/commit/9620f66cd64c299426958d4d3d65bd8d1a9bc92d))

## [0.9.4](https://github.com/rtk-ai/rtk/compare/v0.9.3...v0.9.4) (2026-02-06)


### Bug Fixes

* **discover:** add cargo check support, wire RtkStatus::Passthrough, enhance rtk init ([d5f8a94](https://github.com/rtk-ai/rtk/commit/d5f8a9460421821861a32eedefc0800fb7720912))

## [0.9.3](https://github.com/rtk-ai/rtk/compare/v0.9.2...v0.9.3) (2026-02-06)


### Bug Fixes

* P0 crashes + cargo check + dedup utilities + discover status ([05078ff](https://github.com/rtk-ai/rtk/commit/05078ff2dab0c8745b9fb44b1d462c0d32ae8d77))
* P0 crashes + cargo check + dedup utilities + discover status ([60d2d25](https://github.com/rtk-ai/rtk/commit/60d2d252efbedaebae750b3122385b2377ab01eb))

## [0.9.2](https://github.com/rtk-ai/rtk/compare/v0.9.1...v0.9.2) (2026-02-05)


### Bug Fixes

* **git:** accept native git flags in add command (including -A) ([2ade8fe](https://github.com/rtk-ai/rtk/commit/2ade8fe030d8b1bc2fa294aa710ed1f5f877136f))
* **git:** accept native git flags in add command (including -A) ([40e7ead](https://github.com/rtk-ai/rtk/commit/40e7eadbaf0b89a54b63bea73014eac7cf9afb05))

## [0.9.1](https://github.com/rtk-ai/rtk/compare/v0.9.0...v0.9.1) (2026-02-04)


### Bug Fixes

* **tsc:** show every TypeScript error instead of collapsing by code ([3df8ce5](https://github.com/rtk-ai/rtk/commit/3df8ce552585d8d0a36f9c938d381ac0bc07b220))
* **tsc:** show every TypeScript error instead of collapsing by code ([67e8de8](https://github.com/rtk-ai/rtk/commit/67e8de8732363d111583e5b514d05e092355b97e))

## [0.9.0](https://github.com/rtk-ai/rtk/compare/v0.8.1...v0.9.0) (2026-02-03)


### Features

* add rtk tree + fix rtk ls + audit phase 1-2 ([278cc57](https://github.com/rtk-ai/rtk/commit/278cc5700bc39770841d157f9c53161f8d62df1e))
* audit phase 3 + tracking validation + rtk learn ([7975624](https://github.com/rtk-ai/rtk/commit/7975624d0a83c44dfeb073e17fd07dbc62dc8329))
* **git:** add fallback passthrough for unsupported subcommands ([32bbd02](https://github.com/rtk-ai/rtk/commit/32bbd025345872e46f67e8c999ecc6f71891856b))
* **grep:** add extra args passthrough (-i, -A/-B/-C, etc.) ([a240d1a](https://github.com/rtk-ai/rtk/commit/a240d1a1ee0d94c178d0c54b411eded6c7839599))
* **pnpm:** add fallback passthrough for unsupported subcommands ([614ff5c](https://github.com/rtk-ai/rtk/commit/614ff5c13f526f537231aaa9fa098763822b4ee0))
* **read:** add stdin support via "-" path ([060c38b](https://github.com/rtk-ai/rtk/commit/060c38b3c1ab29070c16c584ea29da3d5ca28f3d))
* rtk tree + fix rtk ls + full audit (phase 1-2-3) ([cb83da1](https://github.com/rtk-ai/rtk/commit/cb83da104f7beba3035225858d7f6eb2979d950c))


### Bug Fixes

* **docs:** escape HTML tags in rustdoc comments ([b13d92c](https://github.com/rtk-ai/rtk/commit/b13d92c9ea83e28e97847e0a6da696053364bbfc))
* **find:** rewrite with ignore crate + fix json stdin + benchmark pipeline ([fcc1462](https://github.com/rtk-ai/rtk/commit/fcc14624f89a7aa9742de4e7bc7b126d6d030871))
* **ls:** compact output (-72% tokens) + fix discover panic ([ea7cdb7](https://github.com/rtk-ai/rtk/commit/ea7cdb7a3b622f62e0a085144a637a22108ffdb7))

## [0.8.1](https://github.com/rtk-ai/rtk/compare/v0.8.0...v0.8.1) (2026-02-02)


### Bug Fixes

* allow git status to accept native flags ([a7ea143](https://github.com/rtk-ai/rtk/commit/a7ea1439fb99a9bd02292068625bed6237f6be0c))
* allow git status to accept native flags ([a27bce8](https://github.com/rtk-ai/rtk/commit/a27bce82f09701cb9df2ed958f682ab5ac8f954e))

## [0.8.0](https://github.com/rtk-ai/rtk/compare/v0.7.1...v0.8.0) (2026-02-02)


### Features

* add comprehensive security review workflow for PRs ([1ca6e81](https://github.com/rtk-ai/rtk/commit/1ca6e81bdf16a7eab503d52b342846c3519d89ff))
* add comprehensive security review workflow for PRs ([66101eb](https://github.com/rtk-ai/rtk/commit/66101ebb65076359a1530d8f19e11a17c268bce2))

## [0.7.1](https://github.com/pszymkowiak/rtk/compare/v0.7.0...v0.7.1) (2026-02-02)


### Features

* **execution time tracking**: Add command execution time metrics to `rtk gain` analytics
  - Total execution time and average time per command displayed in summary
  - Time column in "By Command" breakdown showing average execution duration
  - Daily breakdown (`--daily`) includes time metrics per day
  - JSON export includes `total_time_ms` and `avg_time_ms` fields
  - CSV export includes execution time columns
  - Backward compatible: historical data shows 0ms (pre-tracking)
  - Negligible overhead: <0.1ms per command
  - New SQLite column: `exec_time_ms` in commands table
* **parser infrastructure**: Three-tier fallback system for robust output parsing
  - Tier 1: Full JSON parsing with complete structured data
  - Tier 2: Degraded parsing with regex fallback and warnings
  - Tier 3: Passthrough with truncated raw output and error markers
  - Guarantees RTK never returns false data silently
* **migrate commands to OutputParser**: vitest, playwright, pnpm now use robust parsing
  - JSON parsing with safe fallbacks for all modern JS tooling
  - Improved error handling and debugging visibility
* **local LLM analysis**: Add economics analysis and comprehensive test scripts
  - `scripts/rtk-economics.sh` for token savings ROI analysis
  - `scripts/test-all.sh` with 69 assertions covering all commands
  - `scripts/test-aristote.sh` for T3 Stack project validation


### Bug Fixes

* convert rtk ls from reimplementation to native proxy for better reliability
* trigger release build after release-please creates tag


### Documentation

* add execution time tracking test guide (TEST_EXEC_TIME.md)
* comprehensive parser infrastructure documentation (src/parser/README.md)

## [0.7.0](https://github.com/pszymkowiak/rtk/compare/v0.6.0...v0.7.0) (2026-02-01)


### Features

* add discover command, auto-rewrite hook, and git show support ([ff1c759](https://github.com/pszymkowiak/rtk/commit/ff1c7598c240ca69ab51f507fe45d99d339152a0))
* discover command, auto-rewrite hook, git show ([c9c64cf](https://github.com/pszymkowiak/rtk/commit/c9c64cfd30e2c867ce1df4be508415635d20132d))


### Bug Fixes

* forward args in rtk git push/pull to support -u, remote, branch ([4bb0130](https://github.com/pszymkowiak/rtk/commit/4bb0130695ad2f5d91123afac2e3303e510b240c))

## [0.6.0](https://github.com/pszymkowiak/rtk/compare/v0.5.2...v0.6.0) (2026-02-01)


### Features

* cargo build/test/clippy with compact output ([bfd5646](https://github.com/pszymkowiak/rtk/commit/bfd5646f4eac32b46dbec05f923352a3e50c19ef))
* curl with auto-JSON detection ([314accb](https://github.com/pszymkowiak/rtk/commit/314accbfd9ac82cc050155c6c47dfb76acab14ce))
* gh pr create/merge/diff/comment/edit + gh api ([517a93d](https://github.com/pszymkowiak/rtk/commit/517a93d0e4497414efe7486410c72afdad5f8a26))
* git branch, fetch, stash, worktree commands ([bc31da8](https://github.com/pszymkowiak/rtk/commit/bc31da8ad9d9e91eee8af8020e5bd7008da95dd2))
* npm/npx routing, pnpm build/typecheck, --skip-env flag ([49b3cf2](https://github.com/pszymkowiak/rtk/commit/49b3cf293d856ff3001c46cff8fee9de9ef501c5))
* shared infrastructure for new commands ([6c60888](https://github.com/pszymkowiak/rtk/commit/6c608880e9ecbb2b3569f875e7fad37d1184d751))
* shared infrastructure for new commands ([9dbc117](https://github.com/pszymkowiak/rtk/commit/9dbc1178e7f7fab8a0695b624ed3744ab1a8bf02))

## [0.5.2](https://github.com/pszymkowiak/rtk/compare/v0.5.1...v0.5.2) (2026-01-30)


### Bug Fixes

* release pipeline trigger and version-agnostic package URLs ([108d0b5](https://github.com/pszymkowiak/rtk/commit/108d0b5ea316ab33c6998fb57b2caf8c65ebe3ef))
* release pipeline trigger and version-agnostic package URLs ([264539c](https://github.com/pszymkowiak/rtk/commit/264539cf20a29de0d9a1a39029c04cb8eb1b8f10))

## [0.5.1](https://github.com/pszymkowiak/rtk/compare/v0.5.0...v0.5.1) (2026-01-30)


### Bug Fixes

* 3 issues (latest tag, ccusage fallback, versioning) ([d773ec3](https://github.com/pszymkowiak/rtk/commit/d773ec3ea515441e6c62bbac829f45660cfaccde))
* patrick's 3 issues (latest tag, ccusage fallback, versioning) ([9e322e2](https://github.com/pszymkowiak/rtk/commit/9e322e2aee9f7239cf04ce1bf9971920035ac4bb))

## [0.5.0](https://github.com/pszymkowiak/rtk/compare/v0.4.0...v0.5.0) (2026-01-30)


### Features

* add comprehensive claude code economics analysis ([ec1cf9a](https://github.com/pszymkowiak/rtk/commit/ec1cf9a56dd52565516823f55f99a205cfc04558))
* comprehensive economics analysis and code quality improvements ([8e72e7a](https://github.com/pszymkowiak/rtk/commit/8e72e7a8b8ac7e94e9b13958d8b6b8e9bf630660))


### Bug Fixes

* comprehensive code quality improvements ([5b840cc](https://github.com/pszymkowiak/rtk/commit/5b840cca492ea32488d8c80fd50d3802a0c41c72))
* optimize HashMap merge and add safety checks ([3b847f8](https://github.com/pszymkowiak/rtk/commit/3b847f863a90b2e9a9b7eb570f700a376bce8b22))

## [0.4.0](https://github.com/pszymkowiak/rtk/compare/v0.3.1...v0.4.0) (2026-01-30)


### Features

* add comprehensive temporal audit system for token savings analytics ([76703ca](https://github.com/pszymkowiak/rtk/commit/76703ca3f5d73d3345c2ed26e4de86e6df815aff))
* Comprehensive Temporal Audit System for Token Savings Analytics ([862047e](https://github.com/pszymkowiak/rtk/commit/862047e387e95b137973983b4ebad810fe5b4431))

## [0.3.1](https://github.com/pszymkowiak/rtk/compare/v0.3.0...v0.3.1) (2026-01-29)


### Bug Fixes

* improve command robustness and flag support ([c2cd691](https://github.com/pszymkowiak/rtk/commit/c2cd691c823c8b1dd20d50d01486664f7fd7bd28))
* improve command robustness and flag support ([d7d8c65](https://github.com/pszymkowiak/rtk/commit/d7d8c65b86d44792e30ce3d0aff9d90af0dd49ed))

## [0.3.0](https://github.com/pszymkowiak/rtk/compare/v0.2.1...v0.3.0) (2026-01-29)


### Features

* add --quota flag to rtk gain with tier-based analysis ([26b314d](https://github.com/pszymkowiak/rtk/commit/26b314d45b8b0a0c5c39fb0c17001ecbde9d97aa))
* add CI/CD automation (release management and automated metrics) ([22c3017](https://github.com/pszymkowiak/rtk/commit/22c3017ed5d20e5fb6531cfd7aea5e12257e3da9))
* add GitHub CLI integration (depends on [#9](https://github.com/pszymkowiak/rtk/issues/9)) ([341c485](https://github.com/pszymkowiak/rtk/commit/341c48520792f81889543a5dc72e572976856bbb))
* add GitHub CLI integration with token optimizations ([0f7418e](https://github.com/pszymkowiak/rtk/commit/0f7418e958b23154cb9dcf52089a64013a666972))
* add modern JavaScript tooling support ([b82fa85](https://github.com/pszymkowiak/rtk/commit/b82fa85ae5fe0cc1f17d8acab8c6873f436a4d62))
* add modern JavaScript tooling support (lint, tsc, next, prettier, playwright, prisma) ([88c0174](https://github.com/pszymkowiak/rtk/commit/88c0174d32e0603f6c5dcc7f969fa8f988573ec6))
* add Modern JS Stack commands to benchmark script ([b868987](https://github.com/pszymkowiak/rtk/commit/b868987f6f48876bb2ce9a11c9cad12725401916))
* add quota analysis with multi-tier support ([64c0b03](https://github.com/pszymkowiak/rtk/commit/64c0b03d4e4e75a7051eac95be2d562797f1a48a))
* add shared utils module for JS stack commands ([0fc06f9](https://github.com/pszymkowiak/rtk/commit/0fc06f95098e00addf06fe71665638ab2beb1aac))
* CI/CD automation (versioning, benchmarks, README auto-update) ([b8bbfb8](https://github.com/pszymkowiak/rtk/commit/b8bbfb87b4dc2b664f64ee3b0231e346a2244055))


### Bug Fixes

* **ci:** correct rust-toolchain action name ([9526471](https://github.com/pszymkowiak/rtk/commit/9526471530b7d272f32aca38ace7548fd221547e))

## [Unreleased]

### Added
- `prettier` command for format checking with package manager auto-detection (pnpm/yarn/npx)
  - Shows only files needing formatting (~70% token reduction)
  - Exit code preservation for CI/CD compatibility
- `playwright` command for E2E test output filtering (~94% token reduction)
  - Shows only test failures and slow tests
  - Summary with pass/fail counts and timing
- `lint` command with ESLint/Biome support and pnpm detection
  - Groups violations by rule and file (~84% token reduction)
  - Shows top violators for quick navigation
- `tsc` command for TypeScript compiler output filtering
  - Groups errors by file and error code (~83% token reduction)
  - Shows top 10 affected files
- `next` command for Next.js build/dev output filtering (87% token reduction)
  - Extracts route count and bundle sizes
  - Highlights warnings and oversized bundles
- `prisma` command for Prisma CLI output filtering
  - Removes ASCII art and verbose logs (~88% token reduction)
  - Supports generate, migrate (dev/status/deploy), and db push
- `utils` module with common utilities (truncate, strip_ansi, execute_command)
  - Shared functionality for consistent output formatting
  - ANSI escape code stripping for clean parsing

### Changed
- Refactored duplicated code patterns into `utils.rs` module
- Improved package manager detection across all modern JS commands

## [0.2.1] - 2026-01-29

See upstream: https://github.com/pszymkowiak/rtk

## Links

- **Repository**: https://github.com/rtk-ai/rtk (maintained by pszymkowiak)
- **Issues**: https://github.com/rtk-ai/rtk/issues
