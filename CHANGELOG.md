# Changelog

## [0.5.1](https://github.com/LouisTrinczek/mealie-oauth-mcp/compare/v0.5.0...v0.5.1) (2026-12-04)


### Dependencies

* bump distroless/static-debian13 from `aafe993` to `8ce6dd8` ([#49](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/49)) ([60fc6c3](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/60fc6c3593851101b2e8acb2b25316dfdc832651))
* bump github.com/modelcontextprotocol/go-sdk from 1.8.0 to 1.9.0 ([#58](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/58)) ([ce07df6](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/ce07df6a61b518dbe7c53e0010ea8c148e4109d8))
* bump modernc.org/sqlite from 1.62.0 to 1.63.0 ([#57](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/57)) ([5990e34](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/5990e34efb6539a702f43326caf7c526a744e544))

## [0.5.0](https://github.com/LouisTrinczek/mealie-oauth-mcp/compare/v0.4.1...v0.5.0) (2026-11-22)


### Features

* support Mealie version-gated tools and weekly meal plans ([b472efc](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/b472efc5c040eb58cb05154026a19af890e7013b))


### Dependencies

* bump github.com/pressly/goose/v3 from 3.30.0 to 3.30.1 ([#45](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/45)) ([38ce247](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/38ce247205efd17ff6ee0a6b5ab97aa07ca14240))

## [0.4.1](https://github.com/LouisTrinczek/mealie-oauth-mcp/compare/v0.4.0...v0.4.1) (2026-11-14)


### Bug Fixes

* **deps:** bump distroless/static-debian13 from `25ac8f0` to `aafe993` ([#32](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/32)) ([90ba1a5](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/90ba1a5f08e4093aa14819654c425324d2924fc0))
* **deps:** bump github.com/pressly/goose/v3 from 3.29.0 to 3.30.0 ([#34](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/34)) ([3c7cac4](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3c7cac43f06912100ca1f81c1f56ee3f2b404b13))

## [0.4.0](https://github.com/LouisTrinczek/mealie-oauth-mcp/compare/v0.3.0...v0.4.0) (2026-11-14)


### Features

* **mcpserver:** tell agents to link recipe ingredients to foods and units ([95a2eef](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/95a2eefe2b8f15a38cbf237e9615f35a66a714e9))


### Bug Fixes

* **deps:** bump distroless/static-debian13 base image ([900ed64](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/900ed64fdbaddb3d2a74a206aaeb63a1e1f80998))
* **deps:** bump Go to 1.27.4 for GO-2026-6859 ([900ed64](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/900ed64fdbaddb3d2a74a206aaeb63a1e1f80998))
* **deps:** bump golang.org/x/sync from 0.24.0 to 0.25.0 ([900ed64](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/900ed64fdbaddb3d2a74a206aaeb63a1e1f80998))
* **deps:** bump modernc.org/sqlite from 1.61.0 to 1.62.0 ([900ed64](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/900ed64fdbaddb3d2a74a206aaeb63a1e1f80998))

## [0.3.0](https://github.com/LouisTrinczek/mealie-oauth-mcp/compare/v0.2.0...v0.3.0) (2026-11-01)


### Features

* **view:** leave out originalText for parsed ingredients and restore it on recipe update ([911996b](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/911996bc94be0b0dead774ca096d566ff4331db5)), closes [#12](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/12)
* **view:** reduce food, unit and organizer objects to references in the trimmed recipe view ([c55e119](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/c55e119c5001835a3c3f77aafee96c0a57d25683)), closes [#11](https://github.com/LouisTrinczek/mealie-oauth-mcp/issues/11)
* **view:** slim down the trimmed recipe view ([fd0b07e](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/fd0b07efe5f964b15a523a40b3f172006195a632))

## [0.2.0](https://github.com/LouisTrinczek/mealie-oauth-mcp/compare/v0.1.0...v0.2.0) (2026-10-31)


### Features

* add a healthcheck command and a Docker HEALTHCHECK for the image ([463e7d8](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/463e7d870ab7e6122c35105fcdf26fd1f3626400))

## 0.1.0 (2026-10-31)


### Features

* add metrics, optional tracing, backups and signed releases ([8f31acf](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/8f31acfc28a71790b0aa07b920780f7709555cae))
* **allowlist:** add fail-closed mealie_api path allowlist ([023ece1](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/023ece15551b1990ef8fb06ab784806b39f05177))
* **app:** serve metrics on METRICS_ADDR and trace requests when OTLP is configured ([bc5bcd7](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/bc5bcd745d4051eeea696af5a79953f0f7355f6b))
* **app:** warn at startup when TRUSTED_PROXIES is empty ([f45d9fa](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/f45d9fa497971ee4f60b781cb782a2620fbda5cb))
* **app:** wire MCP server with whoami, health checks and startup validation ([5a2abb9](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/5a2abb997b9aabda84e261839043848d7755b4c6))
* **config:** add env config and redacting Secret type ([9d4539e](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/9d4539e2fca7bf8d87e50fe675e7c8e7c0ad733d))
* **config:** add METRICS_ADDR and OTEL_EXPORTER_OTLP_ENDPOINT ([802689c](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/802689cdfd375f0b9f888035906e7312b975a64e))
* contributor experience with a dev environment, contributing guide and architecture docs ([d7b982c](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/d7b982cd91ae10e7e5280a8116b3bdd53cd54544))
* **dev:** add make dev-up with a working local login ([621d388](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/621d38899d094eb542ea18f294e0ef3c2e46a487))
* **mcpserver:** add action tool toolkit and account_read ([71d2e24](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/71d2e2402ffad5010def031b5ae78bc5e65177fd))
* **mcpserver:** add comment, rating and favorite tools ([b7b35cf](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/b7b35cfec08e70e2aaa5e93db64c29ff42b4c389))
* **mcpserver:** add food, unit, label and parser tools ([d88cc15](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/d88cc15d3b69b2e66bdbf42012bd26992a4f600f))
* **mcpserver:** add meal plan tools ([2a6954a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/2a6954adb92dc1b0f2d52156b1be2836c4b08587))
* **mcpserver:** add mealie_api escape hatch ([dfb7264](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/dfb7264949537e1f5df4a36aeaf6b5d1a15efeed))
* **mcpserver:** add organizer tools ([aedbd34](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/aedbd34d4581d2e5e4a4412c506e150d9d5362e6))
* **mcpserver:** add recipe history tools ([d6358be](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/d6358be5515463ff6306b15a14a60ead9081ca46))
* **mcpserver:** add recipes_read tool ([69317fb](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/69317fbde4dbd601b9ea6b15374f845fd13d5e7f))
* **mcpserver:** add recipes_write tool ([f42aade](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/f42aade05e6e02d8674d6f2f775d28805ef7c112))
* **mcpserver:** add shopping list tools ([283555d](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/283555da0d52d10796da1914c5deee95c1299488))
* **mcpserver:** record tool calls and audit events as metrics and spans ([3cb1801](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3cb18016c74596a91b0e75a39ab59fab9fe02ba3))
* **mealie:** add Mealie client for native OIDC, refresh and self ([a09b853](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/a09b853215260ee156dc34f0b3911e3bdc434823))
* **mealie:** add raw JSON calls and safe path segments ([7240f2a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/7240f2afa9c7a5a968a0c4a45fee6f81827ee33d))
* **mealie:** record call outcomes as metrics and spans ([107b365](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/107b3651e7eca42e3934ac98140edd4575112237))
* **metrics:** add a per-process Prometheus registry and route-labelled HTTP metrics ([a1f3b8d](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/a1f3b8d47070892d2c029d55398dfc3670da66e3))
* **oauth:** add metadata, client registration, authorize, callback and consent ([a7b5bcc](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/a7b5bcc5f1e8a70ee0a34515928d24a68eae06c6))
* **oauth:** add PKCE, redirect matching, resource check and SSRF-hardened CIMD fetcher ([3e05aca](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3e05aca43f56d49142ac303e692fc01b5ac7297f))
* **oauth:** add token endpoint with rotation and reuse detection, and revocation ([309c4fe](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/309c4fe6b81f1fe35b076560fdd58b88d16ef172))
* **oauth:** advertise authorization response iss parameter support ([c682ec1](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/c682ec115198d2c6e4a7d6fe2a9c115e26eeea94))
* **obs:** add structured logging, audit log and HTTP middleware ([4c947ef](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/4c947ef853858f6df99efdc6b7e2f5794b0e9f22))
* **session:** add bearer verification with on-use Mealie token renewal ([ea1fb25](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/ea1fb25da0a8f9e9c5c5e7ad94a24eba3b85c291))
* **shopping:** add full to list reads and pin checked items end to end ([ff5e157](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/ff5e1575e704b9d21edfef75a867066769b92bf9))
* **store:** add a backup command that copies the database while the server runs ([e3eecda](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/e3eecda591ee6960cf8b148d3dd9a1989f608e03))
* **store:** add repositories for clients, logins, sessions and tokens ([552319a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/552319a68a028c01d21bdb526e666dfa68ade03b))
* **store:** add SQLite store with dir lock and embedded goose migrations ([c9b0d7b](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/c9b0d7b4f3a48e9c6c9512ce39faaca5e496ff08))
* **token:** add opaque token generation and hashing ([e47df6a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/e47df6a57ed76f245c3ab93592d2954cce0bab1d))
* **tokencrypt:** add AES-GCM keyring with key rotation ([eb6360f](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/eb6360f178eff2479fa9379109e0b24eb6008908))
* **tracing:** add optional OTLP tracing with route-named server spans ([a3640bb](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/a3640bb4b94e055848271046af25ff9f194aa0d6))
* **view:** add compact and trimmed views for agent output ([77ad9fa](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/77ad9fa5cf8b669ef7934712e89cb55b65f404f1))


### Bug Fixes

* **allowlist:** require exact HTTP methods and widen fuzz seeds ([379fdf0](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/379fdf06294356f97a8d1f4eb0507d1a343b787d))
* **app:** end open streams on shutdown so the server stops promptly ([2d45886](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/2d458868d9f8754929bb018d9ea707f6200fb782))
* **app:** instrument whoami, drain servers on shutdown and name the failing server ([feb680e](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/feb680e8a3af099ec90695539cd2e091942fd02a))
* **app:** recover panics inside the metrics and tracing middleware ([f3d6404](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/f3d64042172c62c0cb1dce501550d7b503f51633))
* **app:** return tool errors without structured output and bound startup and shutdown waits ([540d9d0](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/540d9d033d6bf340b7646fc312b32a5e9bb92d53))
* **config:** reject credentials in URLs and treat empty key vars as unset ([365934a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/365934a23787aee6be74b4475d7db5950c6baa63))
* **config:** require a numeric METRICS_ADDR port ([1e17efd](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/1e17efd9a45bc28fd20f22e1a82f0ffac12765dd))
* **dev:** tear down a half-started stack, bind ports to loopback and make the key readable ([3ac3984](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3ac39840e900510b22766c435ce9f849aa8e0314))
* **dev:** track dev compose pins in Dependabot and keep the injected transport for MCP calls ([897236c](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/897236cc839e9ff231338c43fd6448ec14539efb))
* **httpx:** rate-limit IPv6 clients per /64 and cap limiter entries ([53773d7](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/53773d7018a0d2957afb7babc1fa7fefa5c158c4))
* **lint:** fail closed on new internal imports and harden gates ([0980a05](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/0980a05c5b96c4280d5d08a764880f43cddee611))
* **mcpserver:** add full to account reads and route whoami through the session ([29133ee](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/29133ee2b2aded6ae32cb176fae39eed169884a8))
* **mcpserver:** apply tool observability defaults in one place ([79972f0](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/79972f090087886f9087cc59c60c3c4aeb3356e1))
* **mcpserver:** guard null merges, resolve bulk recipes first, and clarify descriptions ([6cb4ffb](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/6cb4ffbfd5aa6f6951ea076c95b100d2f5106cce))
* **mcpserver:** handle missing ratings and profiles without ids ([4526fc5](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/4526fc5d2886570eeef486411616e48a387142f8))
* **mcpserver:** keep update_items from turning display into note ([29e48a2](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/29e48a257f41e0b59cf3910d72257dbab24d76f5))
* **mcpserver:** log Mealie responses that the agent sees as unreadable ([05120a7](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/05120a748f251e63bc2a6cf6dc50407ac4d92974))
* **mcpserver:** make kind optional for parse and add full to ingredient gets ([3712216](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3712216a19dc12a78d0517eccad9d3aa4876c35a))
* **mcpserver:** map unreadable Mealie responses to actionable errors ([b5fca80](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/b5fca80f69619f01d4aee270d4d5b0e5af8deea2))
* **mcpserver:** reject recipes without an id in recipeID ([463b17a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/463b17aaf81dd396f700f40b57e3fcb20d778443))
* **mcpserver:** report ok for recipe writes regardless of Mealie body ([2d4f29d](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/2d4f29da2973165b602a38ebc3efe3fed9e253ed))
* **mcpserver:** report saved creates and never return null results ([97a40b7](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/97a40b7b85ca4ea7c5b31fe29ae63876465b93d6))
* **mcpserver:** return compact results from update and organizer get ([83d56c3](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/83d56c37a634f74f68d8ee1663028cece00c07a4))
* **mcpserver:** return meal plan ids as strings ([b4b6b4f](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/b4b6b4fdd64231e0224892c720fe4c1cac454c79))
* **mcpserver:** return the raw organizer for full gets ([e92202d](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/e92202dc301f9380c4057faa36ede0ac876b91ea))
* **mcpserver:** save shopping item display text as the note ([3e9b366](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3e9b366492c705639af01da48dd8d1a79e31841d))
* **mcpserver:** skip recipe-less suggestions and share the timestamp default ([fdc94c7](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/fdc94c7b1c9cf20cece6048518dd4e6cb04bac0c))
* **mcpserver:** treat unreadable timeline replies as saved ([fe077fd](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/fe077fd30456c3ee3aeafa15135d0b8a9a775dfc))
* **mcpserver:** validate every bulk meal plan entry before creating any ([7785e7f](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/7785e7ff77c3a23e7870309e9ba4874551f22633))
* **mcpserver:** validate meal plan ranges and count unreadable replies as created ([6373c9b](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/6373c9b31658109a919856303d1b9df1ee653ebe))
* **mcpserver:** warn that a timed-out write may have been saved ([b8d2469](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/b8d246939792073f72d9a90d053a9dfdda4dbe71))
* **mealie:** keep typed decoding strict on empty bodies ([0a4ce5f](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/0a4ce5f627010823b5644256a9891c819e5bffb2))
* **mealie:** refuse redirects from Mealie ([f2352c0](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/f2352c01c5d077ae86e3dd12d75b36a9989ceaf6))
* **mealie:** reject dot-only, blank and semicolon path segments ([ffad453](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/ffad453da77e467b0ccb444a7b384278e7842c88))
* **mealie:** require Mealie v3.25.0 for token expiry and POST refresh ([6074c24](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/6074c249ae85d32ae1c8c588c36e91b580de737a))
* **oauth:** allow the consent redirect target in the consent page form-action ([f179cbb](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/f179cbba44943d141d4cbb6c1c7ef38f3f7d8f44))
* **oauth:** cap redirect URIs and clean up unused registered clients ([861e3ab](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/861e3abf92102d31bcdad5a13a896ea55fb818ce))
* **oauth:** return invalid_grant when a refresh token or session vanishes mid-request ([91bb976](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/91bb9765a3c4af56b34e7276613f28672b4acbc0))
* **session:** pin the session cap test and keep sessions on unexpected refresh errors ([33ef1df](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/33ef1df3b087ef2c25212cbe93319a8be6a6fea3))
* **session:** revoke sessions whose Mealie token can no longer be decrypted ([c9dc7ab](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/c9dc7ab704ce084cc0997fbe408f73766eac40b7))
* **shopping:** describe checked on add and pin item edge cases ([82ae208](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/82ae208c191794133dc0612f602a1884ab60daa0))
* **shopping:** report saved items when only the read-back fails ([d498329](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/d4983291d14dae6c6bfccb41b8792fe5505544ac))
* **shopping:** validate item lists and allow zero quantities and empty notes ([c114d8d](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/c114d8d2b54ab3a7b521e937f6a111bddd7a0302))
* **store:** always roll back the readiness ping transaction ([35de102](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/35de102c0ccb870a8d284ff40990277b92afa5c3))
* **store:** harden backup permissions, errors and DSN escaping ([ba9ac6a](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/ba9ac6a91ff210dc6751311f0e7b892299531d4f))
* **store:** leave sessions with an expired Mealie token out of the active gauge ([605d7f4](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/605d7f43cc3456bbada4a5fa72095b8d12c09f22))
* **store:** open relative data directories and report database open failures ([1f05963](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/1f0596357983dc516f22ec1ba12be3a67a4f6f34))
* **store:** store timestamps as unix seconds and clear pending state hash with null ([3a21a16](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/3a21a163b046da68ddbc3349e7f1d867884b298d))
* **tracing:** log span export failures through the app logger ([1a1d8a9](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/1a1d8a9397d4e528f238d4e26c668a00833c4509))
* **view:** keep HTML characters, large integers and array positions in output ([1cba687](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/1cba68700a84f9cbe5766d2ad9437199af3b9661))
* **view:** reject trailing data after the trimmed object ([faf5527](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/faf5527c0bba97d1a1f87429638c8409e1ce76c1))


### Reverts

* scan pull requests and branches with the community branch plugin ([ac20319](https://github.com/LouisTrinczek/mealie-oauth-mcp/commit/ac20319c52b20bf6f9691a2a99166aa929805aa7))
