# Changelog

## [3.12.73](https://github.com/kunalnagar/encrypt0r/compare/v3.12.72...v3.12.73) (2027-01-01)

### Chores

- **deps:** update dependency vite to v8.3.7 [security] ([b7f1f93](https://github.com/kunalnagar/encrypt0r/commit/b7f1f93203b63011115d086e65c3b1e2630dfad5))

## [3.12.72](https://github.com/kunalnagar/encrypt0r/compare/v3.12.71...v3.12.72) (2026-11-01)

### Chores

- **deps:** update dependency vite to v8.1.6 [security] ([abadf3f](https://github.com/kunalnagar/encrypt0r/commit/abadf3fe44c21041957fe3ae588f158a3fd18f4f))

## [3.12.71](https://github.com/kunalnagar/encrypt0r/compare/v3.12.70...v3.12.71) (2026-10-01)

### Chores

- **deps:** update dependency electron to v39.8.10 [security] ([b6c2ccb](https://github.com/kunalnagar/encrypt0r/commit/b6c2ccbed10a23adcb825f491812900671d0e51e))

## [3.12.70](https://github.com/kunalnagar/encrypt0r/compare/v3.12.69...v3.12.70) (2026-07-09)

### Bug Fixes

- **cd:** invoke electron-builder via yarn in upload workflow ([#252](https://github.com/kunalnagar/encrypt0r/issues/252)) ([ce16bd2](https://github.com/kunalnagar/encrypt0r/commit/ce16bd249ccb0ba7a4e1f0df7c022c07636ccc6d))

## [3.12.69](https://github.com/kunalnagar/encrypt0r/compare/v3.12.68...v3.12.69) (2026-07-09)

### Bug Fixes

- align .nvmrc with Node 22 LTS ([#249](https://github.com/kunalnagar/encrypt0r/issues/249)) ([920542c](https://github.com/kunalnagar/encrypt0r/commit/920542cb62f96031ce01c56cfa01295113f3c44e))
- **ci:** downgrade Node to 22 LTS and smoke-test npm version in CI ([#248](https://github.com/kunalnagar/encrypt0r/issues/248)) ([792f030](https://github.com/kunalnagar/encrypt0r/commit/792f0307213cfdca093b2d2eb2224a0a4a9b0057))
- **ci:** pin npm to v9 and fix broken smoke-test ([#250](https://github.com/kunalnagar/encrypt0r/issues/250)) ([b2a3fc4](https://github.com/kunalnagar/encrypt0r/commit/b2a3fc451ec608cab08f6e0e9f03fbb1eb200f35))
- **release:** pin npm to 10.9.2 to fix "Yallist is not a constructor" ([#251](https://github.com/kunalnagar/encrypt0r/issues/251)) ([fa66364](https://github.com/kunalnagar/encrypt0r/commit/fa6636438059f139fccfef2a02e080d25ed5c15d))

### Chores

- **deps:** update dependency @xmldom/xmldom to v0.8.13 [security] ([#246](https://github.com/kunalnagar/encrypt0r/issues/246)) ([e0494f8](https://github.com/kunalnagar/encrypt0r/commit/e0494f8efec2760d34df3061c3169d2e3e663ea8))
- **deps:** update dependency electron-log to v5.4.4 ([#247](https://github.com/kunalnagar/encrypt0r/issues/247)) ([4214778](https://github.com/kunalnagar/encrypt0r/commit/4214778b87401178011fdc2f799d1e8a9c8b4f1d))
- **deps:** update dependency eslint-plugin-simple-import-sort to v12.1.1 ([145b749](https://github.com/kunalnagar/encrypt0r/commit/145b74983c4b4e65b549a6341c0ad2ab1826f2c5))
- migrate build system to electron-vite and electron-builder ([#245](https://github.com/kunalnagar/encrypt0r/issues/245)) ([44a25e0](https://github.com/kunalnagar/encrypt0r/commit/44a25e0d3e846f61177c94ad763a341b32acd454))

## [3.12.68](https://github.com/kunalnagar/encrypt0r/compare/v3.12.67...v3.12.68) (2026-04-08)

### Chores

- upgrade to Node 24 LTS with related fixes ([737451a](https://github.com/kunalnagar/encrypt0r/commit/737451a11a0d7803981d76e4ef04f6ecc1d8de37))

## [3.12.67](https://github.com/kunalnagar/encrypt0r/compare/v3.12.66...v3.12.67) (2026-04-08)

### Bug Fixes

- debian package version reads from package.json during release ([b46e2bc](https://github.com/kunalnagar/encrypt0r/commit/b46e2bcec92881c6959133b6a12da2015f1d5414)), closes [#234](https://github.com/kunalnagar/encrypt0r/issues/234)

## [3.12.66](https://github.com/kunalnagar/encrypt0r/compare/v3.12.65...v3.12.66) (2026-04-08)

### Bug Fixes

- **deps:** update dependency electron to v39 [security] ([#241](https://github.com/kunalnagar/encrypt0r/issues/241)) ([921a507](https://github.com/kunalnagar/encrypt0r/commit/921a5070f85ec66362d2e9aa5c0d8e3adfd64fcc))

### Chores

- **deps:** update babel monorepo ([#240](https://github.com/kunalnagar/encrypt0r/issues/240)) ([f2240d9](https://github.com/kunalnagar/encrypt0r/commit/f2240d986757799235cf7c311e0f3d55204bb0cf))
- **deps:** update dependency @types/jquery to v3.5.34 ([#237](https://github.com/kunalnagar/encrypt0r/issues/237)) ([f282863](https://github.com/kunalnagar/encrypt0r/commit/f2828635d936ff5c1d64a9380cb0fddd349bfb65))
- **deps:** update dependency @xmldom/xmldom to v0.8.12 [security] ([#239](https://github.com/kunalnagar/encrypt0r/issues/239)) ([9bdd830](https://github.com/kunalnagar/encrypt0r/commit/9bdd830d33990834552a01b3fd8e1c617a91e529))
- **deps:** update dependency electron-log to v5.4.3 ([#238](https://github.com/kunalnagar/encrypt0r/issues/238)) ([b9ba0f0](https://github.com/kunalnagar/encrypt0r/commit/b9ba0f0ac15f7ee1e28425f34897cf443d47e49a))

## [3.12.65](https://github.com/kunalnagar/encrypt0r/compare/v3.12.64...v3.12.65) (2026-04-08)

### Bug Fixes

- **ci:** symlink wine to wine64 for Wine 11 compatibility ([#242](https://github.com/kunalnagar/encrypt0r/issues/242)) ([ed08677](https://github.com/kunalnagar/encrypt0r/commit/ed08677a374abcfa6dcb81bcc6d40cac9464eb25))

## [3.12.64](https://github.com/kunalnagar/encrypt0r/compare/v3.12.63...v3.12.64) (2026-03-01)

### Chores

- **deps:** update dependency @types/yargs to v17.0.35 ([3736f59](https://github.com/kunalnagar/encrypt0r/commit/3736f590e6415484715080c839528ba9f0ada8c0))

## [3.12.63](https://github.com/kunalnagar/encrypt0r/compare/v3.12.62...v3.12.63) (2026-01-01)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.32.0 ([773eefa](https://github.com/kunalnagar/encrypt0r/commit/773eefa2479b9dde872d6a92d1ee6290d6326268))

## [3.12.62](https://github.com/kunalnagar/encrypt0r/compare/v3.12.61...v3.12.62) (2025-12-15)

### Chores

- **deps:** update dependency @xmldom/xmldom to v0.8.11 ([#233](https://github.com/kunalnagar/encrypt0r/issues/233)) ([6a7530c](https://github.com/kunalnagar/encrypt0r/commit/6a7530c856eced58a457cb6b7d37670f55fe82f0))

## [3.12.61](https://github.com/kunalnagar/encrypt0r/compare/v3.12.60...v3.12.61) (2025-12-02)

### Bug Fixes

- **deps:** update dependency electron to v35 [security] ([#236](https://github.com/kunalnagar/encrypt0r/issues/236)) ([c06c6c7](https://github.com/kunalnagar/encrypt0r/commit/c06c6c756ff8d53d64942721d4a8e0945a2e8738))

## [3.12.60](https://github.com/kunalnagar/encrypt0r/compare/v3.12.59...v3.12.60) (2025-11-01)

### Chores

- **deps:** update dependency eslint-config-prettier to v9.1.2 ([a98ce4b](https://github.com/kunalnagar/encrypt0r/commit/a98ce4b93b65e5ebcf0784070cf0271f48af3563))

## [3.12.59](https://github.com/kunalnagar/encrypt0r/compare/v3.12.58...v3.12.59) (2025-08-01)

### Chores

- **deps:** update babel monorepo to v7.28.0 ([269a6d7](https://github.com/kunalnagar/encrypt0r/commit/269a6d792419d445a3b8e4fda5e480a1a9cf182c))

## [3.12.58](https://github.com/kunalnagar/encrypt0r/compare/v3.12.57...v3.12.58) (2025-07-09)

### Bug Fixes

- **deps:** update dependency electron to v29.3.3 [security] ([#235](https://github.com/kunalnagar/encrypt0r/issues/235)) ([50db414](https://github.com/kunalnagar/encrypt0r/commit/50db414f4e9eab7e9e2c94ab2fea92b82564d564))

## [3.12.57](https://github.com/kunalnagar/encrypt0r/compare/v3.12.56...v3.12.57) (2025-05-01)

### Chores

- **deps:** update dependency eslint to v9.25.1 ([dc57a33](https://github.com/kunalnagar/encrypt0r/commit/dc57a333d2bf95d5a242be8f98f7dc96c58ebee2))

## [3.12.56](https://github.com/kunalnagar/encrypt0r/compare/v3.12.55...v3.12.56) (2025-04-01)

### Chores

- **deps:** update babel monorepo ([ce516b2](https://github.com/kunalnagar/encrypt0r/commit/ce516b2c38f24abd569ca5a8e6a83652f6c517b3))

## [3.12.55](https://github.com/kunalnagar/encrypt0r/compare/v3.12.54...v3.12.55) (2025-03-01)

### Chores

- **deps:** update dependency eslint to v9.21.0 ([01eb523](https://github.com/kunalnagar/encrypt0r/commit/01eb5231b0bc3bf93dde7876f7e3dc2c2f8a6d47))

## [3.12.54](https://github.com/kunalnagar/encrypt0r/compare/v3.12.53...v3.12.54) (2025-01-01)

### Chores

- **deps:** update babel monorepo ([92d0f0b](https://github.com/kunalnagar/encrypt0r/commit/92d0f0b036ec1f637808c1f442b03611092efa05))

## [3.12.53](https://github.com/kunalnagar/encrypt0r/compare/v3.12.52...v3.12.53) (2024-12-01)

### Chores

- **deps:** update dependency @types/jquery to v3.5.32 ([4b4aa1e](https://github.com/kunalnagar/encrypt0r/commit/4b4aa1e03bd4335c91004ff58c48b8fb01f2a9e1))

## [3.12.52](https://github.com/kunalnagar/encrypt0r/compare/v3.12.51...v3.12.52) (2024-11-01)

### Chores

- **deps:** update dependency @types/yargs to v17.0.33 ([8412657](https://github.com/kunalnagar/encrypt0r/commit/84126570ab676077e3268cc4ec2f83ad878c9aab))

## [3.12.51](https://github.com/kunalnagar/encrypt0r/compare/v3.12.50...v3.12.51) (2024-09-01)

### Chores

- **deps:** update dependency @types/jquery to v3.5.30 ([a818fe8](https://github.com/kunalnagar/encrypt0r/commit/a818fe82d53000e2797f7baa27227742107bb73e))

## [3.12.50](https://github.com/kunalnagar/encrypt0r/compare/v3.12.49...v3.12.50) (2024-08-02)

### Bug Fixes

- **deps:** update dependency electron-log to v5.1.7 ([#232](https://github.com/kunalnagar/encrypt0r/issues/232)) ([2b385ca](https://github.com/kunalnagar/encrypt0r/commit/2b385ca2bc80b0ad4cd269b3d1c7037bd62ced32))

## [3.12.49](https://github.com/kunalnagar/encrypt0r/compare/v3.12.48...v3.12.49) (2024-08-01)

### Chores

- **deps:** update babel monorepo ([15946f2](https://github.com/kunalnagar/encrypt0r/commit/15946f2aab49078252e556d9d1bb80064be54974))

## [3.12.48](https://github.com/kunalnagar/encrypt0r/compare/v3.12.47...v3.12.48) (2024-05-01)

### Chores

- **deps:** lock file maintenance ([6c88adb](https://github.com/kunalnagar/encrypt0r/commit/6c88adbd2a01ac5b272a2fe167db307eaab71a92))

## [3.12.47](https://github.com/kunalnagar/encrypt0r/compare/v3.12.46...v3.12.47) (2024-04-22)

### Bug Fixes

- **deps:** update dependency electron to v29.3.1 ([#230](https://github.com/kunalnagar/encrypt0r/issues/230)) ([7f04e38](https://github.com/kunalnagar/encrypt0r/commit/7f04e380094d3cab016b6070bc33dd53b566af09))

## [3.12.46](https://github.com/kunalnagar/encrypt0r/compare/v3.12.45...v3.12.46) (2024-04-22)

### Chores

- **deps:** update dependency eslint to v9 ([#231](https://github.com/kunalnagar/encrypt0r/issues/231)) ([73ac3de](https://github.com/kunalnagar/encrypt0r/commit/73ac3de38b672376121d8bf942dc4e208284fd1c))
- **deps:** update dependency node to v20.12.2 ([#229](https://github.com/kunalnagar/encrypt0r/issues/229)) ([e1603c1](https://github.com/kunalnagar/encrypt0r/commit/e1603c11d1942d92b08aa0a0511fd00db8e650ff))

## [3.12.45](https://github.com/kunalnagar/encrypt0r/compare/v3.12.44...v3.12.45) (2024-04-08)

### Chores

- **deps:** update typescript-eslint monorepo to v7.6.0 ([8175d6e](https://github.com/kunalnagar/encrypt0r/commit/8175d6ee22221f6602547e847aa8587589b8daa5))

## [3.12.44](https://github.com/kunalnagar/encrypt0r/compare/v3.12.43...v3.12.44) (2024-04-08)

### Chores

- **deps:** lock file maintenance ([4fe46d9](https://github.com/kunalnagar/encrypt0r/commit/4fe46d98680058db015fe45bd8806974c419a6fe))

## [3.12.43](https://github.com/kunalnagar/encrypt0r/compare/v3.12.42...v3.12.43) (2024-04-07)

### Chores

- **deps:** update dependency @semantic-release/github to v10.0.3 ([b1948e3](https://github.com/kunalnagar/encrypt0r/commit/b1948e3988b9973dd2aec6a92fa0ce59e8c9fd68))

## [3.12.42](https://github.com/kunalnagar/encrypt0r/compare/v3.12.41...v3.12.42) (2024-04-04)

### Chores

- **deps:** update dependency typescript to v5.4.4 ([33ddcfb](https://github.com/kunalnagar/encrypt0r/commit/33ddcfb49c8fb1d80ed6b0301b4dcb8e92a10b2d))

## [3.12.41](https://github.com/kunalnagar/encrypt0r/compare/v3.12.40...v3.12.41) (2024-04-04)

### Chores

- **deps:** update dependency semantic-release to v23.0.7 ([1ce2a19](https://github.com/kunalnagar/encrypt0r/commit/1ce2a19795aa9f0046028453ec5ac7b78d0e956c))

## [3.12.40](https://github.com/kunalnagar/encrypt0r/compare/v3.12.39...v3.12.40) (2024-04-03)

### Chores

- **deps:** update dependency @babel/core to v7.24.4 ([1f40e32](https://github.com/kunalnagar/encrypt0r/commit/1f40e3201ac965c1ec40485c37b75703dbacb4dc))

## [3.12.39](https://github.com/kunalnagar/encrypt0r/compare/v3.12.38...v3.12.39) (2024-04-03)

### Chores

- **deps:** update dependency @types/node to v20.12.3 ([a2ef1ba](https://github.com/kunalnagar/encrypt0r/commit/a2ef1ba5860592da4b2e052711d9a80d2d30a634))

## [3.12.38](https://github.com/kunalnagar/encrypt0r/compare/v3.12.37...v3.12.38) (2024-04-02)

### Chores

- **deps:** update typescript-eslint monorepo to v7.5.0 ([c60989e](https://github.com/kunalnagar/encrypt0r/commit/c60989e1fae2e251f2ca22014a8e165327c9db6f))

## [3.12.37](https://github.com/kunalnagar/encrypt0r/compare/v3.12.36...v3.12.37) (2024-04-01)

### Chores

- **deps:** lock file maintenance ([10eba7f](https://github.com/kunalnagar/encrypt0r/commit/10eba7f3e4aca2d1fe40b24fc6606b22673d331c))

## [3.12.36](https://github.com/kunalnagar/encrypt0r/compare/v3.12.35...v3.12.36) (2024-03-30)

### Chores

- **deps:** update dependency @types/node to v20.12.2 ([1e989f5](https://github.com/kunalnagar/encrypt0r/commit/1e989f53f5b98a4542593e419b094361351357a8))

## [3.12.35](https://github.com/kunalnagar/encrypt0r/compare/v3.12.34...v3.12.35) (2024-03-30)

### Chores

- **deps:** update dependency sort-package-json to v2.10.0 ([8a93639](https://github.com/kunalnagar/encrypt0r/commit/8a9363910c84f40e3188d2db2df685a4f8c931b3))

## [3.12.34](https://github.com/kunalnagar/encrypt0r/compare/v3.12.33...v3.12.34) (2024-03-28)

### Bug Fixes

- **deps:** update dependency electron to v29.1.6 ([#228](https://github.com/kunalnagar/encrypt0r/issues/228)) ([bc3ca2a](https://github.com/kunalnagar/encrypt0r/commit/bc3ca2aa230c93ec6a36e96fc22ae9e71224730b))

### Chores

- **deps:** update dependency @semantic-release/release-notes-generator to v13 ([#226](https://github.com/kunalnagar/encrypt0r/issues/226)) ([090a8cf](https://github.com/kunalnagar/encrypt0r/commit/090a8cf8abaef766716414946e03ab837f6d6cef))
- **deps:** update dependency node to v20.12.0 ([#227](https://github.com/kunalnagar/encrypt0r/issues/227)) ([0926971](https://github.com/kunalnagar/encrypt0r/commit/0926971b0c63728c2df4816695f64a30dad391e0))

## [3.12.33](https://github.com/kunalnagar/encrypt0r/compare/v3.12.32...v3.12.33) (2024-03-26)

### Chores

- **deps:** update dependency sort-package-json to v2.9.0 ([5834dfe](https://github.com/kunalnagar/encrypt0r/commit/5834dfeb37770216a2327678a379020112499ad1))

## [3.12.32](https://github.com/kunalnagar/encrypt0r/compare/v3.12.31...v3.12.32) (2024-03-25)

### Chores

- **deps:** update typescript-eslint monorepo to v7.4.0 ([27de3f5](https://github.com/kunalnagar/encrypt0r/commit/27de3f5cd879470fbf1fc627e68d3f00bbd118e3))

## [3.12.31](https://github.com/kunalnagar/encrypt0r/compare/v3.12.30...v3.12.31) (2024-03-25)

### Chores

- **deps:** lock file maintenance ([2679492](https://github.com/kunalnagar/encrypt0r/commit/2679492dbaa7d5b6b89fc6deebec2cc735df7ef7))

## [3.12.30](https://github.com/kunalnagar/encrypt0r/compare/v3.12.29...v3.12.30) (2024-03-24)

### Chores

- **deps:** update dependency semantic-release to v23.0.6 ([132b816](https://github.com/kunalnagar/encrypt0r/commit/132b81626fe84d07c5eed086eb78783c0d96252e))

## [3.12.29](https://github.com/kunalnagar/encrypt0r/compare/v3.12.28...v3.12.29) (2024-03-23)

### Chores

- Update README ([#225](https://github.com/kunalnagar/encrypt0r/issues/225)) ([f7c52f5](https://github.com/kunalnagar/encrypt0r/commit/f7c52f5944e1012f0fcea772bd082f03c9139e03))

## [3.12.28](https://github.com/kunalnagar/encrypt0r/compare/v3.12.27...v3.12.28) (2024-03-22)

### Bug Fixes

- **deps:** update dependency electron to v29.1.5 ([#224](https://github.com/kunalnagar/encrypt0r/issues/224)) ([0cf57cf](https://github.com/kunalnagar/encrypt0r/commit/0cf57cfe3c7ae296d795c670dd339564b4b84511))

## [3.12.27](https://github.com/kunalnagar/encrypt0r/compare/v3.12.26...v3.12.27) (2024-03-21)

### Chores

- **deps:** update dependency @babel/core to v7.24.3 ([a114018](https://github.com/kunalnagar/encrypt0r/commit/a114018a28dbd4fc68bf57dc18c8cdc783221a06))

## [3.12.26](https://github.com/kunalnagar/encrypt0r/compare/v3.12.25...v3.12.26) (2024-03-21)

### Chores

- **deps:** update dependency typescript to v5.4.3 ([a4c7c1b](https://github.com/kunalnagar/encrypt0r/commit/a4c7c1bfe4a40aa4f74a6e4fe92fcf32b26226c8))

## [3.12.25](https://github.com/kunalnagar/encrypt0r/compare/v3.12.24...v3.12.25) (2024-03-20)

### Chores

- **deps:** update dependency @semantic-release/commit-analyzer to v12 ([#222](https://github.com/kunalnagar/encrypt0r/issues/222)) ([a6560af](https://github.com/kunalnagar/encrypt0r/commit/a6560affb27e59188a0cf2249bc055d11843b852))

## [3.12.24](https://github.com/kunalnagar/encrypt0r/compare/v3.12.23...v3.12.24) (2024-03-19)

### Chores

- **deps:** update dependency @types/node to v20.11.30 ([3a3e81d](https://github.com/kunalnagar/encrypt0r/commit/3a3e81dc05a1292e277c1297a8f1725c8e17da5c))

## [3.12.23](https://github.com/kunalnagar/encrypt0r/compare/v3.12.22...v3.12.23) (2024-03-19)

### Chores

- **deps:** update babel monorepo to v7.24.1 ([a133dda](https://github.com/kunalnagar/encrypt0r/commit/a133ddaf5e590cdfccf901079ee1a543e1fe7511))

## [3.12.22](https://github.com/kunalnagar/encrypt0r/compare/v3.12.21...v3.12.22) (2024-03-19)

### Chores

- **deps:** update typescript-eslint monorepo to v7.3.1 ([aa11368](https://github.com/kunalnagar/encrypt0r/commit/aa1136865e47c17ceba3882c3c109caf0329dc13))

## [3.12.21](https://github.com/kunalnagar/encrypt0r/compare/v3.12.20...v3.12.21) (2024-03-19)

### Chores

- **deps:** update dependency @types/node to v20.11.29 ([2c1f869](https://github.com/kunalnagar/encrypt0r/commit/2c1f86920de44fab8dbda7905cbb990d2d119aa2))

## [3.12.20](https://github.com/kunalnagar/encrypt0r/compare/v3.12.19...v3.12.20) (2024-03-18)

### Chores

- **deps:** update dependency semantic-release to v23.0.5 ([bdb4297](https://github.com/kunalnagar/encrypt0r/commit/bdb42972116f8145c721ed23d058c8e2efeea4a3))

## [3.12.19](https://github.com/kunalnagar/encrypt0r/compare/v3.12.18...v3.12.19) (2024-03-18)

### Chores

- **deps:** lock file maintenance ([d5a62ec](https://github.com/kunalnagar/encrypt0r/commit/d5a62ec856b924e1efa602bc09f750df0b38ee79))

## [3.12.18](https://github.com/kunalnagar/encrypt0r/compare/v3.12.17...v3.12.18) (2024-03-17)

### Bug Fixes

- **deps:** update dependency electron to v29.1.4 ([#220](https://github.com/kunalnagar/encrypt0r/issues/220)) ([60d44b0](https://github.com/kunalnagar/encrypt0r/commit/60d44b05e259a55e159baa91426c9200223e69b6))

### Chores

- **deps:** update dependency @semantic-release/github to v10 ([#221](https://github.com/kunalnagar/encrypt0r/issues/221)) ([ec5dce9](https://github.com/kunalnagar/encrypt0r/commit/ec5dce924e3d74fae7afa0306e5171e7e72b88ac))

## [3.12.17](https://github.com/kunalnagar/encrypt0r/compare/v3.12.16...v3.12.17) (2024-03-16)

### Chores

- **deps:** update dependency semantic-release to v23.0.4 ([d083c6a](https://github.com/kunalnagar/encrypt0r/commit/d083c6a47bfa7b7e50d4ec7729e697238104820d))

## [3.12.16](https://github.com/kunalnagar/encrypt0r/compare/v3.12.15...v3.12.16) (2024-03-15)

### Chores

- **deps:** update dependency @types/node to v20.11.28 ([7b1709a](https://github.com/kunalnagar/encrypt0r/commit/7b1709acebef4633218bfc959d9cb8091c21bc49))

## [3.12.15](https://github.com/kunalnagar/encrypt0r/compare/v3.12.14...v3.12.15) (2024-03-15)

### Chores

- **deps:** update dependency semantic-release to v23.0.3 ([58b6ff5](https://github.com/kunalnagar/encrypt0r/commit/58b6ff5fe668e9960741202bb3ba73d55cd83907))

## [3.12.14](https://github.com/kunalnagar/encrypt0r/compare/v3.12.13...v3.12.14) (2024-03-13)

### Chores

- **deps:** update dependency @types/node to v20.11.27 ([3422ed1](https://github.com/kunalnagar/encrypt0r/commit/3422ed174942b5f011b4929b5c5e58c6ca42c21f))

## [3.12.13](https://github.com/kunalnagar/encrypt0r/compare/v3.12.12...v3.12.13) (2024-03-12)

### Chores

- **deps:** update typescript-eslint monorepo to v7.2.0 ([3230f11](https://github.com/kunalnagar/encrypt0r/commit/3230f1192c7cc3aceda798c35d4ed03f1e5b2a16))

## [3.12.12](https://github.com/kunalnagar/encrypt0r/compare/v3.12.11...v3.12.12) (2024-03-12)

### Chores

- **deps:** update dependency @types/node to v20.11.26 ([25d9975](https://github.com/kunalnagar/encrypt0r/commit/25d997569da16b6a6b654b24ee691e773184610e))

## [3.12.11](https://github.com/kunalnagar/encrypt0r/compare/v3.12.10...v3.12.11) (2024-03-11)

### Bug Fixes

- **deps:** update dependency electron to v29.1.1 ([#218](https://github.com/kunalnagar/encrypt0r/issues/218)) ([7fc231d](https://github.com/kunalnagar/encrypt0r/commit/7fc231d9b512bc66377e6b8b800d26b6a333b5b3))

## [3.12.10](https://github.com/kunalnagar/encrypt0r/compare/v3.12.9...v3.12.10) (2024-03-11)

### Chores

- **deps:** lock file maintenance ([d035c35](https://github.com/kunalnagar/encrypt0r/commit/d035c351018aacd2c57050973fcd3b405f9e3208))

## [3.12.9](https://github.com/kunalnagar/encrypt0r/compare/v3.12.8...v3.12.9) (2024-03-07)

### Chores

- **deps:** update dependency typescript to v5.4.2 ([6ed3bd1](https://github.com/kunalnagar/encrypt0r/commit/6ed3bd150f54bbe43bc91a8c546d8ed00a63cb7b))

## [3.12.8](https://github.com/kunalnagar/encrypt0r/compare/v3.12.7...v3.12.8) (2024-03-06)

### Chores

- **deps:** update dependency @types/node to v20.11.25 ([432f881](https://github.com/kunalnagar/encrypt0r/commit/432f881d43e93ae8e9cf2db2b4619bc149cd1935))

## [3.12.7](https://github.com/kunalnagar/encrypt0r/compare/v3.12.6...v3.12.7) (2024-03-04)

### Chores

- **deps:** update typescript-eslint monorepo to v7.1.1 ([0235a00](https://github.com/kunalnagar/encrypt0r/commit/0235a00034dd7f5662e26b0fb195719ee7a0d66f))

## [3.12.6](https://github.com/kunalnagar/encrypt0r/compare/v3.12.5...v3.12.6) (2024-03-04)

### Chores

- **deps:** lock file maintenance ([dc057df](https://github.com/kunalnagar/encrypt0r/commit/dc057df095831a91fef917c30deae5ab5e3f2757))

## [3.12.5](https://github.com/kunalnagar/encrypt0r/compare/v3.12.4...v3.12.5) (2024-02-29)

### Chores

- **deps:** update dependency @types/node to v20.11.24 ([b700bd8](https://github.com/kunalnagar/encrypt0r/commit/b700bd8bdf1e1246138b8e876f39825574af3d71))

## [3.12.4](https://github.com/kunalnagar/encrypt0r/compare/v3.12.3...v3.12.4) (2024-02-28)

### Chores

- **deps:** update dependency @types/node to v20.11.22 ([63ced5d](https://github.com/kunalnagar/encrypt0r/commit/63ced5d7d5e61cc86e3c2a954818aedc9ca6e60c))

## [3.12.3](https://github.com/kunalnagar/encrypt0r/compare/v3.12.2...v3.12.3) (2024-02-28)

### Chores

- **deps:** update dependency @babel/core to v7.24.0 ([35c6fba](https://github.com/kunalnagar/encrypt0r/commit/35c6fbaca17ee52054101cb2d3919509676f2ef7))

## [3.12.2](https://github.com/kunalnagar/encrypt0r/compare/v3.12.1...v3.12.2) (2024-02-28)

### Chores

- **deps:** update dependency @types/node to v20.11.21 ([2bbca0f](https://github.com/kunalnagar/encrypt0r/commit/2bbca0f19f4cd368c520ff17bad8b5b4325a3101))

## [3.12.1](https://github.com/kunalnagar/encrypt0r/compare/v3.12.0...v3.12.1) (2024-02-26)

### Chores

- **deps:** update typescript-eslint monorepo to v7.1.0 ([571c32f](https://github.com/kunalnagar/encrypt0r/commit/571c32f18281b979d3a1a72564ac4a2958edbc96))

## [3.12.0](https://github.com/kunalnagar/encrypt0r/compare/v3.11.81...v3.12.0) (2024-02-26)

### Features

- Upgrade dependencies ([#217](https://github.com/kunalnagar/encrypt0r/issues/217)) ([f040b48](https://github.com/kunalnagar/encrypt0r/commit/f040b4813363590c9fc6b607157acdf7c31a6e3d))

### Bug Fixes

- **deps:** update dependency yargs to v17.7.2 ([#202](https://github.com/kunalnagar/encrypt0r/issues/202)) ([e90cd18](https://github.com/kunalnagar/encrypt0r/commit/e90cd183d98a70a4ff48919a5e5345d66524b41d))

### Chores

- **deps:** update actions/checkout action to v4 ([#203](https://github.com/kunalnagar/encrypt0r/issues/203)) ([f52b5c6](https://github.com/kunalnagar/encrypt0r/commit/f52b5c6a6ac8b2d1a5584ef37dd9512cf36b0348))
- **deps:** update actions/setup-node action to v4 ([#204](https://github.com/kunalnagar/encrypt0r/issues/204)) ([8d0fc7f](https://github.com/kunalnagar/encrypt0r/commit/8d0fc7f29d43ff08fa300a94d159f9f8240da0c2))
- **deps:** update dependency conventional-changelog-conventionalcommits to v7 ([#205](https://github.com/kunalnagar/encrypt0r/issues/205)) ([6c81f27](https://github.com/kunalnagar/encrypt0r/commit/6c81f27ae5a41951200ebb61c9465b15f926f271))
- **deps:** update dependency eslint-config-prettier to v9 ([#206](https://github.com/kunalnagar/encrypt0r/issues/206)) ([32972c2](https://github.com/kunalnagar/encrypt0r/commit/32972c22ca8f4b617f6a0584ce8a7f58e06e9b56))
- **deps:** update dependency eslint-plugin-prettier to v5 ([#207](https://github.com/kunalnagar/encrypt0r/issues/207)) ([d929c59](https://github.com/kunalnagar/encrypt0r/commit/d929c5999118fc5ce70ada259eef865e99b50fee))
- **deps:** update dependency eslint-plugin-simple-import-sort to v12 ([#208](https://github.com/kunalnagar/encrypt0r/issues/208)) ([a0d466e](https://github.com/kunalnagar/encrypt0r/commit/a0d466e3a00bfb607b65a6e363661f8a2ae195bb))
- **deps:** update dependency grunt-contrib-cssmin to v5 ([#210](https://github.com/kunalnagar/encrypt0r/issues/210)) ([34c8aab](https://github.com/kunalnagar/encrypt0r/commit/34c8aabb0cd15be3cce249aaf93423be68c6fefc))
- **deps:** update dependency node to v20 ([#213](https://github.com/kunalnagar/encrypt0r/issues/213)) ([528aa3f](https://github.com/kunalnagar/encrypt0r/commit/528aa3f326f19c267adf7f5f773815057999e2b8))
- **deps:** update dependency node-sass to v9 ([#214](https://github.com/kunalnagar/encrypt0r/issues/214)) ([4961705](https://github.com/kunalnagar/encrypt0r/commit/4961705666faebbc0692dbff635c3cd8b7a9eabd))
- **deps:** update dependency typescript to v4.9.5 ([0ebce45](https://github.com/kunalnagar/encrypt0r/commit/0ebce45b987bd3c1acedb33b6795b4ce453afbe5))

### [3.11.81](https://github.com/kunalnagar/encrypt0r/compare/v3.11.80...v3.11.81) (2024-02-25)

### Chores

- **deps:** update typescript-eslint monorepo to v5.62.0 ([43eb019](https://github.com/kunalnagar/encrypt0r/commit/43eb019bb106e6344a2063e91e9531fa03d12f79))

### [3.11.80](https://github.com/kunalnagar/encrypt0r/compare/v3.11.79...v3.11.80) (2024-02-25)

### Chores

- **deps:** update dependency sort-package-json to v1.57.0 ([f0a846d](https://github.com/kunalnagar/encrypt0r/commit/f0a846d02139b2b0baa9930f6a5ba9ab08332e54))

### [3.11.79](https://github.com/kunalnagar/encrypt0r/compare/v3.11.78...v3.11.79) (2024-02-24)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.29.1 ([f996c9b](https://github.com/kunalnagar/encrypt0r/commit/f996c9bfdbbe50adbe7c1f573422f3037fe91cdb))

### [3.11.78](https://github.com/kunalnagar/encrypt0r/compare/v3.11.77...v3.11.78) (2024-02-24)

### Chores

- **deps:** update dependency eslint to v8.57.0 ([e5d2614](https://github.com/kunalnagar/encrypt0r/commit/e5d26143e7a823039c2dc2f6bcd255b1c7dd72d0))

### [3.11.77](https://github.com/kunalnagar/encrypt0r/compare/v3.11.76...v3.11.77) (2024-02-19)

### Chores

- **deps:** lock file maintenance ([acaa6c1](https://github.com/kunalnagar/encrypt0r/commit/acaa6c13ab935563f45b4aa2a1fc77c96952ef56))

### [3.11.76](https://github.com/kunalnagar/encrypt0r/compare/v3.11.75...v3.11.76) (2024-02-13)

### Bug Fixes

- **deps:** update dependency electron to v22.3.27 ([#200](https://github.com/kunalnagar/encrypt0r/issues/200)) ([3caae83](https://github.com/kunalnagar/encrypt0r/commit/3caae83547c82804973e2f62c6000075628cbbea))

### [3.11.75](https://github.com/kunalnagar/encrypt0r/compare/v3.11.74...v3.11.75) (2024-02-12)

### Chores

- **deps:** lock file maintenance ([d3913b9](https://github.com/kunalnagar/encrypt0r/commit/d3913b99ab14991264f5b279d3ecfa38e3177b64))

### [3.11.74](https://github.com/kunalnagar/encrypt0r/compare/v3.11.73...v3.11.74) (2024-02-05)

### Chores

- **deps:** lock file maintenance ([06b4c18](https://github.com/kunalnagar/encrypt0r/commit/06b4c18c6730f4afcfb877beea3bdb6c4932a0c6))

### [3.11.73](https://github.com/kunalnagar/encrypt0r/compare/v3.11.72...v3.11.73) (2024-02-01)

### Chores

- **deps:** update dependency eslint-config-prettier to v8.10.0 ([e7016fc](https://github.com/kunalnagar/encrypt0r/commit/e7016fcf21c8a5addbce10c4efc4bb8fe713a767))

### [3.11.72](https://github.com/kunalnagar/encrypt0r/compare/v3.11.71...v3.11.72) (2024-02-01)

### Chores

- **deps:** update dependency eslint to v8.56.0 ([ac47432](https://github.com/kunalnagar/encrypt0r/commit/ac4743251e5fdd5ac96b1dc553e3ba5331a8677a))

### [3.11.71](https://github.com/kunalnagar/encrypt0r/compare/v3.11.70...v3.11.71) (2024-02-01)

### Chores

- **deps:** update dependency @semantic-release/github to v8.1.0 ([df8779f](https://github.com/kunalnagar/encrypt0r/commit/df8779f2cdbce97852a3eff4b880236c5bb19186))

### [3.11.70](https://github.com/kunalnagar/encrypt0r/compare/v3.11.69...v3.11.70) (2024-02-01)

### Chores

- **deps:** update babel monorepo ([a735fc7](https://github.com/kunalnagar/encrypt0r/commit/a735fc769ef6e8936e41e1aa0d0c361b454769cd))

### [3.11.69](https://github.com/kunalnagar/encrypt0r/compare/v3.11.68...v3.11.69) (2024-01-29)

### Chores

- **deps:** lock file maintenance ([0b78a0b](https://github.com/kunalnagar/encrypt0r/commit/0b78a0ba5063f5c6c697481c69f2385cbf37c91b))

### [3.11.68](https://github.com/kunalnagar/encrypt0r/compare/v3.11.67...v3.11.68) (2024-01-22)

### Chores

- **deps:** lock file maintenance ([ef6bec6](https://github.com/kunalnagar/encrypt0r/commit/ef6bec6079db8d55443297172a6195866fe2f1b8))

### [3.11.67](https://github.com/kunalnagar/encrypt0r/compare/v3.11.66...v3.11.67) (2024-01-15)

### Chores

- **deps:** lock file maintenance ([3df5c61](https://github.com/kunalnagar/encrypt0r/commit/3df5c6104174d4837f97c94fb0d4167b82c79da8))

### [3.11.66](https://github.com/kunalnagar/encrypt0r/compare/v3.11.65...v3.11.66) (2024-01-08)

### Chores

- **deps:** lock file maintenance ([23b7dc7](https://github.com/kunalnagar/encrypt0r/commit/23b7dc701cea98c5fa75f70baac6addb15f36544))

### [3.11.65](https://github.com/kunalnagar/encrypt0r/compare/v3.11.64...v3.11.65) (2024-01-01)

### Chores

- **deps:** update dependency @babel/core to v7.23.7 ([c470032](https://github.com/kunalnagar/encrypt0r/commit/c47003254cb709c965aef0147141a023ae3c58ff))

### [3.11.64](https://github.com/kunalnagar/encrypt0r/compare/v3.11.63...v3.11.64) (2023-12-25)

### Chores

- **deps:** lock file maintenance ([12a11bb](https://github.com/kunalnagar/encrypt0r/commit/12a11bb4396e67c6b2f929e91f911c8af7d3da0c))

### [3.11.63](https://github.com/kunalnagar/encrypt0r/compare/v3.11.62...v3.11.63) (2023-12-18)

### Chores

- **deps:** lock file maintenance ([15133fe](https://github.com/kunalnagar/encrypt0r/commit/15133fe38ca48a8659079560bc3260e0cedcb1aa))

### [3.11.62](https://github.com/kunalnagar/encrypt0r/compare/v3.11.61...v3.11.62) (2023-12-11)

### Chores

- **deps:** lock file maintenance ([3c214b3](https://github.com/kunalnagar/encrypt0r/commit/3c214b341c4e3b1e05ecaf06b54cac67178b442b))

### [3.11.61](https://github.com/kunalnagar/encrypt0r/compare/v3.11.60...v3.11.61) (2023-12-04)

### Chores

- **deps:** lock file maintenance ([328ceb3](https://github.com/kunalnagar/encrypt0r/commit/328ceb3f574644f6583fc88172bd948c990f62a1))

### [3.11.60](https://github.com/kunalnagar/encrypt0r/compare/v3.11.59...v3.11.60) (2023-12-02)

### Bug Fixes

- **deps:** update dependency electron to v22 [security] ([#198](https://github.com/kunalnagar/encrypt0r/issues/198)) ([178a6e8](https://github.com/kunalnagar/encrypt0r/commit/178a6e88c79b7c8511ffbb88b96edf24df4f85ea))

### [3.11.59](https://github.com/kunalnagar/encrypt0r/compare/v3.11.58...v3.11.59) (2023-12-02)

### Chores

- **deps:** update dependency @types/jquery to v3.5.29 ([d861a11](https://github.com/kunalnagar/encrypt0r/commit/d861a118dbf3ad83c8ee6f45e16e93803d4b8631))

### [3.11.58](https://github.com/kunalnagar/encrypt0r/compare/v3.11.57...v3.11.58) (2023-12-01)

### Chores

- **deps:** update babel monorepo ([5ce833a](https://github.com/kunalnagar/encrypt0r/commit/5ce833af01596f07ce09ed23da3d894abe0e21db))

### [3.11.57](https://github.com/kunalnagar/encrypt0r/compare/v3.11.56...v3.11.57) (2023-11-27)

### Chores

- **deps:** lock file maintenance ([619f235](https://github.com/kunalnagar/encrypt0r/commit/619f2350170a34b91f48148fed518553aba96fb8))

### [3.11.56](https://github.com/kunalnagar/encrypt0r/compare/v3.11.55...v3.11.56) (2023-11-20)

### Chores

- **deps:** lock file maintenance ([be1e1e9](https://github.com/kunalnagar/encrypt0r/commit/be1e1e93899266a3685d0533cb130abd9331811c))

### [3.11.55](https://github.com/kunalnagar/encrypt0r/compare/v3.11.54...v3.11.55) (2023-11-13)

### Chores

- **deps:** lock file maintenance ([e904add](https://github.com/kunalnagar/encrypt0r/commit/e904add7c4a243f4dc335020ef565a9a1d0d9496))

### [3.11.54](https://github.com/kunalnagar/encrypt0r/compare/v3.11.53...v3.11.54) (2023-11-06)

### Chores

- **deps:** lock file maintenance ([14eda90](https://github.com/kunalnagar/encrypt0r/commit/14eda90f07aa7abcdf05954a1065742d89506ed7))

### [3.11.53](https://github.com/kunalnagar/encrypt0r/compare/v3.11.52...v3.11.53) (2023-11-01)

### Chores

- **deps:** update dependency @types/jquery to v3.5.25 ([f3d7941](https://github.com/kunalnagar/encrypt0r/commit/f3d794155cc0459dedd84909a9e66bd5a7055d3c))

### [3.11.52](https://github.com/kunalnagar/encrypt0r/compare/v3.11.51...v3.11.52) (2023-11-01)

### Chores

- **deps:** update dependency @babel/core to v7.23.2 ([95d1fa9](https://github.com/kunalnagar/encrypt0r/commit/95d1fa969a7bb7622572fb885ff4879e8b99d7ac))

### [3.11.51](https://github.com/kunalnagar/encrypt0r/compare/v3.11.50...v3.11.51) (2023-10-30)

### Chores

- **deps:** lock file maintenance ([c32feda](https://github.com/kunalnagar/encrypt0r/commit/c32feda725ea8a1c5b9dc16180f9358aca0658bb))

### [3.11.50](https://github.com/kunalnagar/encrypt0r/compare/v3.11.49...v3.11.50) (2023-10-23)

### Chores

- **deps:** lock file maintenance ([8b94e9b](https://github.com/kunalnagar/encrypt0r/commit/8b94e9b107e04539ebc85266ec487b525d1f37c4))

### [3.11.49](https://github.com/kunalnagar/encrypt0r/compare/v3.11.48...v3.11.49) (2023-10-16)

### Chores

- **deps:** lock file maintenance ([8668f94](https://github.com/kunalnagar/encrypt0r/commit/8668f941c43b9922cb10bc55de5e7384fb83320c))

### [3.11.48](https://github.com/kunalnagar/encrypt0r/compare/v3.11.47...v3.11.48) (2023-10-01)

### Chores

- **deps:** update babel monorepo ([de77aa9](https://github.com/kunalnagar/encrypt0r/commit/de77aa95a87ffd517bcd1c69f041c229c78eab91))

### [3.11.47](https://github.com/kunalnagar/encrypt0r/compare/v3.11.46...v3.11.47) (2023-10-01)

### Chores

- **deps:** update dependency @types/jquery to v3.5.20 ([3c809ac](https://github.com/kunalnagar/encrypt0r/commit/3c809ac3992626249b5406ffc7dbe8849218bb8a))

### [3.11.46](https://github.com/kunalnagar/encrypt0r/compare/v3.11.45...v3.11.46) (2023-09-25)

### Chores

- **deps:** lock file maintenance ([c355dbb](https://github.com/kunalnagar/encrypt0r/commit/c355dbb39011eb34e8f49b855454644609bee89c))

### [3.11.45](https://github.com/kunalnagar/encrypt0r/compare/v3.11.44...v3.11.45) (2023-09-18)

### Chores

- **deps:** lock file maintenance ([45b3d1c](https://github.com/kunalnagar/encrypt0r/commit/45b3d1c87167adcf458aadb01558482c455702c2))

### [3.11.44](https://github.com/kunalnagar/encrypt0r/compare/v3.11.43...v3.11.44) (2023-09-11)

### Chores

- **deps:** lock file maintenance ([2137ece](https://github.com/kunalnagar/encrypt0r/commit/2137ece85bec6db9f31f0b932d7c2b968cecd393))

### [3.11.43](https://github.com/kunalnagar/encrypt0r/compare/v3.11.42...v3.11.43) (2023-09-04)

### Chores

- **deps:** lock file maintenance ([34a5d58](https://github.com/kunalnagar/encrypt0r/commit/34a5d58ca58cb05a1880c2e917e044549c04acd3))

### [3.11.42](https://github.com/kunalnagar/encrypt0r/compare/v3.11.41...v3.11.42) (2023-09-02)

### Chores

- **deps:** lock file maintenance ([fe79e55](https://github.com/kunalnagar/encrypt0r/commit/fe79e5506a49022637e8346f9a898201a4345fff))

### [3.11.41](https://github.com/kunalnagar/encrypt0r/compare/v3.11.40...v3.11.41) (2023-09-01)

### Chores

- **deps:** update dependency electron-packager to v17.1.2 ([4ff6c2a](https://github.com/kunalnagar/encrypt0r/commit/4ff6c2ac4d7ac516d029303903660b485b2e63ae))

### [3.11.40](https://github.com/kunalnagar/encrypt0r/compare/v3.11.39...v3.11.40) (2023-09-01)

### Chores

- **deps:** update dependency @types/node to v17.0.45 ([1152ec4](https://github.com/kunalnagar/encrypt0r/commit/1152ec4374c36f0ce738d2cb786514b81f58dc36))

### [3.11.39](https://github.com/kunalnagar/encrypt0r/compare/v3.11.38...v3.11.39) (2023-09-01)

### Chores

- **deps:** update dependency @types/jquery to v3.5.17 ([bc74829](https://github.com/kunalnagar/encrypt0r/commit/bc7482987376f154d0fc43debe5a60a46bdb48ac))

### [3.11.38](https://github.com/kunalnagar/encrypt0r/compare/v3.11.37...v3.11.38) (2023-09-01)

### Chores

- **deps:** update babel monorepo to v7.22.11 ([d74aea9](https://github.com/kunalnagar/encrypt0r/commit/d74aea9eeee05d14ce3ec0a11aaca7e4bdd7b9ae))

### [3.11.37](https://github.com/kunalnagar/encrypt0r/compare/v3.11.36...v3.11.37) (2023-08-14)

### Chores

- **deps:** lock file maintenance ([8ccb94e](https://github.com/kunalnagar/encrypt0r/commit/8ccb94ed924740876759ff8a80af8c2b903c94ec))

### [3.11.36](https://github.com/kunalnagar/encrypt0r/compare/v3.11.35...v3.11.36) (2023-08-10)

### Chores

- **deps:** lock file maintenance ([622e981](https://github.com/kunalnagar/encrypt0r/commit/622e9811cc5f13bc837a8799710f9472d2eaf3d4))

### [3.11.35](https://github.com/kunalnagar/encrypt0r/compare/v3.11.34...v3.11.35) (2023-08-10)

### Chores

- **deps:** update dependency prettier to v2.8.8 ([984ba48](https://github.com/kunalnagar/encrypt0r/commit/984ba4838d9102acc7cdc0f42bd49a08c5531302))

### [3.11.34](https://github.com/kunalnagar/encrypt0r/compare/v3.11.33...v3.11.34) (2023-08-10)

### Chores

- **deps:** update dependency lint-staged to v12.5.0 ([da79c56](https://github.com/kunalnagar/encrypt0r/commit/da79c56c9699340113b559850fcc824455e26bee))

### [3.11.33](https://github.com/kunalnagar/encrypt0r/compare/v3.11.32...v3.11.33) (2023-08-09)

### Chores

- **deps:** update dependency grunt to v1.6.1 ([21c85f2](https://github.com/kunalnagar/encrypt0r/commit/21c85f27b6545a9f3eb683b0122bad632910fc91))

### [3.11.32](https://github.com/kunalnagar/encrypt0r/compare/v3.11.31...v3.11.32) (2023-08-09)

### Chores

- **deps:** update dependency eslint-plugin-prettier to v4.2.1 ([eaaf89f](https://github.com/kunalnagar/encrypt0r/commit/eaaf89f51dd08bbc76bb18564db29b2fbb7efdec))

### [3.11.31](https://github.com/kunalnagar/encrypt0r/compare/v3.11.30...v3.11.31) (2023-08-05)

### Chores

- **deps:** update dependency @xmldom/xmldom to v0.8.10 ([#192](https://github.com/kunalnagar/encrypt0r/issues/192)) ([14deb11](https://github.com/kunalnagar/encrypt0r/commit/14deb11bfc481f20f08340756ffcedf1f2db302d))

### [3.11.30](https://github.com/kunalnagar/encrypt0r/compare/v3.11.29...v3.11.30) (2023-07-31)

### Chores

- **deps:** lock file maintenance ([9c26ba2](https://github.com/kunalnagar/encrypt0r/commit/9c26ba28fea671de7a2d0dbe0ef022ca466cca2e))

### [3.11.29](https://github.com/kunalnagar/encrypt0r/compare/v3.11.28...v3.11.29) (2023-07-17)

### Chores

- **deps:** lock file maintenance ([bf8efc6](https://github.com/kunalnagar/encrypt0r/commit/bf8efc61ff46de64c75788169efc77e2b3b9be65))

### [3.11.28](https://github.com/kunalnagar/encrypt0r/compare/v3.11.27...v3.11.28) (2023-07-13)

### Chores

- **deps:** lock file maintenance ([cfa5e82](https://github.com/kunalnagar/encrypt0r/commit/cfa5e82171997a603d3434a99142a372b8ae1845))

### [3.11.27](https://github.com/kunalnagar/encrypt0r/compare/v3.11.26...v3.11.27) (2023-07-13)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.27.5 ([da8bfb9](https://github.com/kunalnagar/encrypt0r/commit/da8bfb90233404b85cb2901c60503a07295b1fac))

### [3.11.26](https://github.com/kunalnagar/encrypt0r/compare/v3.11.25...v3.11.26) (2023-07-13)

### Chores

- **deps:** update dependency eslint-config-prettier to v8.8.0 ([84211f2](https://github.com/kunalnagar/encrypt0r/commit/84211f269860db5e8f95e4a118f6a410a8ac1fac))

### [3.11.25](https://github.com/kunalnagar/encrypt0r/compare/v3.11.24...v3.11.25) (2023-07-13)

### Chores

- **deps:** update dependency eslint to v8.44.0 ([744cd54](https://github.com/kunalnagar/encrypt0r/commit/744cd54f668460ad10da609d884195ccb265d0cf))

### [3.11.24](https://github.com/kunalnagar/encrypt0r/compare/v3.11.23...v3.11.24) (2023-07-12)

### Chores

- **deps:** update babel monorepo to v7.22.9 ([30fd49c](https://github.com/kunalnagar/encrypt0r/commit/30fd49c405ec5ec0257ca9aefaaabf4cba9c54c1))

### [3.11.23](https://github.com/kunalnagar/encrypt0r/compare/v3.11.22...v3.11.23) (2023-05-15)

### Chores

- **deps:** lock file maintenance ([6c85d44](https://github.com/kunalnagar/encrypt0r/commit/6c85d443dafb7412a7172de715faa0c902d5c8f1))

### [3.11.22](https://github.com/kunalnagar/encrypt0r/compare/v3.11.21...v3.11.22) (2023-05-01)

### Chores

- **deps:** update dependency @semantic-release/changelog to v6.0.3 ([a543346](https://github.com/kunalnagar/encrypt0r/commit/a543346ce965ccc186947c1a92272335a6d58091))

### [3.11.21](https://github.com/kunalnagar/encrypt0r/compare/v3.11.20...v3.11.21) (2023-04-24)

### Chores

- **deps:** lock file maintenance ([2de9344](https://github.com/kunalnagar/encrypt0r/commit/2de934445bdfcf7bfee356406b76f9752610c1b0))

### [3.11.20](https://github.com/kunalnagar/encrypt0r/compare/v3.11.19...v3.11.20) (2023-04-10)

### Chores

- **deps:** lock file maintenance ([6ca404b](https://github.com/kunalnagar/encrypt0r/commit/6ca404b930c35a8abd3df9fe462c5e5c567601f4))

### [3.11.19](https://github.com/kunalnagar/encrypt0r/compare/v3.11.18...v3.11.19) (2023-04-01)

### Chores

- **deps:** update dependency @xmldom/xmldom to v0.8.7 ([#190](https://github.com/kunalnagar/encrypt0r/issues/190)) ([d88bd53](https://github.com/kunalnagar/encrypt0r/commit/d88bd53593e04cf4e6487fe46215d04725f759db))

### [3.11.18](https://github.com/kunalnagar/encrypt0r/compare/v3.11.17...v3.11.18) (2023-03-27)

### Chores

- **deps:** update dependency @xmldom/xmldom to v0.7.7 [security] ([#189](https://github.com/kunalnagar/encrypt0r/issues/189)) ([022f505](https://github.com/kunalnagar/encrypt0r/commit/022f505086c0f7b14823bfdcc2eb061e40eaf9af))

### [3.11.17](https://github.com/kunalnagar/encrypt0r/compare/v3.11.16...v3.11.17) (2023-03-26)

### Chores

- **deps:** replace dependency xmldom with @xmldom/xmldom 0.7.5 [security] ([#188](https://github.com/kunalnagar/encrypt0r/issues/188)) ([d7ec785](https://github.com/kunalnagar/encrypt0r/commit/d7ec785cfab45cc74463a1da2d5008b7a5aec5a4))

### [3.11.16](https://github.com/kunalnagar/encrypt0r/compare/v3.11.15...v3.11.16) (2023-03-20)

### Chores

- **deps:** lock file maintenance ([6807ee9](https://github.com/kunalnagar/encrypt0r/commit/6807ee9fa9add6e66b9dc48e9815042a81c6d12c))

### [3.11.15](https://github.com/kunalnagar/encrypt0r/compare/v3.11.14...v3.11.15) (2023-03-06)

### Chores

- **deps:** lock file maintenance ([0fdfec2](https://github.com/kunalnagar/encrypt0r/commit/0fdfec279ebb23f3d418764f4df973f0302bafef))

### [3.11.14](https://github.com/kunalnagar/encrypt0r/compare/v3.11.13...v3.11.14) (2023-02-27)

### Chores

- **deps:** lock file maintenance ([667a47c](https://github.com/kunalnagar/encrypt0r/commit/667a47c0abb91def3c62fc57de47a8e6ba40ca49))

### [3.11.13](https://github.com/kunalnagar/encrypt0r/compare/v3.11.12...v3.11.13) (2023-02-20)

### Chores

- **deps:** lock file maintenance ([ad0a44f](https://github.com/kunalnagar/encrypt0r/commit/ad0a44ff98af16db1b8536eea0b70efdccccc41d))

### [3.11.12](https://github.com/kunalnagar/encrypt0r/compare/v3.11.11...v3.11.12) (2023-02-06)

### Chores

- **deps:** lock file maintenance ([ad6d3f1](https://github.com/kunalnagar/encrypt0r/commit/ad6d3f15aba5282c15b1f163cddacc9d215ed9c4))

### [3.11.11](https://github.com/kunalnagar/encrypt0r/compare/v3.11.10...v3.11.11) (2023-01-30)

### Chores

- **deps:** lock file maintenance ([b7d69ff](https://github.com/kunalnagar/encrypt0r/commit/b7d69ff815d36b85a50ed38a739c5d2c05f2b08f))

### [3.11.10](https://github.com/kunalnagar/encrypt0r/compare/v3.11.9...v3.11.10) (2023-01-16)

### Chores

- **deps:** lock file maintenance ([adfb34a](https://github.com/kunalnagar/encrypt0r/commit/adfb34a45bae6e334fb02f0ff698541ad1477eca))

### [3.11.9](https://github.com/kunalnagar/encrypt0r/compare/v3.11.8...v3.11.9) (2023-01-14)

### Chores

- **deps:** lock file maintenance ([9174726](https://github.com/kunalnagar/encrypt0r/commit/917472619ca202f0eb864f57a667aba2a248c2d6))

### [3.11.8](https://github.com/kunalnagar/encrypt0r/compare/v3.11.7...v3.11.8) (2023-01-02)

### Chores

- **deps:** lock file maintenance ([#184](https://github.com/kunalnagar/encrypt0r/issues/184)) ([0aa483c](https://github.com/kunalnagar/encrypt0r/commit/0aa483cf0f034f5746fbbae4c5fcbfe4b474c6f9))

### [3.11.7](https://github.com/kunalnagar/encrypt0r/compare/v3.11.6...v3.11.7) (2023-01-02)

### Chores

- **deps:** update babel monorepo ([#186](https://github.com/kunalnagar/encrypt0r/issues/186)) ([f02e864](https://github.com/kunalnagar/encrypt0r/commit/f02e8647650da7cbba5c016ee8b3c18567feb072))
- **deps:** update dependency @types/jquery to v3.5.16 ([#185](https://github.com/kunalnagar/encrypt0r/issues/185)) ([a3c0784](https://github.com/kunalnagar/encrypt0r/commit/a3c0784443e897636f8b6c083e5a7884aab3443b))

### [3.11.6](https://github.com/kunalnagar/encrypt0r/compare/v3.11.5...v3.11.6) (2022-12-23)

### Chores

- **deps:** lock file maintenance ([#183](https://github.com/kunalnagar/encrypt0r/issues/183)) ([bf460e9](https://github.com/kunalnagar/encrypt0r/commit/bf460e9c681bcb32d6e3fae04c66a26c733fb724))

### [3.11.5](https://github.com/kunalnagar/encrypt0r/compare/v3.11.4...v3.11.5) (2022-12-10)

### Chores

- **deps:** lock file maintenance ([#182](https://github.com/kunalnagar/encrypt0r/issues/182)) ([ef87d41](https://github.com/kunalnagar/encrypt0r/commit/ef87d41b97885b44de2f3e99ffc997323aa6540d))

### [3.11.4](https://github.com/kunalnagar/encrypt0r/compare/v3.11.3...v3.11.4) (2022-12-08)

### Chores

- Upgrade Ubuntu image in actions and node version to 16.18.1 ([#167](https://github.com/kunalnagar/encrypt0r/issues/167)) ([639bb21](https://github.com/kunalnagar/encrypt0r/commit/639bb215ba157e4e78c05e02a4ea1ba7dd3cc5a9))

### [3.11.3](https://github.com/kunalnagar/encrypt0r/compare/v3.11.2...v3.11.3) (2022-12-03)

### Bug Fixes

- **deps:** update dependency electron to v18.3.15 ([#181](https://github.com/kunalnagar/encrypt0r/issues/181)) ([87c3f64](https://github.com/kunalnagar/encrypt0r/commit/87c3f64f0581b9ae1ef6bf83b9137a462a5a4a7c))

### Chores

- **deps:** lock file maintenance ([#179](https://github.com/kunalnagar/encrypt0r/issues/179)) ([92e4b08](https://github.com/kunalnagar/encrypt0r/commit/92e4b0854ad25f6aa47ed3f8c978112dad60fc5f))
- **deps:** update semantic-release monorepo ([#180](https://github.com/kunalnagar/encrypt0r/issues/180)) ([6bea2b9](https://github.com/kunalnagar/encrypt0r/commit/6bea2b9c78037d00c6de14d08e1f5e668da45116))

### [3.11.2](https://github.com/kunalnagar/encrypt0r/compare/v3.11.1...v3.11.2) (2022-11-27)

### Chores

- **deps:** lock file maintenance ([#178](https://github.com/kunalnagar/encrypt0r/issues/178)) ([ec8557c](https://github.com/kunalnagar/encrypt0r/commit/ec8557c77df926c6aec29e87dc00820f2af45763))

### [3.11.1](https://github.com/kunalnagar/encrypt0r/compare/v3.11.0...v3.11.1) (2022-11-12)

### Chores

- **deps:** update dependency electron-packager to v17.1.1 ([#176](https://github.com/kunalnagar/encrypt0r/issues/176)) ([d57d8fb](https://github.com/kunalnagar/encrypt0r/commit/d57d8fb960141a0672f1d4c1863d31f7ec9b0534))

## [3.11.0](https://github.com/kunalnagar/encrypt0r/compare/v3.10.25...v3.11.0) (2022-11-12)

### Features

- Organize build files + Updates ([#169](https://github.com/kunalnagar/encrypt0r/issues/169)) ([7f94cf3](https://github.com/kunalnagar/encrypt0r/commit/7f94cf38dacfc9833df989ba44bd95e2212aa8ac))

### [3.10.25](https://github.com/kunalnagar/encrypt0r/compare/v3.10.24...v3.10.25) (2022-11-12)

### Chores

- **deps:** lock file maintenance ([#174](https://github.com/kunalnagar/encrypt0r/issues/174)) ([d065b23](https://github.com/kunalnagar/encrypt0r/commit/d065b23ac37c089183af3dec7afb60e21591d6ba))

### [3.10.24](https://github.com/kunalnagar/encrypt0r/compare/v3.10.23...v3.10.24) (2022-11-11)

### Bug Fixes

- **deps:** update dependency electron to v18 [security] ([#175](https://github.com/kunalnagar/encrypt0r/issues/175)) ([4f19b58](https://github.com/kunalnagar/encrypt0r/commit/4f19b58554115863cb62e5b9b08838e488171050))

### [3.10.23](https://github.com/kunalnagar/encrypt0r/compare/v3.10.22...v3.10.23) (2022-11-04)

### Chores

- **deps:** lock file maintenance ([#170](https://github.com/kunalnagar/encrypt0r/issues/170)) ([37dd687](https://github.com/kunalnagar/encrypt0r/commit/37dd687e9145184cd31e1e2a811544a02466420c))
- **deps:** update dependency node-sass to v7.0.3 ([#171](https://github.com/kunalnagar/encrypt0r/issues/171)) ([c9e0341](https://github.com/kunalnagar/encrypt0r/commit/c9e0341dc54b3bbbec1eac0f9abf115b08fb527c))
- **deps:** update semantic-release monorepo ([#172](https://github.com/kunalnagar/encrypt0r/issues/172)) ([4388a7a](https://github.com/kunalnagar/encrypt0r/commit/4388a7ad40ea479217b303ac9800afc49c1349ad))

### [3.10.22](https://github.com/kunalnagar/encrypt0r/compare/v3.10.21...v3.10.22) (2022-10-29)

### Chores

- **deps:** lock file maintenance ([#166](https://github.com/kunalnagar/encrypt0r/issues/166)) ([9b3af49](https://github.com/kunalnagar/encrypt0r/commit/9b3af49d678c39acc8102006894d048be59ded0c))

### [3.10.21](https://github.com/kunalnagar/encrypt0r/compare/v3.10.20...v3.10.21) (2022-10-23)

### Chores

- **deps:** Upgrade electron-packager version ([#165](https://github.com/kunalnagar/encrypt0r/issues/165)) ([2144ec8](https://github.com/kunalnagar/encrypt0r/commit/2144ec8cfc216de7a9ac35b895e7046ca596bf33))

### [3.10.20](https://github.com/kunalnagar/encrypt0r/compare/v3.10.19...v3.10.20) (2022-10-17)

### Chores

- **deps:** lock file maintenance ([#164](https://github.com/kunalnagar/encrypt0r/issues/164)) ([27136ad](https://github.com/kunalnagar/encrypt0r/commit/27136adfc185a4b3952179ecfa4e7c07cea817d2))

### [3.10.19](https://github.com/kunalnagar/encrypt0r/compare/v3.10.18...v3.10.19) (2022-10-10)

### Chores

- **deps:** lock file maintenance ([#163](https://github.com/kunalnagar/encrypt0r/issues/163)) ([9186372](https://github.com/kunalnagar/encrypt0r/commit/9186372640356c1e2aaea7e2e8539d2815852380))

### [3.10.18](https://github.com/kunalnagar/encrypt0r/compare/v3.10.17...v3.10.18) (2022-10-05)

### Bug Fixes

- Remove CI for PR title ([e2509ed](https://github.com/kunalnagar/encrypt0r/commit/e2509ed449924809bba4bdc4c09869f105773136))

### [3.10.17](https://github.com/kunalnagar/encrypt0r/compare/v3.10.16...v3.10.17) (2022-10-05)

### Chores

- **deps:** lock file maintenance ([#160](https://github.com/kunalnagar/encrypt0r/issues/160)) ([12f5596](https://github.com/kunalnagar/encrypt0r/commit/12f55963c33b779428208d09faf06ce9ceef1e3e))
- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.78 ([#161](https://github.com/kunalnagar/encrypt0r/issues/161)) ([f21339f](https://github.com/kunalnagar/encrypt0r/commit/f21339ff3212575277815e615ee801879875d277))

### [3.10.16](https://github.com/kunalnagar/encrypt0r/compare/v3.10.15...v3.10.16) (2022-08-06)

### Chores

- **deps:** lock file maintenance ([#155](https://github.com/kunalnagar/encrypt0r/issues/155)) ([c880c97](https://github.com/kunalnagar/encrypt0r/commit/c880c974786368e119948c6b39fcfbb373d10e34))

### [3.10.15](https://github.com/kunalnagar/encrypt0r/compare/v3.10.14...v3.10.15) (2022-08-01)

### Chores

- **deps:** update babel monorepo to v7.18.9 ([#158](https://github.com/kunalnagar/encrypt0r/issues/158)) ([facc22d](https://github.com/kunalnagar/encrypt0r/commit/facc22d76c63322cbab5e7c1f488287782c388a0))
- **deps:** update dependency @semantic-release/github to v8.0.5 ([#159](https://github.com/kunalnagar/encrypt0r/issues/159)) ([c7cbe1b](https://github.com/kunalnagar/encrypt0r/commit/c7cbe1b631a954d50d7cf580ce26b3909e681a76))

### [3.10.14](https://github.com/kunalnagar/encrypt0r/compare/v3.10.13...v3.10.14) (2022-07-03)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.76 ([#156](https://github.com/kunalnagar/encrypt0r/issues/156)) ([3b62bae](https://github.com/kunalnagar/encrypt0r/commit/3b62bae1ba3c1fd61876cdb213246b75dd8e9014))

### [3.10.13](https://github.com/kunalnagar/encrypt0r/compare/v3.10.12...v3.10.13) (2022-07-03)

### Chores

- **deps:** update babel monorepo ([#157](https://github.com/kunalnagar/encrypt0r/issues/157)) ([038fb24](https://github.com/kunalnagar/encrypt0r/commit/038fb242591af4b108a73416cf994853856f2729))

### [3.10.12](https://github.com/kunalnagar/encrypt0r/compare/v3.10.11...v3.10.12) (2022-06-27)

### Bug Fixes

- **deps:** update dependency electron to v17.2.0 [security] ([#153](https://github.com/kunalnagar/encrypt0r/issues/153)) ([259f0fe](https://github.com/kunalnagar/encrypt0r/commit/259f0feefda55ebc3d0677f4756660862b469764))

### Chores

- **deps:** lock file maintenance ([#154](https://github.com/kunalnagar/encrypt0r/issues/154)) ([e0acd26](https://github.com/kunalnagar/encrypt0r/commit/e0acd26fa34d3a92027fc15d9c4fe5a630c5bfaa))

### [3.10.11](https://github.com/kunalnagar/encrypt0r/compare/v3.10.10...v3.10.11) (2022-06-15)

### Chores

- **deps:** lock file maintenance ([#152](https://github.com/kunalnagar/encrypt0r/issues/152)) ([1c59353](https://github.com/kunalnagar/encrypt0r/commit/1c59353b0dfc8d97f42c275d939029815826bfb8))

### [3.10.10](https://github.com/kunalnagar/encrypt0r/compare/v3.10.9...v3.10.10) (2022-06-12)

### Chores

- **deps:** lock file maintenance ([#150](https://github.com/kunalnagar/encrypt0r/issues/150)) ([92dc973](https://github.com/kunalnagar/encrypt0r/commit/92dc973b45762641f1cd57f1447ca473eb731b64))
- **deps:** update dependency semantic-release to v19.0.3 [security] ([#151](https://github.com/kunalnagar/encrypt0r/issues/151)) ([29e2c60](https://github.com/kunalnagar/encrypt0r/commit/29e2c60913c1c898dcd8fd0f1a13d4a1e51d6303))

### [3.10.9](https://github.com/kunalnagar/encrypt0r/compare/v3.10.8...v3.10.9) (2022-06-04)

### Chores

- **deps:** lock file maintenance ([#146](https://github.com/kunalnagar/encrypt0r/issues/146)) ([3cf21eb](https://github.com/kunalnagar/encrypt0r/commit/3cf21eb74c33265cb39e312dcfb3954c77e64b48))
- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.72 ([#148](https://github.com/kunalnagar/encrypt0r/issues/148)) ([b0417f2](https://github.com/kunalnagar/encrypt0r/commit/b0417f2a8a6e26fb8e6c68a1cb181efccfd8144e))
- **deps:** update dependency grunt to v1.5.3 [security] ([#147](https://github.com/kunalnagar/encrypt0r/issues/147)) ([01bd5e5](https://github.com/kunalnagar/encrypt0r/commit/01bd5e5ed29c16b58e8b5a3b5ff7cfdaffc7e53b))
- **deps:** update kunalnagarco/action-semantic-pr action to v1.4.9 ([#149](https://github.com/kunalnagar/encrypt0r/issues/149)) ([3458e49](https://github.com/kunalnagar/encrypt0r/commit/3458e49cee5768d1e2cbe3d0b8aae13a9a5d8e1c))

### [3.10.8](https://github.com/kunalnagar/encrypt0r/compare/v3.10.7...v3.10.8) (2022-05-07)

### Chores

- **deps:** update dependency electron-packager to v15.5.1 ([#144](https://github.com/kunalnagar/encrypt0r/issues/144)) ([56b1595](https://github.com/kunalnagar/encrypt0r/commit/56b1595559c1919fe1a474c6133727fd77718b73))

### [3.10.7](https://github.com/kunalnagar/encrypt0r/compare/v3.10.6...v3.10.7) (2022-05-02)

### Chores

- **deps:** lock file maintenance ([#140](https://github.com/kunalnagar/encrypt0r/issues/140)) ([877c9ce](https://github.com/kunalnagar/encrypt0r/commit/877c9cef6ddc23e2a63302ace50b667993334ff4))

### [3.10.6](https://github.com/kunalnagar/encrypt0r/compare/v3.10.5...v3.10.6) (2022-05-02)

### Chores

- **deps:** update babel monorepo ([#143](https://github.com/kunalnagar/encrypt0r/issues/143)) ([e9260fc](https://github.com/kunalnagar/encrypt0r/commit/e9260fc929000afbba603ca800c0bc1cea1ee85c))
- **deps:** update dependency eslint to v8.14.0 ([#145](https://github.com/kunalnagar/encrypt0r/issues/145)) ([27bf4dd](https://github.com/kunalnagar/encrypt0r/commit/27bf4dd63ec81eade324c8ffe446478f754e7884))
- **deps:** update dependency grunt to v1.5.2 [security] ([#141](https://github.com/kunalnagar/encrypt0r/issues/141)) ([f6e3002](https://github.com/kunalnagar/encrypt0r/commit/f6e30023a60aab8f9f4a2d324f78e498e81b795e))
- **deps:** update kunalnagarco/action-semantic-pr action to v1.4.7 ([#142](https://github.com/kunalnagar/encrypt0r/issues/142)) ([44eb24e](https://github.com/kunalnagar/encrypt0r/commit/44eb24e3191268665298d13c2c2e8e562dbb5db5))

### [3.10.5](https://github.com/kunalnagar/encrypt0r/compare/v3.10.4...v3.10.5) (2022-04-18)

### Chores

- **deps:** lock file maintenance ([#137](https://github.com/kunalnagar/encrypt0r/issues/137)) ([60ed5ab](https://github.com/kunalnagar/encrypt0r/commit/60ed5abd0e5cd9b99273355bba825954a4e6b73c))
- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.69 ([#138](https://github.com/kunalnagar/encrypt0r/issues/138)) ([5a3dd19](https://github.com/kunalnagar/encrypt0r/commit/5a3dd194bb1088a647ae6a7a1399b12bff6d8e02))
- **deps:** update dependency @semantic-release/github to v8.0.4 ([#139](https://github.com/kunalnagar/encrypt0r/issues/139)) ([87cf71b](https://github.com/kunalnagar/encrypt0r/commit/87cf71b3502a116c29e6cd5522fc661568d0c6c4))

### [3.10.4](https://github.com/kunalnagar/encrypt0r/compare/v3.10.3...v3.10.4) (2022-03-20)

### Chores

- **deps:** lock file maintenance ([#136](https://github.com/kunalnagar/encrypt0r/issues/136)) ([366c77b](https://github.com/kunalnagar/encrypt0r/commit/366c77b1e8b37be7a7b7adef03f238a5da4c87c2))

### [3.10.3](https://github.com/kunalnagar/encrypt0r/compare/v3.10.2...v3.10.3) (2022-03-07)

### Chores

- **deps:** lock file maintenance ([#133](https://github.com/kunalnagar/encrypt0r/issues/133)) ([98e8e2f](https://github.com/kunalnagar/encrypt0r/commit/98e8e2f59b8dc2d4fd244d84147dfa0ddbdb831b))
- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.65 ([#134](https://github.com/kunalnagar/encrypt0r/issues/134)) ([94384dc](https://github.com/kunalnagar/encrypt0r/commit/94384dca32b0bbfbf4964fe539a5cbd0389604de))
- **deps:** update dependency @types/jquery to v3.5.14 ([#135](https://github.com/kunalnagar/encrypt0r/issues/135)) ([414c1e3](https://github.com/kunalnagar/encrypt0r/commit/414c1e38985feccd88cec5c18740c5f372f59654))

### [3.10.2](https://github.com/kunalnagar/encrypt0r/compare/v3.10.1...v3.10.2) (2022-02-15)

### Bug Fixes

- **deps:** update dependency electron to v17 ([#132](https://github.com/kunalnagar/encrypt0r/issues/132)) ([2b1d9df](https://github.com/kunalnagar/encrypt0r/commit/2b1d9df9e6e9778d52e64321ded5324fd9030b61))

### [3.10.1](https://github.com/kunalnagar/encrypt0r/compare/v3.10.0...v3.10.1) (2022-02-07)

### Chores

- **deps:** lock file maintenance ([#129](https://github.com/kunalnagar/encrypt0r/issues/129)) ([db1bf96](https://github.com/kunalnagar/encrypt0r/commit/db1bf964db8ba3095a8c2b46880ce32768df1444))
- **deps:** update kunalnagarco/action-semantic-pr action to v1.4.2 ([#131](https://github.com/kunalnagar/encrypt0r/issues/131)) ([06553cc](https://github.com/kunalnagar/encrypt0r/commit/06553cc6826daa3d0cd35f699aea826525e70a7b))
- **deps:** update typescript-eslint monorepo to v5.10.2 ([#130](https://github.com/kunalnagar/encrypt0r/issues/130)) ([400c844](https://github.com/kunalnagar/encrypt0r/commit/400c844404b263c26ac3d9cdf842cb9eb36d31e8))

## [3.10.0](https://github.com/kunalnagar/encrypt0r/compare/v3.9.7...v3.10.0) (2022-01-29)

### Features

- Upgrade node LTS and other dependencies ([#127](https://github.com/kunalnagar/encrypt0r/issues/127)) ([f71870f](https://github.com/kunalnagar/encrypt0r/commit/f71870feefd47f7ef0861f57327dab0d1fba92f8))

### [3.9.7](https://github.com/kunalnagar/encrypt0r/compare/v3.9.6...v3.9.7) (2022-01-29)

### Chores

- **deps:** lock file maintenance ([#126](https://github.com/kunalnagar/encrypt0r/issues/126)) ([832d6c1](https://github.com/kunalnagar/encrypt0r/commit/832d6c1128e53f5f94dbac052a0e2e2a22969fa7))

### [3.9.6](https://github.com/kunalnagar/encrypt0r/compare/v3.9.5...v3.9.6) (2022-01-18)

### Chores

- **deps:** lock file maintenance ([#125](https://github.com/kunalnagar/encrypt0r/issues/125)) ([84c1085](https://github.com/kunalnagar/encrypt0r/commit/84c1085f0b8e2c23b7ef1bd804204241cbe045af))

### [3.9.5](https://github.com/kunalnagar/encrypt0r/compare/v3.9.4...v3.9.5) (2022-01-06)

### Chores

- **deps:** lock file maintenance ([#124](https://github.com/kunalnagar/encrypt0r/issues/124)) ([7b575af](https://github.com/kunalnagar/encrypt0r/commit/7b575afdb9b7830c23894b0034e089658b0919cc))

### [3.9.4](https://github.com/kunalnagar/encrypt0r/compare/v3.9.3...v3.9.4) (2022-01-06)

### Chores

- **deps:** update dependency @babel/core to v7.16.7 ([#122](https://github.com/kunalnagar/encrypt0r/issues/122)) ([35a5199](https://github.com/kunalnagar/encrypt0r/commit/35a51993c78f6f419ef453a5a683ba5de0af9176))
- **deps:** update dependency conventional-changelog-conventionalcommits to v4.6.3 ([#123](https://github.com/kunalnagar/encrypt0r/issues/123)) ([2e3824a](https://github.com/kunalnagar/encrypt0r/commit/2e3824a41f87ed6156b8c3c6c122f1d7f480ba54))

### [3.9.3](https://github.com/kunalnagar/encrypt0r/compare/v3.9.2...v3.9.3) (2021-12-30)

### Chores

- **deps:** lock file maintenance ([#121](https://github.com/kunalnagar/encrypt0r/issues/121)) ([49c0c26](https://github.com/kunalnagar/encrypt0r/commit/49c0c26b3dbb25248c14dff446a90b0c6bce8d0c))

### [3.9.2](https://github.com/kunalnagar/encrypt0r/compare/v3.9.1...v3.9.2) (2021-12-24)

### Chores

- **deps:** update babel monorepo to v7.16.5 ([#115](https://github.com/kunalnagar/encrypt0r/issues/115)) ([0f7aaea](https://github.com/kunalnagar/encrypt0r/commit/0f7aaea6d2be09e26ac980e7189a23702a169570))
- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.61 ([#116](https://github.com/kunalnagar/encrypt0r/issues/116)) ([59294a7](https://github.com/kunalnagar/encrypt0r/commit/59294a75565c206b02821c8a1f8baacb908cca74))
- **deps:** update dependency @types/jquery to v3.5.11 ([#117](https://github.com/kunalnagar/encrypt0r/issues/117)) ([1bd4749](https://github.com/kunalnagar/encrypt0r/commit/1bd474908cde5098f627d7ddacaeb6328a207f0b))
- **deps:** update dependency eslint-plugin-import to v2.25.3 ([#118](https://github.com/kunalnagar/encrypt0r/issues/118)) ([8bc9e3e](https://github.com/kunalnagar/encrypt0r/commit/8bc9e3e943fb77be6f46a347e16205871f9c5ca4))

### [3.9.1](https://github.com/kunalnagar/encrypt0r/compare/v3.9.0...v3.9.1) (2021-12-20)

### Chores

- **deps:** lock file maintenance ([#114](https://github.com/kunalnagar/encrypt0r/issues/114)) ([80c2ab6](https://github.com/kunalnagar/encrypt0r/commit/80c2ab6ea6db8b411a7cf6c7402e3c129bdf3272))

## [3.9.0](https://github.com/kunalnagar/encrypt0r/compare/v3.8.197...v3.9.0) (2021-12-14)

### Features

- Change transform to \_transform in Vector ([#119](https://github.com/kunalnagar/encrypt0r/issues/119)) ([5b32850](https://github.com/kunalnagar/encrypt0r/commit/5b32850d5b22f3fd4701e743f2c878dd6b32d58a))

### [3.8.197](https://github.com/kunalnagar/encrypt0r/compare/v3.8.196...v3.8.197) (2021-11-21)

### Chores

- **deps:** lock file maintenance ([#113](https://github.com/kunalnagar/encrypt0r/issues/113)) ([31d1554](https://github.com/kunalnagar/encrypt0r/commit/31d1554cf587e6b803c68d535d0779fbdcfb7f0e))

### [3.8.196](https://github.com/kunalnagar/encrypt0r/compare/v3.8.195...v3.8.196) (2021-11-06)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.76 ([4ae2dd3](https://github.com/kunalnagar/encrypt0r/commit/4ae2dd30edb26913101c15749d24869cad94a0b8))

### [3.8.195](https://github.com/kunalnagar/encrypt0r/compare/v3.8.194...v3.8.195) (2021-10-31)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.75 ([5da5b46](https://github.com/kunalnagar/encrypt0r/commit/5da5b46994ba1efab275d7d59293553ea9768f58))

### [3.8.194](https://github.com/kunalnagar/encrypt0r/compare/v3.8.193...v3.8.194) (2021-10-31)

### Chores

- **deps:** update babel monorepo to v7.16.0 ([773bb29](https://github.com/kunalnagar/encrypt0r/commit/773bb297b92ab3fbae40edd02669dc867a64bdf4))

### [3.8.193](https://github.com/kunalnagar/encrypt0r/compare/v3.8.192...v3.8.193) (2021-10-30)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.73 ([5261016](https://github.com/kunalnagar/encrypt0r/commit/5261016dc7f554f2a207cf77a31555ec8da5e904))

### [3.8.192](https://github.com/kunalnagar/encrypt0r/compare/v3.8.191...v3.8.192) (2021-10-30)

### Chores

- **deps:** update dependency lint-staged to v11.2.6 ([74f20ce](https://github.com/kunalnagar/encrypt0r/commit/74f20ce734f6a59406a866678695360205323652))

### [3.8.191](https://github.com/kunalnagar/encrypt0r/compare/v3.8.190...v3.8.191) (2021-10-30)

### Chores

- **deps:** update dependency @types/yargs to v17.0.5 ([24c45e1](https://github.com/kunalnagar/encrypt0r/commit/24c45e100bee9c745411b2c239462c620948d4d1))

### [3.8.190](https://github.com/kunalnagar/encrypt0r/compare/v3.8.189...v3.8.190) (2021-10-30)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.60 ([096b1de](https://github.com/kunalnagar/encrypt0r/commit/096b1de2004c8cfccacdef5eda75d209f05dcfb0))

### [3.8.189](https://github.com/kunalnagar/encrypt0r/compare/v3.8.188...v3.8.189) (2021-10-30)

### Chores

- **deps:** update dependency @types/node to v14.17.32 ([1e66630](https://github.com/kunalnagar/encrypt0r/commit/1e66630ca0faa8c75fe97aad463f9b1c4e717f05))

### [3.8.188](https://github.com/kunalnagar/encrypt0r/compare/v3.8.187...v3.8.188) (2021-10-24)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.72 ([3498a9e](https://github.com/kunalnagar/encrypt0r/commit/3498a9e693c1cf10bbc102bb435afcfcb41226ed))

### [3.8.187](https://github.com/kunalnagar/encrypt0r/compare/v3.8.186...v3.8.187) (2021-10-24)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.59 ([9cf0122](https://github.com/kunalnagar/encrypt0r/commit/9cf0122a5b0a3c77626a57231436cc47ff357064))

### [3.8.186](https://github.com/kunalnagar/encrypt0r/compare/v3.8.185...v3.8.186) (2021-10-24)

### Chores

- **deps:** lock file maintenance ([#108](https://github.com/kunalnagar/encrypt0r/issues/108)) ([842a812](https://github.com/kunalnagar/encrypt0r/commit/842a812d0b059471832eac35a1d64b74251ba288))

### [3.8.185](https://github.com/kunalnagar/encrypt0r/compare/v3.8.184...v3.8.185) (2021-10-24)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.71 ([908b98c](https://github.com/kunalnagar/encrypt0r/commit/908b98c5df83a940ec608d91fb7ab580d79d6929))

### [3.8.184](https://github.com/kunalnagar/encrypt0r/compare/v3.8.183...v3.8.184) (2021-10-24)

### Chores

- **deps:** update dependency @types/node to v14.17.29 ([402de0a](https://github.com/kunalnagar/encrypt0r/commit/402de0ab200d10fe35add0f3e7c1785e3b000528))

### [3.8.183](https://github.com/kunalnagar/encrypt0r/compare/v3.8.182...v3.8.183) (2021-10-24)

### Chores

- **deps:** update dependency @types/jquery to v3.5.8 ([2e06001](https://github.com/kunalnagar/encrypt0r/commit/2e06001a3a51adc7309c68d89b48b232ac58b11f))

### [3.8.182](https://github.com/kunalnagar/encrypt0r/compare/v3.8.181...v3.8.182) (2021-10-24)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.58 ([0a4a20e](https://github.com/kunalnagar/encrypt0r/commit/0a4a20e7e70c8084243c37f381cf461bc33d69f9))

### [3.8.181](https://github.com/kunalnagar/encrypt0r/compare/v3.8.180...v3.8.181) (2021-10-23)

### Chores

- **deps:** update dependency lint-staged to v11.2.4 ([d442f65](https://github.com/kunalnagar/encrypt0r/commit/d442f656e9e202e00e359586ebd97e98d0037263))

### [3.8.180](https://github.com/kunalnagar/encrypt0r/compare/v3.8.179...v3.8.180) (2021-10-18)

### Chores

- **deps:** lock file maintenance ([#105](https://github.com/kunalnagar/encrypt0r/issues/105)) ([2c5bec5](https://github.com/kunalnagar/encrypt0r/commit/2c5bec57c3ee92106bdee712458e98f6d800763d))

### [3.8.179](https://github.com/kunalnagar/encrypt0r/compare/v3.8.178...v3.8.179) (2021-10-16)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.25.2 ([bee6496](https://github.com/kunalnagar/encrypt0r/commit/bee6496c130bd65cbb32a32fb6af49156b3cf9c7))

### [3.8.178](https://github.com/kunalnagar/encrypt0r/compare/v3.8.177...v3.8.178) (2021-10-16)

### Bug Fixes

- **deps:** update dependency electron to v12.2.2 ([a0e2491](https://github.com/kunalnagar/encrypt0r/commit/a0e24918280038ed2045114faa817d43fcc2f4b5))

### [3.8.177](https://github.com/kunalnagar/encrypt0r/compare/v3.8.176...v3.8.177) (2021-10-16)

### Chores

- **deps:** update node.js to v14.18.1 ([ac68b97](https://github.com/kunalnagar/encrypt0r/commit/ac68b970772d2136302bb005c799e47b791ac622))

### [3.8.176](https://github.com/kunalnagar/encrypt0r/compare/v3.8.175...v3.8.176) (2021-10-16)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.68 ([1e6451d](https://github.com/kunalnagar/encrypt0r/commit/1e6451dd7ce6e4e17c1d848b7e9b0525a23fd8bc))

### [3.8.175](https://github.com/kunalnagar/encrypt0r/compare/v3.8.174...v3.8.175) (2021-10-16)

### Chores

- **deps:** update dependency typescript to v4.4.4 ([bb417ea](https://github.com/kunalnagar/encrypt0r/commit/bb417ea0d23a924c89448912e9d50b3f35221c68))

### [3.8.174](https://github.com/kunalnagar/encrypt0r/compare/v3.8.173...v3.8.174) (2021-10-16)

### Chores

- **deps:** update dependency @types/yargs to v17.0.4 ([b0a5c90](https://github.com/kunalnagar/encrypt0r/commit/b0a5c908ac2070bc5543c7b4739bb9620ade6c2f))

### [3.8.173](https://github.com/kunalnagar/encrypt0r/compare/v3.8.172...v3.8.173) (2021-10-16)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.56 ([6413ea5](https://github.com/kunalnagar/encrypt0r/commit/6413ea51dc9ffe4b11f1767049f3933fa1dcfd2e))

### [3.8.172](https://github.com/kunalnagar/encrypt0r/compare/v3.8.171...v3.8.172) (2021-10-16)

### Chores

- **deps:** update dependency @types/jquery to v3.5.7 ([5a7a2d2](https://github.com/kunalnagar/encrypt0r/commit/5a7a2d2b0201500d2999f6d4a8b765e8f0b5f1b2))

### [3.8.171](https://github.com/kunalnagar/encrypt0r/compare/v3.8.170...v3.8.171) (2021-10-10)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.55 ([4888d08](https://github.com/kunalnagar/encrypt0r/commit/4888d08665324e8cc97aed21318225b65fb818f1))

### [3.8.170](https://github.com/kunalnagar/encrypt0r/compare/v3.8.169...v3.8.170) (2021-10-10)

### Chores

- **deps:** update dependency lint-staged to v11.2.3 ([7f86213](https://github.com/kunalnagar/encrypt0r/commit/7f8621315f5ca1cf40a6cd91f21f90bbf6b55d82))

### [3.8.169](https://github.com/kunalnagar/encrypt0r/compare/v3.8.168...v3.8.169) (2021-10-10)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.66 ([d286e00](https://github.com/kunalnagar/encrypt0r/commit/d286e00f1012ba72c983bfd904fbdeb1e9b1fc47))

### [3.8.168](https://github.com/kunalnagar/encrypt0r/compare/v3.8.167...v3.8.168) (2021-10-10)

### Chores

- **deps:** update typescript-eslint monorepo to v4.33.0 ([6b7e570](https://github.com/kunalnagar/encrypt0r/commit/6b7e570243c17e1752f9e6768d0f6106485b6b36))

### [3.8.167](https://github.com/kunalnagar/encrypt0r/compare/v3.8.166...v3.8.167) (2021-10-09)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.54 ([82f5e58](https://github.com/kunalnagar/encrypt0r/commit/82f5e587520482d246f56a22f19e313aa648914e))

### [3.8.166](https://github.com/kunalnagar/encrypt0r/compare/v3.8.165...v3.8.166) (2021-10-09)

### Chores

- **deps:** update dependency lint-staged to v11.2.2 ([b4161c8](https://github.com/kunalnagar/encrypt0r/commit/b4161c8d35a829764ace8fe06c46eb524e97325c))

### [3.8.165](https://github.com/kunalnagar/encrypt0r/compare/v3.8.164...v3.8.165) (2021-10-09)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.64 ([2dd237a](https://github.com/kunalnagar/encrypt0r/commit/2dd237a52ca3ddd09cbd3057ba98dd1f13b776d6))

### [3.8.164](https://github.com/kunalnagar/encrypt0r/compare/v3.8.163...v3.8.164) (2021-10-09)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.53 ([78b6f2c](https://github.com/kunalnagar/encrypt0r/commit/78b6f2c1d18337746a3c91675a123f12e08606eb))

### [3.8.163](https://github.com/kunalnagar/encrypt0r/compare/v3.8.162...v3.8.163) (2021-10-09)

### Chores

- **deps:** update dependency @types/node to v14.17.21 ([8b37d91](https://github.com/kunalnagar/encrypt0r/commit/8b37d91d26acf2a5658f55698a2de2636efedc43))

### [3.8.162](https://github.com/kunalnagar/encrypt0r/compare/v3.8.161...v3.8.162) (2021-10-09)

### Chores

- **deps:** update babel monorepo to v7.15.8 ([c2500de](https://github.com/kunalnagar/encrypt0r/commit/c2500def5117c8089a0e04722cd1c802dc92644d))

### [3.8.161](https://github.com/kunalnagar/encrypt0r/compare/v3.8.160...v3.8.161) (2021-10-03)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.62 ([787cd54](https://github.com/kunalnagar/encrypt0r/commit/787cd541c8713cb1f5414358b24858dd01e1c058))

### [3.8.160](https://github.com/kunalnagar/encrypt0r/compare/v3.8.159...v3.8.160) (2021-10-02)

### Bug Fixes

- **deps:** update dependency electron to v12.2.1 ([ee4d758](https://github.com/kunalnagar/encrypt0r/commit/ee4d758b01f8bc45bf067bf37a9dd288dec44b72))

### [3.8.159](https://github.com/kunalnagar/encrypt0r/compare/v3.8.158...v3.8.159) (2021-10-02)

### Chores

- **deps:** update typescript-eslint monorepo to v4.32.0 ([038be3f](https://github.com/kunalnagar/encrypt0r/commit/038be3f4b516ce6867394e0d79bb95d93cf31aaf))

### [3.8.158](https://github.com/kunalnagar/encrypt0r/compare/v3.8.157...v3.8.158) (2021-10-02)

### Chores

- **deps:** update node.js to v14.18.0 ([6022bc9](https://github.com/kunalnagar/encrypt0r/commit/6022bc907aae5777a4ee0a65d984a0c08f598456))

### [3.8.157](https://github.com/kunalnagar/encrypt0r/compare/v3.8.156...v3.8.157) (2021-10-02)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.51 ([64499e9](https://github.com/kunalnagar/encrypt0r/commit/64499e9224e70a407607c625fb6e59903ca367fc))

### [3.8.156](https://github.com/kunalnagar/encrypt0r/compare/v3.8.155...v3.8.156) (2021-10-02)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.60 ([7db546d](https://github.com/kunalnagar/encrypt0r/commit/7db546d30548351d7e375acf1580ee9219d96956))

### [3.8.155](https://github.com/kunalnagar/encrypt0r/compare/v3.8.154...v3.8.155) (2021-09-30)

### Chores

- **deps:** lock file maintenance ([#104](https://github.com/kunalnagar/encrypt0r/issues/104)) ([cd99661](https://github.com/kunalnagar/encrypt0r/commit/cd9966142e3cf571cdcb2d7e3d03debc61afcc65))

### [3.8.154](https://github.com/kunalnagar/encrypt0r/compare/v3.8.153...v3.8.154) (2021-09-26)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.59 ([5cbcd86](https://github.com/kunalnagar/encrypt0r/commit/5cbcd863c1bd046c12ec10b380637c70d9825e5d))

### [3.8.153](https://github.com/kunalnagar/encrypt0r/compare/v3.8.152...v3.8.153) (2021-09-26)

### Bug Fixes

- **deps:** update dependency yargs to v17.2.1 ([d3a1508](https://github.com/kunalnagar/encrypt0r/commit/d3a15084dd4e3e0f8021e0bd40ec3ecd828c6d45))

### [3.8.152](https://github.com/kunalnagar/encrypt0r/compare/v3.8.151...v3.8.152) (2021-09-26)

### Chores

- **deps:** update dependency sort-package-json to v1.52.0 ([a4955af](https://github.com/kunalnagar/encrypt0r/commit/a4955af6fc6acb33c26d44f81fbffd03cc335d38))

### [3.8.151](https://github.com/kunalnagar/encrypt0r/compare/v3.8.150...v3.8.151) (2021-09-25)

### Bug Fixes

- **deps:** update dependency electron to v12.1.2 ([c425751](https://github.com/kunalnagar/encrypt0r/commit/c425751fe92eaabc4581062b5dd6e0130bfbdd1b))

### [3.8.150](https://github.com/kunalnagar/encrypt0r/compare/v3.8.149...v3.8.150) (2021-09-25)

### Chores

- **deps:** update typescript-eslint monorepo to v4.31.2 ([3163405](https://github.com/kunalnagar/encrypt0r/commit/3163405184c46a06b708b4fa090489a216965bb1))

### [3.8.149](https://github.com/kunalnagar/encrypt0r/compare/v3.8.148...v3.8.149) (2021-09-25)

### Chores

- **deps:** update dependency @types/node to v14.17.19 ([dc81ec4](https://github.com/kunalnagar/encrypt0r/commit/dc81ec43c89f8ba55ed358e17815d4622043e5bb))

### [3.8.148](https://github.com/kunalnagar/encrypt0r/compare/v3.8.147...v3.8.148) (2021-09-25)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.57 ([3975707](https://github.com/kunalnagar/encrypt0r/commit/3975707132f0cf61198df2cbfd009e72d1e44da1))

### [3.8.147](https://github.com/kunalnagar/encrypt0r/compare/v3.8.146...v3.8.147) (2021-09-25)

### Chores

- **deps:** update dependency @types/node to v14.17.18 ([48caeec](https://github.com/kunalnagar/encrypt0r/commit/48caeec59896150ebad5e73768015d3f4a143ac7))

### [3.8.146](https://github.com/kunalnagar/encrypt0r/compare/v3.8.145...v3.8.146) (2021-09-25)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.49 ([36f78de](https://github.com/kunalnagar/encrypt0r/commit/36f78dea1cce7ebba35257c3641be61a17e97ce8))

### [3.8.145](https://github.com/kunalnagar/encrypt0r/compare/v3.8.144...v3.8.145) (2021-09-23)

### Chores

- **deps:** lock file maintenance ([#103](https://github.com/kunalnagar/encrypt0r/issues/103)) ([8635703](https://github.com/kunalnagar/encrypt0r/commit/86357037438c88f75a00c58529dda82492e8ffcf))

### [3.8.144](https://github.com/kunalnagar/encrypt0r/compare/v3.8.143...v3.8.144) (2021-09-19)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.56 ([71b80a5](https://github.com/kunalnagar/encrypt0r/commit/71b80a5d48c1390bd7879602888735e53f24c4b3))

### [3.8.143](https://github.com/kunalnagar/encrypt0r/compare/v3.8.142...v3.8.143) (2021-09-18)

### Bug Fixes

- **deps:** update dependency electron to v12.1.1 ([54190e1](https://github.com/kunalnagar/encrypt0r/commit/54190e15a3c7e55883a29aa68df8c866576fc325))

### [3.8.142](https://github.com/kunalnagar/encrypt0r/compare/v3.8.141...v3.8.142) (2021-09-18)

### Chores

- **deps:** update typescript-eslint monorepo to v4.31.1 ([b71bc73](https://github.com/kunalnagar/encrypt0r/commit/b71bc738cc3b41fced2dc205ec6c4b497323d04e))

### [3.8.141](https://github.com/kunalnagar/encrypt0r/compare/v3.8.140...v3.8.141) (2021-09-18)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.54 ([1441e04](https://github.com/kunalnagar/encrypt0r/commit/1441e040385495d906309f7fb211515751d14754))

### [3.8.140](https://github.com/kunalnagar/encrypt0r/compare/v3.8.139...v3.8.140) (2021-09-18)

### Chores

- **deps:** update dependency prettier to v2.4.1 ([038d400](https://github.com/kunalnagar/encrypt0r/commit/038d400d41177f00565a8c813faa8f4bd675c919))

### [3.8.139](https://github.com/kunalnagar/encrypt0r/compare/v3.8.138...v3.8.139) (2021-09-18)

### Chores

- **deps:** update dependency @types/node to v14.17.17 ([913cdf4](https://github.com/kunalnagar/encrypt0r/commit/913cdf4dcce878713cd56a1bfad8ca5b7387c301))

### [3.8.138](https://github.com/kunalnagar/encrypt0r/compare/v3.8.137...v3.8.138) (2021-09-18)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.47 ([2d8e923](https://github.com/kunalnagar/encrypt0r/commit/2d8e92399a6e469507dfb187719ad7c038837798))

### [3.8.137](https://github.com/kunalnagar/encrypt0r/compare/v3.8.136...v3.8.137) (2021-09-18)

### Chores

- **deps:** update dependency @babel/eslint-parser to v7.15.7 ([8b41b38](https://github.com/kunalnagar/encrypt0r/commit/8b41b38039d40217cacffb61e6e476d04cd44709))

### [3.8.136](https://github.com/kunalnagar/encrypt0r/compare/v3.8.135...v3.8.136) (2021-09-14)

### Chores

- **deps:** lock file maintenance ([#102](https://github.com/kunalnagar/encrypt0r/issues/102)) ([580dfef](https://github.com/kunalnagar/encrypt0r/commit/580dfeffa68854a0fe2fb420fed24bb5661839ee))

### [3.8.135](https://github.com/kunalnagar/encrypt0r/compare/v3.8.134...v3.8.135) (2021-09-12)

### Chores

- **deps:** update typescript-eslint monorepo to v4.31.0 ([2501003](https://github.com/kunalnagar/encrypt0r/commit/25010031d3858f4d69d920fca4a5a8e911f3d696))

### [3.8.134](https://github.com/kunalnagar/encrypt0r/compare/v3.8.133...v3.8.134) (2021-09-12)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.53 ([f018ac6](https://github.com/kunalnagar/encrypt0r/commit/f018ac66452d7f41830a9981e195595b3af5e495))

### [3.8.133](https://github.com/kunalnagar/encrypt0r/compare/v3.8.132...v3.8.133) (2021-09-12)

### Chores

- **deps:** update dependency sort-package-json to v1.51.0 ([a32c2c2](https://github.com/kunalnagar/encrypt0r/commit/a32c2c20e1848164269d38ab14f75ee7e9e84bb2))

### [3.8.132](https://github.com/kunalnagar/encrypt0r/compare/v3.8.131...v3.8.132) (2021-09-12)

### Chores

- **deps:** update dependency prettier to v2.4.0 ([a66d5f2](https://github.com/kunalnagar/encrypt0r/commit/a66d5f29edf2cadd236991d638f556e5c080aec5))

### [3.8.131](https://github.com/kunalnagar/encrypt0r/compare/v3.8.130...v3.8.131) (2021-09-11)

### Chores

- **deps:** update dependency electron-packager to v15.4.0 ([78744f4](https://github.com/kunalnagar/encrypt0r/commit/78744f4d9a84e8f8d5d32c027e38490801589922))

### [3.8.130](https://github.com/kunalnagar/encrypt0r/compare/v3.8.129...v3.8.130) (2021-09-11)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.51 ([c277c1c](https://github.com/kunalnagar/encrypt0r/commit/c277c1cf0b92ab5de4b717af4459777e2c450e90))

### [3.8.129](https://github.com/kunalnagar/encrypt0r/compare/v3.8.128...v3.8.129) (2021-09-11)

### Chores

- **deps:** update dependency typescript to v4.4.3 ([f115561](https://github.com/kunalnagar/encrypt0r/commit/f11556191cdd72a88efc27dda25d912d4a27ba92))

### [3.8.128](https://github.com/kunalnagar/encrypt0r/compare/v3.8.127...v3.8.128) (2021-09-11)

### Chores

- **deps:** update dependency conventional-changelog-conventionalcommits to v4.6.1 ([f0ee279](https://github.com/kunalnagar/encrypt0r/commit/f0ee279181d5cc1f18dcaf17ebcfd4fe93f1532c))

### [3.8.127](https://github.com/kunalnagar/encrypt0r/compare/v3.8.126...v3.8.127) (2021-09-11)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.46 ([014ca2c](https://github.com/kunalnagar/encrypt0r/commit/014ca2c19bdf53e31711639f188c04bb0fe9524b))

### [3.8.126](https://github.com/kunalnagar/encrypt0r/compare/v3.8.125...v3.8.126) (2021-09-11)

### Chores

- **deps:** update dependency @types/node to v14.17.15 ([1734ab6](https://github.com/kunalnagar/encrypt0r/commit/1734ab6647a42ff5455043ebf5bbab746ea3b3cd))

### [3.8.125](https://github.com/kunalnagar/encrypt0r/compare/v3.8.124...v3.8.125) (2021-09-06)

### Chores

- **deps:** lock file maintenance ([#101](https://github.com/kunalnagar/encrypt0r/issues/101)) ([432966d](https://github.com/kunalnagar/encrypt0r/commit/432966d4fc5d0c0425d01530e2a742429b0fabe6))

### [3.8.124](https://github.com/kunalnagar/encrypt0r/compare/v3.8.123...v3.8.124) (2021-09-05)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.43 ([ccb7266](https://github.com/kunalnagar/encrypt0r/commit/ccb72663162edf317f7414e4a9cb4efe166e0979))

### [3.8.123](https://github.com/kunalnagar/encrypt0r/compare/v3.8.122...v3.8.123) (2021-09-05)

### Chores

- **deps:** update dependency @semantic-release/git to v9.0.1 ([a61703e](https://github.com/kunalnagar/encrypt0r/commit/a61703e4f6623588584a9a19a899afceba3de1e7))

### [3.8.122](https://github.com/kunalnagar/encrypt0r/compare/v3.8.121...v3.8.122) (2021-09-04)

### Bug Fixes

- **deps:** update dependency electron to v12.1.0 ([776bdde](https://github.com/kunalnagar/encrypt0r/commit/776bdde8b92b7288a5e80d9fe4a6c3fae195c28e))

### [3.8.121](https://github.com/kunalnagar/encrypt0r/compare/v3.8.120...v3.8.121) (2021-09-04)

### Chores

- **deps:** update typescript-eslint monorepo to v4.30.0 ([7255810](https://github.com/kunalnagar/encrypt0r/commit/72558107b741c73d36e5d2dfcd4a8d3274e5f6f1))

### [3.8.120](https://github.com/kunalnagar/encrypt0r/compare/v3.8.119...v3.8.120) (2021-09-04)

### Chores

- **deps:** update dependency @babel/core to v7.15.5 ([9980a1f](https://github.com/kunalnagar/encrypt0r/commit/9980a1f95d3b1fcec78ebd46e1ff2036aaf3ef84))

### [3.8.119](https://github.com/kunalnagar/encrypt0r/compare/v3.8.118...v3.8.119) (2021-09-04)

### Chores

- **deps:** update node.js to v14.17.6 ([7d92cd0](https://github.com/kunalnagar/encrypt0r/commit/7d92cd05777096c7336df2145d2dfa62da7b0952))

### [3.8.118](https://github.com/kunalnagar/encrypt0r/compare/v3.8.117...v3.8.118) (2021-09-04)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.42 ([a21c23c](https://github.com/kunalnagar/encrypt0r/commit/a21c23c6251db7d8f204f4b7e67cc71cb5c348c4))

### [3.8.117](https://github.com/kunalnagar/encrypt0r/compare/v3.8.116...v3.8.117) (2021-09-04)

### Chores

- **deps:** update babel monorepo to v7.15.4 ([5563fea](https://github.com/kunalnagar/encrypt0r/commit/5563feac152f3056fbadc3a7e36f9c9b7cb75417))

### [3.8.116](https://github.com/kunalnagar/encrypt0r/compare/v3.8.115...v3.8.116) (2021-09-01)

### Chores

- **deps:** lock file maintenance ([#99](https://github.com/kunalnagar/encrypt0r/issues/99)) ([4a18cb6](https://github.com/kunalnagar/encrypt0r/commit/4a18cb67cd1449feb2a7afcb8fa5e4ed7f5cd2e2))

### [3.8.115](https://github.com/kunalnagar/encrypt0r/compare/v3.8.114...v3.8.115) (2021-08-28)

### Chores

- **deps:** update dependency typescript to v4.4.2 ([57476d7](https://github.com/kunalnagar/encrypt0r/commit/57476d712bb9db82e3a72f5445e6978b732cbb9d))

### [3.8.114](https://github.com/kunalnagar/encrypt0r/compare/v3.8.113...v3.8.114) (2021-08-28)

### Bug Fixes

- **deps:** update dependency electron to v12.0.18 ([6cdb50d](https://github.com/kunalnagar/encrypt0r/commit/6cdb50d647c6e70b52c5ad6f9d2bcc31f675eccb))

### [3.8.113](https://github.com/kunalnagar/encrypt0r/compare/v3.8.112...v3.8.113) (2021-08-28)

### Chores

- **deps:** update typescript-eslint monorepo to v4.29.3 ([910830c](https://github.com/kunalnagar/encrypt0r/commit/910830cd8526772e28367805ae2fdd60fb157336))

### [3.8.112](https://github.com/kunalnagar/encrypt0r/compare/v3.8.111...v3.8.112) (2021-08-28)

### Chores

- **deps:** update dependency semantic-release to v17.4.7 ([1a3b77b](https://github.com/kunalnagar/encrypt0r/commit/1a3b77bbf952382d3e0f5a440ad0ad9b606e2d84))

### [3.8.111](https://github.com/kunalnagar/encrypt0r/compare/v3.8.110...v3.8.111) (2021-08-28)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.24.2 ([c27b665](https://github.com/kunalnagar/encrypt0r/commit/c27b66592dc423a2ddca2c2818c6b725bea9655c))

### [3.8.110](https://github.com/kunalnagar/encrypt0r/compare/v3.8.109...v3.8.110) (2021-08-28)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.40 ([ee1b862](https://github.com/kunalnagar/encrypt0r/commit/ee1b862711080fb3a3516a727457059392f4baac))

### [3.8.109](https://github.com/kunalnagar/encrypt0r/compare/v3.8.108...v3.8.109) (2021-08-28)

### Chores

- **deps:** update dependency @types/node to v14.17.12 ([c325fc0](https://github.com/kunalnagar/encrypt0r/commit/c325fc0088b9f85af4b6b5793b2e3c91e59dc845))

### [3.8.108](https://github.com/kunalnagar/encrypt0r/compare/v3.8.107...v3.8.108) (2021-08-21)

### Chores

- **deps:** update dependency @types/node to v14.17.11 ([2d95412](https://github.com/kunalnagar/encrypt0r/commit/2d954123d700b60cf6bf68296939a753fd060ec8))

### [3.8.107](https://github.com/kunalnagar/encrypt0r/compare/v3.8.106...v3.8.107) (2021-08-21)

### Chores

- **deps:** update dependency eslint-plugin-prettier to v3.4.1 ([a3528a0](https://github.com/kunalnagar/encrypt0r/commit/a3528a001fae7495c413478c32429d1a0ef9850a))

### [3.8.106](https://github.com/kunalnagar/encrypt0r/compare/v3.8.105...v3.8.106) (2021-08-19)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.24.1 ([a44a99c](https://github.com/kunalnagar/encrypt0r/commit/a44a99c510a1b74db02a484b0e5684a6800992cf))

### [3.8.105](https://github.com/kunalnagar/encrypt0r/compare/v3.8.104...v3.8.105) (2021-08-19)

### Chores

- **deps:** update dependency @types/node to v14.17.10 ([b2785f8](https://github.com/kunalnagar/encrypt0r/commit/b2785f8537fd777933cbdd0b88724d732bbae0f6))

### [3.8.104](https://github.com/kunalnagar/encrypt0r/compare/v3.8.103...v3.8.104) (2021-08-18)

### Bug Fixes

- **deps:** update dependency electron to v12.0.17 ([5b228d7](https://github.com/kunalnagar/encrypt0r/commit/5b228d77b43ab86372a0d3f086289cbf74a39906))

### [3.8.103](https://github.com/kunalnagar/encrypt0r/compare/v3.8.102...v3.8.103) (2021-08-17)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.38 ([f99a9f7](https://github.com/kunalnagar/encrypt0r/commit/f99a9f7ab898fe136aa6d4b4ae82b69555811e0b))

### [3.8.102](https://github.com/kunalnagar/encrypt0r/compare/v3.8.101...v3.8.102) (2021-08-17)

### Chores

- **deps:** lock file maintenance ([#98](https://github.com/kunalnagar/encrypt0r/issues/98)) ([5498d4b](https://github.com/kunalnagar/encrypt0r/commit/5498d4be48ef0a9abcc994caf10cfd55654320f7))

### [3.8.101](https://github.com/kunalnagar/encrypt0r/compare/v3.8.100...v3.8.101) (2021-08-16)

### Chores

- **deps:** update typescript-eslint monorepo to v4.29.2 ([d0649f0](https://github.com/kunalnagar/encrypt0r/commit/d0649f0bccb7a9246385c268f8b277a2a7e40bf0))

### [3.8.100](https://github.com/kunalnagar/encrypt0r/compare/v3.8.99...v3.8.100) (2021-08-16)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.37 ([5652649](https://github.com/kunalnagar/encrypt0r/commit/565264963e1b0a33a50f89925d41339a6e4b9652))

### [3.8.99](https://github.com/kunalnagar/encrypt0r/compare/v3.8.98...v3.8.99) (2021-08-16)

### Chores

- **deps:** update dependency semantic-release to v17.4.5 ([1e14f59](https://github.com/kunalnagar/encrypt0r/commit/1e14f59ffa48cec55b2cd28559bf10a50e1eebf8))

### [3.8.98](https://github.com/kunalnagar/encrypt0r/compare/v3.8.97...v3.8.98) (2021-08-14)

### Chores

- **deps:** lock file maintenance ([#97](https://github.com/kunalnagar/encrypt0r/issues/97)) ([11bf144](https://github.com/kunalnagar/encrypt0r/commit/11bf144593d6e1e9c5cd8cb2c63b257253300bf4))

### [3.8.97](https://github.com/kunalnagar/encrypt0r/compare/v3.8.96...v3.8.97) (2021-08-13)

### Bug Fixes

- **deps:** update dependency yargs to v17.1.1 ([11ef3ae](https://github.com/kunalnagar/encrypt0r/commit/11ef3aef5a7db1b4d287a992bb2c3c52fe0ef19c))

### [3.8.96](https://github.com/kunalnagar/encrypt0r/compare/v3.8.95...v3.8.96) (2021-08-11)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.36 ([12cb4eb](https://github.com/kunalnagar/encrypt0r/commit/12cb4eb9bd0c5fdfaf4e09c0df1a205d3671c778))

### [3.8.95](https://github.com/kunalnagar/encrypt0r/compare/v3.8.94...v3.8.95) (2021-08-11)

### Chores

- **deps:** update node.js to v14.17.5 ([2e66e8b](https://github.com/kunalnagar/encrypt0r/commit/2e66e8b8885b453c38f93ece1a1c4691e92c5850))

### [3.8.94](https://github.com/kunalnagar/encrypt0r/compare/v3.8.93...v3.8.94) (2021-08-11)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.50 ([3782e7d](https://github.com/kunalnagar/encrypt0r/commit/3782e7d5c187171fca018a544cf1909047823e45))

### [3.8.93](https://github.com/kunalnagar/encrypt0r/compare/v3.8.92...v3.8.93) (2021-08-10)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.49 ([cd98d3b](https://github.com/kunalnagar/encrypt0r/commit/cd98d3b000a1803206cc9e480fb37bde71f52c56))

### [3.8.92](https://github.com/kunalnagar/encrypt0r/compare/v3.8.91...v3.8.92) (2021-08-10)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.35 ([9d27400](https://github.com/kunalnagar/encrypt0r/commit/9d274008c3c0933eb31eee708823c05c0b747d01))

### [3.8.91](https://github.com/kunalnagar/encrypt0r/compare/v3.8.90...v3.8.91) (2021-08-09)

### Chores

- **deps:** update typescript-eslint monorepo to v4.29.1 ([77ad24e](https://github.com/kunalnagar/encrypt0r/commit/77ad24ea1165723ccd867badc63cd302c03c9ee8))

### [3.8.90](https://github.com/kunalnagar/encrypt0r/compare/v3.8.89...v3.8.90) (2021-08-09)

### Chores

- **deps:** update dependency eslint-plugin-import to v2.24.0 ([fe23418](https://github.com/kunalnagar/encrypt0r/commit/fe234186b192c673e52f55d9cce9ba9e52d64d10))

### [3.8.89](https://github.com/kunalnagar/encrypt0r/compare/v3.8.88...v3.8.89) (2021-08-07)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.48 ([065d927](https://github.com/kunalnagar/encrypt0r/commit/065d927f62f3dd866fd9fd681b82d983e3fc6fcd))

### [3.8.88](https://github.com/kunalnagar/encrypt0r/compare/v3.8.87...v3.8.88) (2021-08-07)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.34 ([c16b793](https://github.com/kunalnagar/encrypt0r/commit/c16b793dc28df74c47abc3f44765ab88839a5fb2))

### [3.8.87](https://github.com/kunalnagar/encrypt0r/compare/v3.8.86...v3.8.87) (2021-08-07)

### Chores

- **deps:** lock file maintenance ([#96](https://github.com/kunalnagar/encrypt0r/issues/96)) ([18932da](https://github.com/kunalnagar/encrypt0r/commit/18932da8dad9911f7d6f07943b3f92bbe96df143))

### [3.8.86](https://github.com/kunalnagar/encrypt0r/compare/v3.8.85...v3.8.86) (2021-08-06)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.33 ([c132efc](https://github.com/kunalnagar/encrypt0r/commit/c132efc271c1b7a9264348ab2197265728fc801e))

### [3.8.85](https://github.com/kunalnagar/encrypt0r/compare/v3.8.84...v3.8.85) (2021-08-06)

### Chores

- **deps:** update dependency lint-staged to v11.1.2 ([d6abcea](https://github.com/kunalnagar/encrypt0r/commit/d6abcea89b90b1023e30fd6d89fb25114c34d83e))

### [3.8.84](https://github.com/kunalnagar/encrypt0r/compare/v3.8.83...v3.8.84) (2021-08-05)

### Bug Fixes

- **deps:** update dependency yargs to v17.1.0 ([421c26b](https://github.com/kunalnagar/encrypt0r/commit/421c26bf8a20d82af8445046f4b169f0f7285d74))

### [3.8.83](https://github.com/kunalnagar/encrypt0r/compare/v3.8.82...v3.8.83) (2021-08-04)

### Chores

- **deps:** update babel monorepo to v7.15.0 ([3d696cb](https://github.com/kunalnagar/encrypt0r/commit/3d696cb600767ca010b1981e809bf961379d653b))

### [3.8.82](https://github.com/kunalnagar/encrypt0r/compare/v3.8.81...v3.8.82) (2021-08-04)

### Chores

- **deps:** update dependency @types/node to v14.17.9 ([912712b](https://github.com/kunalnagar/encrypt0r/commit/912712bf10535ca52b9e495cbddd9c03ecde0c78))

### [3.8.81](https://github.com/kunalnagar/encrypt0r/compare/v3.8.80...v3.8.81) (2021-08-04)

### Chores

- **deps:** update dependency @types/node to v14.17.8 ([616ce91](https://github.com/kunalnagar/encrypt0r/commit/616ce91afd56f24751634ad265f498dbb116785b))

### [3.8.80](https://github.com/kunalnagar/encrypt0r/compare/v3.8.79...v3.8.80) (2021-08-04)

### Bug Fixes

- **deps:** update dependency electron to v12.0.16 ([a13007c](https://github.com/kunalnagar/encrypt0r/commit/a13007ca528acda2fbeeb0b2ecdb1856242c4334))

### [3.8.79](https://github.com/kunalnagar/encrypt0r/compare/v3.8.78...v3.8.79) (2021-08-03)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.46 ([7568778](https://github.com/kunalnagar/encrypt0r/commit/75687780a0a5fd967edbeb29df9375507d608f94))

### [3.8.78](https://github.com/kunalnagar/encrypt0r/compare/v3.8.77...v3.8.78) (2021-08-02)

### Chores

- **deps:** update typescript-eslint monorepo to v4.29.0 ([7b87806](https://github.com/kunalnagar/encrypt0r/commit/7b87806c75b8b00bb090605e2dd2e1f18d482032))

### [3.8.77](https://github.com/kunalnagar/encrypt0r/compare/v3.8.76...v3.8.77) (2021-08-01)

### Chores

- **deps:** update dependency @types/node to v14.17.7 ([c0081c3](https://github.com/kunalnagar/encrypt0r/commit/c0081c33aab7f6d974657476a87a706be9cfb9e3))

### [3.8.76](https://github.com/kunalnagar/encrypt0r/compare/v3.8.75...v3.8.76) (2021-08-01)

### Chores

- **deps:** update dependency @babel/eslint-parser to v7.14.9 ([0c5eeff](https://github.com/kunalnagar/encrypt0r/commit/0c5eeffe94c41f9a4526ddeebf0f9aee66fa3e3e))

### [3.8.75](https://github.com/kunalnagar/encrypt0r/compare/v3.8.74...v3.8.75) (2021-08-01)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.45 ([0ed9787](https://github.com/kunalnagar/encrypt0r/commit/0ed9787869b139f3d73fc7c79829c6155fad1b81))

### [3.8.74](https://github.com/kunalnagar/encrypt0r/compare/v3.8.73...v3.8.74) (2021-07-31)

### Chores

- **deps:** update dependency eslint to v7.32.0 ([6e6bc61](https://github.com/kunalnagar/encrypt0r/commit/6e6bc611ab8d3864096f79557e8ca0828994d6a5))

### [3.8.73](https://github.com/kunalnagar/encrypt0r/compare/v3.8.72...v3.8.73) (2021-07-30)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.44 ([ddb2a5d](https://github.com/kunalnagar/encrypt0r/commit/ddb2a5dfc4a397bb1748788127ee589e03bea5da))

### [3.8.72](https://github.com/kunalnagar/encrypt0r/compare/v3.8.71...v3.8.72) (2021-07-29)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.32 ([2675116](https://github.com/kunalnagar/encrypt0r/commit/267511674f12bd423de464780aec2d098aa1160e))

### [3.8.71](https://github.com/kunalnagar/encrypt0r/compare/v3.8.70...v3.8.71) (2021-07-29)

### Chores

- **deps:** update node.js to v14.17.4 ([a2ecde9](https://github.com/kunalnagar/encrypt0r/commit/a2ecde9d4f080c16f20f8b1d8de69d5253bfd786))

### [3.8.70](https://github.com/kunalnagar/encrypt0r/compare/v3.8.69...v3.8.70) (2021-07-27)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.43 ([f26ca97](https://github.com/kunalnagar/encrypt0r/commit/f26ca97c0fe6310e3143c0f49b575a27598bacb5))

### [3.8.69](https://github.com/kunalnagar/encrypt0r/compare/v3.8.68...v3.8.69) (2021-07-26)

### Chores

- **deps:** update typescript-eslint monorepo to v4.28.5 ([fc64203](https://github.com/kunalnagar/encrypt0r/commit/fc642039ed2c5aede594afbf6ff113eee60d1909))

### [3.8.68](https://github.com/kunalnagar/encrypt0r/compare/v3.8.67...v3.8.68) (2021-07-25)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.42 ([5101d6b](https://github.com/kunalnagar/encrypt0r/commit/5101d6b5bbcc06cd28c57696bcfe5ae955378556))

### [3.8.67](https://github.com/kunalnagar/encrypt0r/compare/v3.8.66...v3.8.67) (2021-07-24)

### Chores

- **deps:** update dependency @types/node to v14.17.6 ([a30b86a](https://github.com/kunalnagar/encrypt0r/commit/a30b86a6607a8a24206166b7196bfeae4ba7bbd0))

### [3.8.66](https://github.com/kunalnagar/encrypt0r/compare/v3.8.65...v3.8.66) (2021-07-24)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.31 ([f33eff3](https://github.com/kunalnagar/encrypt0r/commit/f33eff3b14ed6a94fe3b7a0454afbd02802045f3))

### [3.8.65](https://github.com/kunalnagar/encrypt0r/compare/v3.8.64...v3.8.65) (2021-07-24)

### Chores

- **deps:** update dependency lint-staged to v11.1.1 ([308cf30](https://github.com/kunalnagar/encrypt0r/commit/308cf3045f66257dbb2b6e87c9b7f97c5d28f40a))

### [3.8.64](https://github.com/kunalnagar/encrypt0r/compare/v3.8.63...v3.8.64) (2021-07-24)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.41 ([556a7aa](https://github.com/kunalnagar/encrypt0r/commit/556a7aaa19e35db3b0ed9efe2f02b5e91026fe2f))

### [3.8.63](https://github.com/kunalnagar/encrypt0r/compare/v3.8.62...v3.8.63) (2021-07-23)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.40 ([e1cbbcd](https://github.com/kunalnagar/encrypt0r/commit/e1cbbcdbdef0a23f2eb01bce04628e78098cc47c))

### [3.8.62](https://github.com/kunalnagar/encrypt0r/compare/v3.8.61...v3.8.62) (2021-07-22)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.30 ([e402261](https://github.com/kunalnagar/encrypt0r/commit/e402261ba22ecbd08caa9f358d9723797e159960))

### [3.8.61](https://github.com/kunalnagar/encrypt0r/compare/v3.8.60...v3.8.61) (2021-07-22)

### Chores

- **deps:** update dependency lint-staged to v11.1.0 ([dfafa3b](https://github.com/kunalnagar/encrypt0r/commit/dfafa3bb082f61643ed7192b351ddd4a6752d81b))

### [3.8.60](https://github.com/kunalnagar/encrypt0r/compare/v3.8.59...v3.8.60) (2021-07-21)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.39 ([3c983f3](https://github.com/kunalnagar/encrypt0r/commit/3c983f3683442fa933159a9ee183de6477f842d6))

### [3.8.59](https://github.com/kunalnagar/encrypt0r/compare/v3.8.58...v3.8.59) (2021-07-20)

### Chores

- **deps:** update dependency @babel/core to v7.14.8 ([093148c](https://github.com/kunalnagar/encrypt0r/commit/093148c61cbc7c56943c6dcdb79508c4422aac05))

### [3.8.58](https://github.com/kunalnagar/encrypt0r/compare/v3.8.57...v3.8.58) (2021-07-20)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.38 ([3f1b69e](https://github.com/kunalnagar/encrypt0r/commit/3f1b69e88c89fc212cb8b6c86528db649d2bafc7))

### [3.8.57](https://github.com/kunalnagar/encrypt0r/compare/v3.8.56...v3.8.57) (2021-07-20)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.29 ([94dc04a](https://github.com/kunalnagar/encrypt0r/commit/94dc04a97d50fa09fa26a57652d810a22bdf2043))

### [3.8.56](https://github.com/kunalnagar/encrypt0r/compare/v3.8.55...v3.8.56) (2021-07-19)

### Chores

- **deps:** update typescript-eslint monorepo to v4.28.4 ([6c806a6](https://github.com/kunalnagar/encrypt0r/commit/6c806a69d47b5d1d49fc34f4d43b85987d119fbe))

### [3.8.55](https://github.com/kunalnagar/encrypt0r/compare/v3.8.54...v3.8.55) (2021-07-19)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.37 ([aeb542d](https://github.com/kunalnagar/encrypt0r/commit/aeb542d0a86a90f17f5c5e94430728809be2d7dd))

### [3.8.54](https://github.com/kunalnagar/encrypt0r/compare/v3.8.53...v3.8.54) (2021-07-19)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.28 ([4bf6dc1](https://github.com/kunalnagar/encrypt0r/commit/4bf6dc1e0753496ab9b4592229e498fdd4922e19))

### [3.8.53](https://github.com/kunalnagar/encrypt0r/compare/v3.8.52...v3.8.53) (2021-07-18)

### Chores

- **deps:** update dependency electron-packager to v15.3.0 ([53d7d13](https://github.com/kunalnagar/encrypt0r/commit/53d7d13507a6bb7bb97a9ed166268f6a123745e9))

### [3.8.52](https://github.com/kunalnagar/encrypt0r/compare/v3.8.51...v3.8.52) (2021-07-18)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.36 ([16132f7](https://github.com/kunalnagar/encrypt0r/commit/16132f7f9b27489e8a58438f67e525fcca5b0498))

### [3.8.51](https://github.com/kunalnagar/encrypt0r/compare/v3.8.50...v3.8.51) (2021-07-17)

### Chores

- **deps:** update dependency eslint to v7.31.0 ([ff98d46](https://github.com/kunalnagar/encrypt0r/commit/ff98d46951813ea83339060bead76ab2c2a9e04e))

### [3.8.50](https://github.com/kunalnagar/encrypt0r/compare/v3.8.49...v3.8.50) (2021-07-15)

### Bug Fixes

- **deps:** update dependency electron to v12.0.15 ([81aa67a](https://github.com/kunalnagar/encrypt0r/commit/81aa67ab1c6090d351ebf0549cbf96104ce8b1b8))

### [3.8.49](https://github.com/kunalnagar/encrypt0r/compare/v3.8.48...v3.8.49) (2021-07-15)

### Chores

- **deps:** lock file maintenance ([#95](https://github.com/kunalnagar/encrypt0r/issues/95)) ([eeed2ff](https://github.com/kunalnagar/encrypt0r/commit/eeed2ffbfd82dfdf4cb4ca60cab9379f62fa6425))

### [3.8.48](https://github.com/kunalnagar/encrypt0r/compare/v3.8.47...v3.8.48) (2021-07-15)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.34 ([a0fbe22](https://github.com/kunalnagar/encrypt0r/commit/a0fbe22e8db4577767541c1d9ed9265c1e1d22be))

### [3.8.47](https://github.com/kunalnagar/encrypt0r/compare/v3.8.46...v3.8.47) (2021-07-14)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.26 ([ca12b55](https://github.com/kunalnagar/encrypt0r/commit/ca12b554bf33ca0e90fe61541d1726c0c3fe8480))

### [3.8.46](https://github.com/kunalnagar/encrypt0r/compare/v3.8.45...v3.8.46) (2021-07-13)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.33 ([51c55b1](https://github.com/kunalnagar/encrypt0r/commit/51c55b126717dd361ab542f0b4a8d6774394afd4))

### [3.8.45](https://github.com/kunalnagar/encrypt0r/compare/v3.8.44...v3.8.45) (2021-07-13)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.25 ([fd299aa](https://github.com/kunalnagar/encrypt0r/commit/fd299aa136bcc87a860c80318ace9fcd344e9d34))

### [3.8.44](https://github.com/kunalnagar/encrypt0r/compare/v3.8.43...v3.8.44) (2021-07-13)

### Chores

- **deps:** update dependency lint-staged to v11.0.1 ([eba0994](https://github.com/kunalnagar/encrypt0r/commit/eba09945b7da5f3ee8db8e457ec9d96ca6b8a3ed))

### [3.8.43](https://github.com/kunalnagar/encrypt0r/compare/v3.8.42...v3.8.43) (2021-07-12)

### Chores

- **deps:** update typescript-eslint monorepo to v4.28.3 ([b686ee9](https://github.com/kunalnagar/encrypt0r/commit/b686ee9e3ef9315878a36bcc4a23978873bd346a))

### [3.8.42](https://github.com/kunalnagar/encrypt0r/compare/v3.8.41...v3.8.42) (2021-07-12)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.32 ([d3d43ff](https://github.com/kunalnagar/encrypt0r/commit/d3d43ff54d00bc6697251aeb5cd7c8cc1213a6ee))

### [3.8.41](https://github.com/kunalnagar/encrypt0r/compare/v3.8.40...v3.8.41) (2021-07-12)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.24 ([e474eae](https://github.com/kunalnagar/encrypt0r/commit/e474eae263bfbf1f3f669e6447625efb06b73f9e))

### [3.8.40](https://github.com/kunalnagar/encrypt0r/compare/v3.8.39...v3.8.40) (2021-07-08)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.31 ([aee906e](https://github.com/kunalnagar/encrypt0r/commit/aee906e568e8bfa154c26b97ffc447b31710c883))

### [3.8.39](https://github.com/kunalnagar/encrypt0r/compare/v3.8.38...v3.8.39) (2021-07-07)

### Chores

- **deps:** update dependency @types/node to v14.17.5 ([cecccda](https://github.com/kunalnagar/encrypt0r/commit/cecccda04148f19db791ee648fbeac1ecd9a6475))

### [3.8.38](https://github.com/kunalnagar/encrypt0r/compare/v3.8.37...v3.8.38) (2021-07-07)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.30 ([258007c](https://github.com/kunalnagar/encrypt0r/commit/258007c44fd45daade3984e1fc1b65dd12b4938d))

### [3.8.37](https://github.com/kunalnagar/encrypt0r/compare/v3.8.36...v3.8.37) (2021-07-07)

### Chores

- **deps:** update dependency @types/jquery to v3.5.6 ([e59ecdf](https://github.com/kunalnagar/encrypt0r/commit/e59ecdf9db150add3de8b0de9cd94bdae60a3dab))

### [3.8.36](https://github.com/kunalnagar/encrypt0r/compare/v3.8.35...v3.8.36) (2021-07-06)

### Bug Fixes

- **deps:** update dependency electron to v12.0.14 ([294c83d](https://github.com/kunalnagar/encrypt0r/commit/294c83da849e61e9a29413444270cbf743433d4a))

### [3.8.35](https://github.com/kunalnagar/encrypt0r/compare/v3.8.34...v3.8.35) (2021-07-06)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.29 ([14e0a33](https://github.com/kunalnagar/encrypt0r/commit/14e0a33b7546fe45961a2702f305bf982ec0436d))

### [3.8.34](https://github.com/kunalnagar/encrypt0r/compare/v3.8.33...v3.8.34) (2021-07-05)

### Chores

- **deps:** update dependency @types/yargs to v17.0.2 ([8e21ee8](https://github.com/kunalnagar/encrypt0r/commit/8e21ee8af0c1f936f07056e2a5e29f7c4909848c))

### [3.8.33](https://github.com/kunalnagar/encrypt0r/compare/v3.8.32...v3.8.33) (2021-07-05)

### Chores

- **deps:** update typescript-eslint monorepo to v4.28.2 ([21e6fbe](https://github.com/kunalnagar/encrypt0r/commit/21e6fbefa1f6fd14e8e220fc1dd434b9a9187073))

### [3.8.32](https://github.com/kunalnagar/encrypt0r/compare/v3.8.31...v3.8.32) (2021-07-05)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.22 ([664aa55](https://github.com/kunalnagar/encrypt0r/commit/664aa5530759ed6524920fa920ed2144633a9408))

### [3.8.31](https://github.com/kunalnagar/encrypt0r/compare/v3.8.30...v3.8.31) (2021-07-05)

### Chores

- **deps:** update node.js to v14.17.3 ([082475a](https://github.com/kunalnagar/encrypt0r/commit/082475aaa0e76e953ba874d79772baddaa047d18))

### [3.8.30](https://github.com/kunalnagar/encrypt0r/compare/v3.8.29...v3.8.30) (2021-07-05)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.28 ([6f08f07](https://github.com/kunalnagar/encrypt0r/commit/6f08f074e821a2e75a88a25c936a118bf442aad8))

### [3.8.29](https://github.com/kunalnagar/encrypt0r/compare/v3.8.28...v3.8.29) (2021-07-05)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.21 ([4c0cc54](https://github.com/kunalnagar/encrypt0r/commit/4c0cc545d0b53b4c7a4e58329ea323269fc36c93))

### [3.8.28](https://github.com/kunalnagar/encrypt0r/compare/v3.8.27...v3.8.28) (2021-07-05)

### Chores

- **deps:** lock file maintenance ([#94](https://github.com/kunalnagar/encrypt0r/issues/94)) ([cfbaa2d](https://github.com/kunalnagar/encrypt0r/commit/cfbaa2d5a4c6ec482c1da6da3ad48325d26fcd7e))

### [3.8.27](https://github.com/kunalnagar/encrypt0r/compare/v3.8.26...v3.8.27) (2021-07-04)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.27 ([5767881](https://github.com/kunalnagar/encrypt0r/commit/57678811a1895935559f27a168c250b773be45a1))

### [3.8.26](https://github.com/kunalnagar/encrypt0r/compare/v3.8.25...v3.8.26) (2021-07-03)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.26 ([8a342d8](https://github.com/kunalnagar/encrypt0r/commit/8a342d86c1e0c56a02927cca4deaca8c1a4416e3))

### [3.8.25](https://github.com/kunalnagar/encrypt0r/compare/v3.8.24...v3.8.25) (2021-07-03)

### Chores

- **deps:** update dependency eslint to v7.30.0 ([f3449db](https://github.com/kunalnagar/encrypt0r/commit/f3449dbbb1db50e293b3fcc4dd784a25eb6d9738))

### [3.8.24](https://github.com/kunalnagar/encrypt0r/compare/v3.8.23...v3.8.24) (2021-07-02)

### Chores

- **deps:** update dependency @types/yargs to v17.0.1 ([4cff27f](https://github.com/kunalnagar/encrypt0r/commit/4cff27f02dabf7a9972393224188cbce5cd4e26f))

### [3.8.23](https://github.com/kunalnagar/encrypt0r/compare/v3.8.22...v3.8.23) (2021-07-02)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.25 ([ced1850](https://github.com/kunalnagar/encrypt0r/commit/ced1850c25047f1b82e36453d1d1aade3df79a1c))

### [3.8.22](https://github.com/kunalnagar/encrypt0r/compare/v3.8.21...v3.8.22) (2021-07-01)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.20 ([8be59fc](https://github.com/kunalnagar/encrypt0r/commit/8be59fc0866f46035760e10694610ea468ab73ba))

### [3.8.21](https://github.com/kunalnagar/encrypt0r/compare/v3.8.20...v3.8.21) (2021-07-01)

### Chores

- **deps:** update node.js to v14.17.2 ([e2c6c9d](https://github.com/kunalnagar/encrypt0r/commit/e2c6c9dc6861c56f72a5852e277c1ba9427b8d69))

### [3.8.20](https://github.com/kunalnagar/encrypt0r/compare/v3.8.19...v3.8.20) (2021-07-01)

### Chores

- **deps:** update dependency typescript to v4.3.5 ([6f54f41](https://github.com/kunalnagar/encrypt0r/commit/6f54f41309571fa791c701cec88a5cbc2fad8033))

### [3.8.19](https://github.com/kunalnagar/encrypt0r/compare/v3.8.18...v3.8.19) (2021-06-29)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.24 ([916eab7](https://github.com/kunalnagar/encrypt0r/commit/916eab751cbb400473a2f92974e085a1b887fe42))

### [3.8.18](https://github.com/kunalnagar/encrypt0r/compare/v3.8.17...v3.8.18) (2021-06-29)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.19 ([66118c2](https://github.com/kunalnagar/encrypt0r/commit/66118c203ca9e76d2b4f28b8b8ccaa3223c85531))

### [3.8.17](https://github.com/kunalnagar/encrypt0r/compare/v3.8.16...v3.8.17) (2021-06-29)

### Bug Fixes

- **deps:** update dependency electron to v12.0.13 ([403167b](https://github.com/kunalnagar/encrypt0r/commit/403167b6865b1c06692e95103f7ada369bbaa00d))

### [3.8.16](https://github.com/kunalnagar/encrypt0r/compare/v3.8.15...v3.8.16) (2021-06-28)

### Chores

- **deps:** update typescript-eslint monorepo to v4.28.1 ([9c8bbc2](https://github.com/kunalnagar/encrypt0r/commit/9c8bbc26c5bcfbdfcbd2344e25b9f2d4cb398627))

### [3.8.15](https://github.com/kunalnagar/encrypt0r/compare/v3.8.14...v3.8.15) (2021-06-28)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.23 ([f3a487c](https://github.com/kunalnagar/encrypt0r/commit/f3a487c90fff8163d4a364ca047448febac334f3))

### [3.8.14](https://github.com/kunalnagar/encrypt0r/compare/v3.8.13...v3.8.14) (2021-06-28)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.18 ([0552549](https://github.com/kunalnagar/encrypt0r/commit/05525495b6c4e46e3bea047fc05cd5e79f017cd0))

### [3.8.13](https://github.com/kunalnagar/encrypt0r/compare/v3.8.12...v3.8.13) (2021-06-28)

### Chores

- **deps:** lock file maintenance ([#93](https://github.com/kunalnagar/encrypt0r/issues/93)) ([560bff2](https://github.com/kunalnagar/encrypt0r/commit/560bff24144d37d190893a3299800f8ac27d973c))

### [3.8.12](https://github.com/kunalnagar/encrypt0r/compare/v3.8.11...v3.8.12) (2021-06-27)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.22 ([e3a4604](https://github.com/kunalnagar/encrypt0r/commit/e3a4604c8168ac15ae598c245031addb3d5f3cf9))

### [3.8.11](https://github.com/kunalnagar/encrypt0r/compare/v3.8.10...v3.8.11) (2021-06-26)

### Chores

- **deps:** update dependency prettier to v2.3.2 ([b42845a](https://github.com/kunalnagar/encrypt0r/commit/b42845a482ffac6384071476370e83075fa86765))

### [3.8.10](https://github.com/kunalnagar/encrypt0r/compare/v3.8.9...v3.8.10) (2021-06-24)

### Chores

- **deps:** update dependency node-sass to v6.0.1 ([aa76f15](https://github.com/kunalnagar/encrypt0r/commit/aa76f159bdbf1eac7e5e632be4cfe25d6d4a2253))

### [3.8.9](https://github.com/kunalnagar/encrypt0r/compare/v3.8.8...v3.8.9) (2021-06-23)

### Chores

- **deps:** update dependency @types/node to v14.17.4 ([9c547e5](https://github.com/kunalnagar/encrypt0r/commit/9c547e5e65853b1fbe882eea96f92e7cf253b532))

### [3.8.8](https://github.com/kunalnagar/encrypt0r/compare/v3.8.7...v3.8.8) (2021-06-22)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.21 ([96d6753](https://github.com/kunalnagar/encrypt0r/commit/96d6753ba6b36082866eabdc137001f45ec0b76e))

### [3.8.7](https://github.com/kunalnagar/encrypt0r/compare/v3.8.6...v3.8.7) (2021-06-22)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.17 ([62305aa](https://github.com/kunalnagar/encrypt0r/commit/62305aa93a3f43b51a9b05ff54509f44175369c0))

### [3.8.6](https://github.com/kunalnagar/encrypt0r/compare/v3.8.5...v3.8.6) (2021-06-21)

### Chores

- **deps:** update dependency @babel/eslint-parser to v7.14.7 ([e6d35d6](https://github.com/kunalnagar/encrypt0r/commit/e6d35d62a7f960d7828c1dd772758ade5f3ab9be))

### [3.8.5](https://github.com/kunalnagar/encrypt0r/compare/v3.8.4...v3.8.5) (2021-06-21)

### Bug Fixes

- **deps:** update dependency electron to v12.0.12 ([18bb5c0](https://github.com/kunalnagar/encrypt0r/commit/18bb5c0d55319c4fe32d2cce4ec91cea5b4ffbf5))

### [3.8.4](https://github.com/kunalnagar/encrypt0r/compare/v3.8.3...v3.8.4) (2021-06-21)

### Chores

- **deps:** update typescript-eslint monorepo to v4.28.0 ([e2e963b](https://github.com/kunalnagar/encrypt0r/commit/e2e963b67502790d62dc8430d1c7a9403d938699))

### [3.8.3](https://github.com/kunalnagar/encrypt0r/compare/v3.8.2...v3.8.3) (2021-06-21)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.20 ([a0c6ffe](https://github.com/kunalnagar/encrypt0r/commit/a0c6ffe2b0b536f6c2c3bd585abf5f6598aea876))

### [3.8.2](https://github.com/kunalnagar/encrypt0r/compare/v3.8.1...v3.8.2) (2021-06-21)

### Chores

- **deps:** update dependency @kunalnagarco/eslint-config to v0.1.16 ([0276ad0](https://github.com/kunalnagar/encrypt0r/commit/0276ad085db9c454512cdc9e8a080b9c70ec470e))

### [3.8.1](https://github.com/kunalnagar/encrypt0r/compare/v3.8.0...v3.8.1) (2021-06-21)

### Chores

- **deps:** pin dependencies ([7bb98ba](https://github.com/kunalnagar/encrypt0r/commit/7bb98ba9103e06bbb125f044669816986c7ec7d2))

## [3.8.0](https://github.com/kunalnagar/encrypt0r/compare/v3.7.28...v3.8.0) (2021-06-21)

### Features

- Add build for m1 macs ([#91](https://github.com/kunalnagar/encrypt0r/issues/91)) ([a39c1f9](https://github.com/kunalnagar/encrypt0r/commit/a39c1f9f120119b1f4233c5afee45d5334abca0c))

### [3.7.28](https://github.com/kunalnagar/encrypt0r/compare/v3.7.27...v3.7.28) (2021-06-21)

### Chores

- **deps:** lock file maintenance ([#89](https://github.com/kunalnagar/encrypt0r/issues/89)) ([0938c27](https://github.com/kunalnagar/encrypt0r/commit/0938c270d085be1f733b63aed4b149fb3343ef6a))

### [3.7.27](https://github.com/kunalnagar/encrypt0r/compare/v3.7.26...v3.7.27) (2021-06-21)

### Chores

- Switch to @kunalnagarco/eslint-config package ([#88](https://github.com/kunalnagar/encrypt0r/issues/88)) ([be0ec30](https://github.com/kunalnagar/encrypt0r/commit/be0ec30f2beb3ab5023dc47bfb5442bdd6e89c87))

### [3.7.26](https://github.com/kunalnagar/encrypt0r/compare/v3.7.25...v3.7.26) (2021-06-20)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.19 ([167a4c9](https://github.com/kunalnagar/encrypt0r/commit/167a4c9931f909e15d8bd99cb04f1766115ff522))

### [3.7.25](https://github.com/kunalnagar/encrypt0r/compare/v3.7.24...v3.7.25) (2021-06-18)

### Chores

- **deps:** update dependency eslint to v7.29.0 ([4fa9eb2](https://github.com/kunalnagar/encrypt0r/commit/4fa9eb2e5e92c1e171154b5fca9e69441d53b97d))

### [3.7.24](https://github.com/kunalnagar/encrypt0r/compare/v3.7.23...v3.7.24) (2021-06-17)

### Chores

- **deps:** update dependency typescript to v4.3.4 ([b4a1e9b](https://github.com/kunalnagar/encrypt0r/commit/b4a1e9b26faef1dddff01da0a38b5148677e4895))

### [3.7.23](https://github.com/kunalnagar/encrypt0r/compare/v3.7.22...v3.7.23) (2021-06-17)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.15 ([10a64d5](https://github.com/kunalnagar/encrypt0r/commit/10a64d5db6b67e99eb828778755129a4dc155b3a))

### [3.7.22](https://github.com/kunalnagar/encrypt0r/compare/v3.7.21...v3.7.22) (2021-06-17)

### Chores

- **deps:** update dependency typescript to v4.3.3 ([a84df72](https://github.com/kunalnagar/encrypt0r/commit/a84df72d095b2e91ac55dce11a7655dfea989713))

### [3.7.21](https://github.com/kunalnagar/encrypt0r/compare/v3.7.20...v3.7.21) (2021-06-16)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.13 ([6b57987](https://github.com/kunalnagar/encrypt0r/commit/6b579875a17f7049095dd02f3c2665fd0df64c10))

### [3.7.20](https://github.com/kunalnagar/encrypt0r/compare/v3.7.19...v3.7.20) (2021-06-15)

### Chores

- **deps:** update dependency semantic-release to v17.4.4 ([94258ed](https://github.com/kunalnagar/encrypt0r/commit/94258ed6fa11b40273760526cc280284d5010bd5))

### [3.7.19](https://github.com/kunalnagar/encrypt0r/compare/v3.7.18...v3.7.19) (2021-06-15)

### Chores

- **deps:** update node.js to v14.17.1 ([7c2764a](https://github.com/kunalnagar/encrypt0r/commit/7c2764aca3de547f999315a4edd70a30a67857c6))

### [3.7.18](https://github.com/kunalnagar/encrypt0r/compare/v3.7.17...v3.7.18) (2021-06-15)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.11 ([cfc3e32](https://github.com/kunalnagar/encrypt0r/commit/cfc3e32b025af4973547bd204bd327c4fef969bc))

### [3.7.17](https://github.com/kunalnagar/encrypt0r/compare/v3.7.16...v3.7.17) (2021-06-15)

### Chores

- **deps:** lock file maintenance ([#85](https://github.com/kunalnagar/encrypt0r/issues/85)) ([f0fd6fa](https://github.com/kunalnagar/encrypt0r/commit/f0fd6fa3c4cd420cac591fd3381763eba5ee0419))

### [3.7.16](https://github.com/kunalnagar/encrypt0r/compare/v3.7.15...v3.7.16) (2021-06-15)

### Chores

- **deps:** update dependency @babel/core to v7.14.6 ([ca3f5a3](https://github.com/kunalnagar/encrypt0r/commit/ca3f5a37d02deecd430b0c004addde60ef600370))

### [3.7.15](https://github.com/kunalnagar/encrypt0r/compare/v3.7.14...v3.7.15) (2021-06-14)

### Chores

- **deps:** update typescript-eslint monorepo to v4.27.0 ([cac2a84](https://github.com/kunalnagar/encrypt0r/commit/cac2a8473dc4550e4095cf52667e41b82befac8c))

### [3.7.14](https://github.com/kunalnagar/encrypt0r/compare/v3.7.13...v3.7.14) (2021-06-14)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.9 ([61b438e](https://github.com/kunalnagar/encrypt0r/commit/61b438ef7481c2c5b30fda95d06277ddaece6810))

### [3.7.13](https://github.com/kunalnagar/encrypt0r/compare/v3.7.12...v3.7.13) (2021-06-13)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.8 ([b3cf8ed](https://github.com/kunalnagar/encrypt0r/commit/b3cf8ed2309287af5e594652b882ccf5e258e48c))

### [3.7.12](https://github.com/kunalnagar/encrypt0r/compare/v3.7.11...v3.7.12) (2021-06-12)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.6 ([96b58b0](https://github.com/kunalnagar/encrypt0r/commit/96b58b0c5e6def3f33323a4b61030a6dc6d9b781))

### [3.7.11](https://github.com/kunalnagar/encrypt0r/compare/v3.7.10...v3.7.11) (2021-06-12)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.5 ([7d97117](https://github.com/kunalnagar/encrypt0r/commit/7d97117bb9f71954d6f64aa9e7cdbdbbd0755193))

### [3.7.10](https://github.com/kunalnagar/encrypt0r/compare/v3.7.9...v3.7.10) (2021-06-12)

### Chores

- **deps:** update kunalnagarco/action-semantic-pr action to v1.2.4 ([19b353c](https://github.com/kunalnagar/encrypt0r/commit/19b353cfcff9f77fb52040411625170bc9f546dc))

### [3.7.9](https://github.com/kunalnagar/encrypt0r/compare/v3.7.8...v3.7.9) (2021-06-12)

### Chores

- **deps:** lock file maintenance ([#84](https://github.com/kunalnagar/encrypt0r/issues/84)) ([311deb5](https://github.com/kunalnagar/encrypt0r/commit/311deb564ff58349a6a7ef0baf96b49dddf5f355))

### [3.7.8](https://github.com/kunalnagar/encrypt0r/compare/v3.7.7...v3.7.8) (2021-06-11)

### Chores

- **deps:** update typescript-eslint monorepo to v4.26.1 ([72d62a9](https://github.com/kunalnagar/encrypt0r/commit/72d62a922db1edff2613e74926ea191a0c686a1a))

### [3.7.7](https://github.com/kunalnagar/encrypt0r/compare/v3.7.6...v3.7.7) (2021-06-11)

### Chores

- **deps:** update dependency electron to v12.0.11 ([bf47f73](https://github.com/kunalnagar/encrypt0r/commit/bf47f73ba16c23effa97cb8548c3d618cca302c6))

### [3.7.6](https://github.com/kunalnagar/encrypt0r/compare/v3.7.5...v3.7.6) (2021-06-11)

### Chores

- **deps:** update dependency @types/node to v14.17.3 ([1db89f1](https://github.com/kunalnagar/encrypt0r/commit/1db89f18b23cb478da6adb2c501f43c38adec628))

### [3.7.5](https://github.com/kunalnagar/encrypt0r/compare/v3.7.4...v3.7.5) (2021-06-11)

### Chores

- **deps:** update babel monorepo to v7.14.5 ([1de3281](https://github.com/kunalnagar/encrypt0r/commit/1de32819e494babbc933fefb323cc309511235e6))

### [3.7.4](https://github.com/kunalnagar/encrypt0r/compare/v3.7.3...v3.7.4) (2021-06-11)

### Chores

- **deps:** pin dependencies ([f584dff](https://github.com/kunalnagar/encrypt0r/commit/f584dff4d2663b192f6b82555ad4e60da0352bdc))

### [3.7.3](https://github.com/kunalnagar/encrypt0r/compare/v3.7.2...v3.7.3) (2021-06-11)

### Chores

- Validate Pull Request Title ([#83](https://github.com/kunalnagar/encrypt0r/issues/83)) ([8463f8b](https://github.com/kunalnagar/encrypt0r/commit/8463f8b42b88112fdb6f417b7685ce680fc1d1b9))
- **deps:** lock file maintenance ([#82](https://github.com/kunalnagar/encrypt0r/issues/82)) ([a828f3b](https://github.com/kunalnagar/encrypt0r/commit/a828f3bd2076455c9e2c6761fb5256f2ced89437))

### [3.7.2](https://github.com/kunalnagar/encrypt0r/compare/v3.7.1...v3.7.2) (2021-06-11)

### Bug Fixes

- Semantic Release GitHub token issue ([4c851d2](https://github.com/kunalnagar/encrypt0r/commit/4c851d2fa297f94b241592f12235a41f9d2c0e83))

### [3.7.1](https://github.com/kunalnagar/encrypt0r/compare/v3.7.0...v3.7.1) (2021-06-11)

### Bug Fixes

- Change cd-upload type to released ([331fcc4](https://github.com/kunalnagar/encrypt0r/commit/331fcc4eb005aad9b10b08bbe412f53513303705))

## [3.7.0](https://github.com/kunalnagar/encrypt0r/compare/v3.6.0...v3.7.0) (2021-06-11)

### Features

- Add CD upload step ([5e3db81](https://github.com/kunalnagar/encrypt0r/commit/5e3db81ca779c5a3bafce65129dffce47ee02626))

### Bug Fixes

- Remove dist directory ([f402d5e](https://github.com/kunalnagar/encrypt0r/commit/f402d5e25251c1bd7dbe5dcb27751c6e0617bb68))

## [3.6.0](https://github.com/kunalnagar/encrypt0r/compare/v3.5.2...v3.6.0) (2021-06-11)

### Features

- Switch to semantic-release ([#81](https://github.com/kunalnagar/encrypt0r/issues/81)) ([8ce05ad](https://github.com/kunalnagar/encrypt0r/commit/8ce05ad3831ef47883631662f62bfe6bd6950724))

### Bug Fixes

- Tag name in upload releases ([5db0d87](https://github.com/kunalnagar/encrypt0r/commit/5db0d87c3829113e56bd0f8948bf89d38c20933c))
- Wine development issues ([#52](https://github.com/kunalnagar/encrypt0r/issues/52)) ([38ff8c7](https://github.com/kunalnagar/encrypt0r/commit/38ff8c73158bc37dcd1c6a03ecefaf757730ace5))

### Chores

- Add github token as env variable ([640e8ab](https://github.com/kunalnagar/encrypt0r/commit/640e8aba544a5baf834d53dc3e964cc39a84a839))
- Fix master branch in cd.yml ([3eb63e4](https://github.com/kunalnagar/encrypt0r/commit/3eb63e44a92d653f698babc51417aa358dedd5eb))
- Update husky to v6 ([#79](https://github.com/kunalnagar/encrypt0r/issues/79)) ([3a26d29](https://github.com/kunalnagar/encrypt0r/commit/3a26d29d3e7664dc0a07626b9e69a856dff454f6))
- **deps:** lock file maintenance ([#75](https://github.com/kunalnagar/encrypt0r/issues/75)) ([565180f](https://github.com/kunalnagar/encrypt0r/commit/565180f25ddea684706d202bf67f061bf7c4ebae))
- **deps:** lock file maintenance ([#76](https://github.com/kunalnagar/encrypt0r/issues/76)) ([e72e00c](https://github.com/kunalnagar/encrypt0r/commit/e72e00c1bd2b9437b7cb561a02707d1e01dc264f))
- **deps:** pin dependencies ([#48](https://github.com/kunalnagar/encrypt0r/issues/48)) ([a386e16](https://github.com/kunalnagar/encrypt0r/commit/a386e16f764ffdf3b6c7e88e46cf804362d66786))
- **deps:** update babel monorepo ([573741c](https://github.com/kunalnagar/encrypt0r/commit/573741c291965789fd5afc3e8bcc0e61af2d566d))
- **deps:** update babel monorepo to v7.14.2 ([3a88885](https://github.com/kunalnagar/encrypt0r/commit/3a88885d58e6cd71176e066c5bd5764e55d7ef0b))
- **deps:** update babel monorepo to v7.14.3 ([7175da7](https://github.com/kunalnagar/encrypt0r/commit/7175da748b5814d3394c6f9a0f1e119b76ae01b2))
- **deps:** update dependency @babel/eslint-parser to v7.14.4 ([776e1ac](https://github.com/kunalnagar/encrypt0r/commit/776e1ac5cf3b087e59089a2bbc581e5cbff8a5ee))
- **deps:** update dependency @types/node to v14.14.45 ([6194d03](https://github.com/kunalnagar/encrypt0r/commit/6194d035d88a3ff11fc564caca3d96ccce080b28))
- **deps:** update dependency @types/node to v14.17.0 ([0146ebb](https://github.com/kunalnagar/encrypt0r/commit/0146ebba308bac60af3585ccd929c4b5766c5de9))
- **deps:** update dependency @types/node to v14.17.1 ([fe7d086](https://github.com/kunalnagar/encrypt0r/commit/fe7d0862c04cfce744685a53b317538adbd4def8))
- **deps:** update dependency @types/node to v14.17.2 ([593ca06](https://github.com/kunalnagar/encrypt0r/commit/593ca06fc8b6ab940697c90bf33d88e77f5b274c))
- **deps:** update dependency electron to v11.4.6 ([1917140](https://github.com/kunalnagar/encrypt0r/commit/1917140b3d032e40648befe868222578adfde772))
- **deps:** update dependency electron to v11.4.7 ([49bbb13](https://github.com/kunalnagar/encrypt0r/commit/49bbb13b877ae65a9d8d49411eb6b5338129bbaf))
- **deps:** update dependency electron to v12 ([#65](https://github.com/kunalnagar/encrypt0r/issues/65)) ([ee48f01](https://github.com/kunalnagar/encrypt0r/commit/ee48f0118041dfa0349bc733b3867886905bd757))
- **deps:** update dependency electron to v12.0.10 ([d6f8249](https://github.com/kunalnagar/encrypt0r/commit/d6f8249df554426d3391f02b24b0c3f88ed6a4b5))
- **deps:** update dependency eslint to v7.26.0 ([51eb66a](https://github.com/kunalnagar/encrypt0r/commit/51eb66ad1f0a4deab0392cb0125aef8086332657))
- **deps:** update dependency eslint to v7.27.0 ([84f3506](https://github.com/kunalnagar/encrypt0r/commit/84f3506a03c42a1a8a8b0568f71495b7a117ed84))
- **deps:** update dependency eslint to v7.28.0 ([a570aa0](https://github.com/kunalnagar/encrypt0r/commit/a570aa0cdc4255af2d1dc81e6068d4d2e9cebc78))
- **deps:** update dependency eslint-config-prettier to v8 ([#66](https://github.com/kunalnagar/encrypt0r/issues/66)) ([7c25d0e](https://github.com/kunalnagar/encrypt0r/commit/7c25d0e9edabbafcc446b546ef3959532d0b71d2))
- **deps:** update dependency eslint-plugin-import to v2.23.0 ([02f2c48](https://github.com/kunalnagar/encrypt0r/commit/02f2c48d6fd9a055e0cb5bccc1a15e228f2eef65))
- **deps:** update dependency eslint-plugin-import to v2.23.1 ([360aa45](https://github.com/kunalnagar/encrypt0r/commit/360aa45ba6a28858a5868ac7c1f539d93ed3e835))
- **deps:** update dependency eslint-plugin-import to v2.23.2 ([78de8f3](https://github.com/kunalnagar/encrypt0r/commit/78de8f30e57cc634160f937deca913bd430fb2ea))
- **deps:** update dependency eslint-plugin-import to v2.23.3 ([4932c8f](https://github.com/kunalnagar/encrypt0r/commit/4932c8fd721f8aa39574c2f1b79e8f9138c71407))
- **deps:** update dependency eslint-plugin-import to v2.23.4 ([a47e040](https://github.com/kunalnagar/encrypt0r/commit/a47e040c252e30d2146d17e5769234cd74720294))
- **deps:** update dependency eslint-plugin-prettier to v3.4.0 ([76a6d45](https://github.com/kunalnagar/encrypt0r/commit/76a6d45d498997f656d842cf608ce2db9a1cf27f))
- **deps:** update dependency grunt to v1.4.0 ([37662a9](https://github.com/kunalnagar/encrypt0r/commit/37662a9c508b078c7a270d0a46814ebcc1cb65d7))
- **deps:** update dependency grunt to v1.4.1 ([e1fa558](https://github.com/kunalnagar/encrypt0r/commit/e1fa558b1b92b96abcf8851c350bc8231803eed5))
- **deps:** update dependency grunt-cli to v1.4.2 ([f3c59a1](https://github.com/kunalnagar/encrypt0r/commit/f3c59a165461fe6ad08fccef226cdcf4c8f58348))
- **deps:** update dependency grunt-cli to v1.4.3 ([0457d8d](https://github.com/kunalnagar/encrypt0r/commit/0457d8d0bc20a0b9c922a6323d679960a0a11bfb))
- **deps:** update dependency grunt-contrib-cssmin to v4 ([#68](https://github.com/kunalnagar/encrypt0r/issues/68)) ([1b294a4](https://github.com/kunalnagar/encrypt0r/commit/1b294a412242a4817dbfa6b01c66adc21a03c9b6))
- **deps:** update dependency husky to v6 ([#69](https://github.com/kunalnagar/encrypt0r/issues/69)) ([7255071](https://github.com/kunalnagar/encrypt0r/commit/72550712d409df25d7fa29836ef8e4535cac67ba))
- **deps:** update dependency lint-staged to v11 ([#70](https://github.com/kunalnagar/encrypt0r/issues/70)) ([b7c5615](https://github.com/kunalnagar/encrypt0r/commit/b7c56156d50eeaec53845a32f2ed550792c80b84))
- **deps:** update dependency node-sass to v6 ([#71](https://github.com/kunalnagar/encrypt0r/issues/71)) ([1cdacf0](https://github.com/kunalnagar/encrypt0r/commit/1cdacf0056e4e0922c376921c9056e19abde18ca))
- **deps:** update dependency prettier to v2.3.0 ([df61c43](https://github.com/kunalnagar/encrypt0r/commit/df61c4370599fe771f50d030803a245ebe19f6d4))
- **deps:** update dependency prettier to v2.3.1 ([e65337b](https://github.com/kunalnagar/encrypt0r/commit/e65337b53a97ef3d02c480001a4767122e64e0ee))
- **deps:** update dependency sort-package-json to v1.50.0 ([9b5e67a](https://github.com/kunalnagar/encrypt0r/commit/9b5e67ae4862b471fd6c6a9a7d69350c9dd9faa1))
- **deps:** update dependency standard-version to v9.3.0 ([8f46ab2](https://github.com/kunalnagar/encrypt0r/commit/8f46ab2c95f573948548aaa9d3f2bccc10a86646))
- **deps:** update dependency typescript to v4.2.4 ([6bf60d3](https://github.com/kunalnagar/encrypt0r/commit/6bf60d3320855880de42aa9c08f9c32f0975e5fb))
- **deps:** update dependency typescript to v4.3.2 ([8aa9aa5](https://github.com/kunalnagar/encrypt0r/commit/8aa9aa52b7ed73f5ba3aab5150253e7303bf569b))
- **deps:** update dependency xmldom to v0.6.0 ([70ba37b](https://github.com/kunalnagar/encrypt0r/commit/70ba37b52e4e84c0dbb22eefc6b8de2c0ab92d24))
- **deps:** update dependency yargs to v17 ([#72](https://github.com/kunalnagar/encrypt0r/issues/72)) ([2bfe028](https://github.com/kunalnagar/encrypt0r/commit/2bfe02848efca22dd1d51e758663de67109d0c95))
- **deps:** update node.js to v14.16.1 ([#53](https://github.com/kunalnagar/encrypt0r/issues/53)) ([b777e6e](https://github.com/kunalnagar/encrypt0r/commit/b777e6e2632b56794411fe0a83d75f73eb42f581))
- **deps:** update node.js to v14.17.0 ([25f1bea](https://github.com/kunalnagar/encrypt0r/commit/25f1beaf2c7a096abdc0946c1e5c8a8c69480eb4))
- **deps:** update typescript-eslint monorepo to v4.22.1 ([7c8b03e](https://github.com/kunalnagar/encrypt0r/commit/7c8b03e3e77faf576101138b769a0246c6d0a53e))
- **deps:** update typescript-eslint monorepo to v4.23.0 ([3d07d68](https://github.com/kunalnagar/encrypt0r/commit/3d07d68d8483e8f1e37636c4b8cf5dfc23fc2ca8))
- **deps:** update typescript-eslint monorepo to v4.24.0 ([e5df964](https://github.com/kunalnagar/encrypt0r/commit/e5df96408ad5afe5f096bc675b1123a72f6b4ea6))
- **deps:** update typescript-eslint monorepo to v4.25.0 ([5ede029](https://github.com/kunalnagar/encrypt0r/commit/5ede029588bc9ca799417b78eba7756f2ca24a41))
- **deps:** update typescript-eslint monorepo to v4.26.0 ([8300886](https://github.com/kunalnagar/encrypt0r/commit/8300886e0536229061c8bd8160df3f77ac26eaf6))
- Add Renovate config ([16fc8f6](https://github.com/kunalnagar/encrypt0r/commit/16fc8f67b19551c025127594b7a586d8266172c3))
- Update README.md ([1ae6595](https://github.com/kunalnagar/encrypt0r/commit/1ae6595a9f92292df0210e5ba6c34ca5b633768e))

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [3.5.2](https://github.com/kunalnagar/encrypt0r/compare/v3.5.1...v3.5.2) (2021-03-13)

### Chores

- Switch to yarn ([c307ed0](https://github.com/kunalnagar/encrypt0r/commit/c307ed05203c657b811a20cac97bb047fdbde5d0))

### [3.5.1](https://github.com/kunalnagar/encrypt0r/compare/v3.5.0...v3.5.1) (2021-03-11)

### Chores

- Update .nvmrc ([89212ec](https://github.com/kunalnagar/encrypt0r/commit/89212ec1db6c10d4e65e33dee4d95603da7e82cd))
- **deps-dev:** bump @types/node from 14.14.19 to 14.14.20 ([#42](https://github.com/kunalnagar/encrypt0r/issues/42)) ([4bdf8d6](https://github.com/kunalnagar/encrypt0r/commit/4bdf8d63cd7351d3cd0b504138ba6fbfb7c3065b))
- **deps-dev:** bump @typescript-eslint/parser from 4.11.1 to 4.12.0 ([#44](https://github.com/kunalnagar/encrypt0r/issues/44)) ([30f146b](https://github.com/kunalnagar/encrypt0r/commit/30f146bfcff38031c6aae21ebfcc48e05e39f00c))
- **deps-dev:** bump eslint-plugin-prettier from 3.3.0 to 3.3.1 ([#40](https://github.com/kunalnagar/encrypt0r/issues/40)) ([5100fb9](https://github.com/kunalnagar/encrypt0r/commit/5100fb93735b98c31dbdf4b2f0f430175f70d01a))
- **deps-dev:** bump husky from 4.3.6 to 4.3.7 ([#41](https://github.com/kunalnagar/encrypt0r/issues/41)) ([4f209b8](https://github.com/kunalnagar/encrypt0r/commit/4f209b82b967c3745c4486ac18491a24ac5c4317))
- **deps-dev:** bump sort-package-json from 1.48.0 to 1.48.1 ([#43](https://github.com/kunalnagar/encrypt0r/issues/43)) ([d2e4da1](https://github.com/kunalnagar/encrypt0r/commit/d2e4da18547286414b6b75460461f47d9a5ce343))
- Remove dependabot updates ([ead7bae](https://github.com/kunalnagar/encrypt0r/commit/ead7bae5b5d46214a3a6fa76bc7fe4d361069d5d))

## [3.5.0](https://github.com/kunalnagar/encrypt0r/compare/v3.4.1...v3.5.0) (2021-01-04)

### Features

- Add CLI support ([#38](https://github.com/kunalnagar/encrypt0r/issues/38)) ([ac97890](https://github.com/kunalnagar/encrypt0r/commit/ac97890bf74302914ebdd97f3276b78fd06c586c))

### [3.4.1](https://github.com/kunalnagar/encrypt0r/compare/v3.4.0...v3.4.1) (2021-01-03)

### Bug Fixes

- Deploy script push ([38fa89b](https://github.com/kunalnagar/encrypt0r/commit/38fa89b51b006d8897d1f94e0ee66e5fdf74884b))

## [3.4.0](https://github.com/kunalnagar/encrypt0r/compare/v3.3.1...v3.4.0) (2021-01-03)

### Features

- Re-organize UI code ([#36](https://github.com/kunalnagar/encrypt0r/issues/36)) ([ebed284](https://github.com/kunalnagar/encrypt0r/commit/ebed28492dbf59e6f67ca7058229c4971d90a78a))

### [3.3.1](https://github.com/kunalnagar/encrypt0r/compare/v3.3.0...v3.3.1) (2021-01-02)

### Chores

- Reorganize code Part 1 ([#34](https://github.com/kunalnagar/encrypt0r/issues/34)) ([d447e7f](https://github.com/kunalnagar/encrypt0r/commit/d447e7fe3fb1df7da649ecdd804c93d4a76361fa))
- **deps-dev:** bump @types/node from 14.14.17 to 14.14.19 ([#33](https://github.com/kunalnagar/encrypt0r/issues/33)) ([7272d5d](https://github.com/kunalnagar/encrypt0r/commit/7272d5dc48d946213dc6e823e30b6922db0f0ebc))
- **deps-dev:** bump eslint from 7.16.0 to 7.17.0 ([#32](https://github.com/kunalnagar/encrypt0r/issues/32)) ([e9f7018](https://github.com/kunalnagar/encrypt0r/commit/e9f7018ab5ccd8ca1c3324ddb16963f2554e6a9b))
- **deps-dev:** bump standard-version from 9.0.0 to 9.1.0 ([#31](https://github.com/kunalnagar/encrypt0r/issues/31)) ([0314c26](https://github.com/kunalnagar/encrypt0r/commit/0314c26207d9eb337e42b843612bf3b5b3713ab2))

## [3.3.0](https://github.com/kunalnagar/encrypt0r/compare/v3.2.12...v3.3.0) (2021-01-01)

### Features

- Switch to TypeScript ([#29](https://github.com/kunalnagar/encrypt0r/issues/29)) ([f0d95e8](https://github.com/kunalnagar/encrypt0r/commit/f0d95e8bbc53ddeabe6675eea75af431d4131281))

### Bug Fixes

- Deploy script stash ([0544de6](https://github.com/kunalnagar/encrypt0r/commit/0544de689cde4998c619decece0fb707c6682c2e))

### [3.2.12](https://github.com/kunalnagar/encrypt0r/compare/v3.2.11...v3.2.12) (2021-01-01)

### Chores

- Add ESLint ([#28](https://github.com/kunalnagar/encrypt0r/issues/28)) ([1e312e6](https://github.com/kunalnagar/encrypt0r/commit/1e312e685b80bdb214a34d4559f7946d4bee130c))
- **release:** 3.2.11 ([0d51810](https://github.com/kunalnagar/encrypt0r/commit/0d518103e7a7d761aabb0b5fc2c3c3375c69eea9))

### [3.2.11](https://github.com/kunalnagar/encrypt0r/compare/v3.2.10...v3.2.11) (2020-12-27)

### Bug Fixes

- Encrypt/Decrypt on Ubuntu 18.04 ([#26](https://github.com/kunalnagar/encrypt0r/issues/26)) ([529c4c9](https://github.com/kunalnagar/encrypt0r/commit/529c4c9154801e4586ec28e48a6fdb070851291f))

### [3.2.10](https://github.com/kunalnagar/encrypt0r/compare/v3.2.9...v3.2.10) (2020-12-27)

### Chores

- Add deploy script ([#24](https://github.com/kunalnagar/encrypt0r/issues/24)) ([06e2914](https://github.com/kunalnagar/encrypt0r/commit/06e2914bb3700b901664244b1df81f027a48e36a))
- Bump package.json ([4a6c6dc](https://github.com/kunalnagar/encrypt0r/commit/4a6c6dca735d64238caa8e32d9bfb70155b464ec))

### [3.2.9](https://github.com/kunalnagar/encrypt0r/compare/v3.2.8...v3.2.9) (2020-12-27)

### Chores

- Update dependencies ([#22](https://github.com/kunalnagar/encrypt0r/issues/22)) ([c09bc48](https://github.com/kunalnagar/encrypt0r/commit/c09bc486f9277f447c291248a52856a3e5a814fb))
- **deps:** bump ini from 1.3.5 to 1.3.7 ([#19](https://github.com/kunalnagar/encrypt0r/issues/19)) ([a937edf](https://github.com/kunalnagar/encrypt0r/commit/a937edfe1243e044aee22a0c5ee1ca9e6ec11ebd))

### [3.2.8](https://github.com/kunalnagar/encrypt0r/compare/v3.2.7...v3.2.8) (2020-12-05)

### Chores

- **deps-dev:** bump electron from 7.3.2 to 7.3.3 ([#17](https://github.com/kunalnagar/encrypt0r/issues/17)) ([b726dd9](https://github.com/kunalnagar/encrypt0r/commit/b726dd9f59b02b53cbc5e1239f030c0d2cb660dc))
- **deps-dev:** bump electron-packager from 15.1.0 to 15.2.0 ([#18](https://github.com/kunalnagar/encrypt0r/issues/18)) ([dd35a31](https://github.com/kunalnagar/encrypt0r/commit/dd35a3154472e392c21c60d298c2383d2e54cce0))

### [3.2.7](https://github.com/kunalnagar/encrypt0r/compare/v3.2.6...v3.2.7) (2020-08-27)

### Chores

- **deps-dev:** bump electron-packager from 15.0.0 to 15.1.0 ([#15](https://github.com/kunalnagar/encrypt0r/issues/15)) ([a5fc633](https://github.com/kunalnagar/encrypt0r/commit/a5fc633aadd910b2c3a33381471f4a2dc8e69ceb))
- **deps-dev:** bump grunt from 1.2.1 to 1.3.0 ([#16](https://github.com/kunalnagar/encrypt0r/issues/16)) ([0a444bc](https://github.com/kunalnagar/encrypt0r/commit/0a444bc1be24c12e4d3b2ff2d90e2e5746781abf))
- Update README ([76d8943](https://github.com/kunalnagar/encrypt0r/commit/76d89434f2c6533a5c58b1aba35a08791cecf961))

### [3.2.6](https://github.com/kunalnagar/encrypt0r/compare/v3.2.5...v3.2.6) (2020-08-02)

### Chores

- Fix dependabot run day ([da46015](https://github.com/kunalnagar/encrypt0r/commit/da46015e43a35db4198af7f9b8404a848774a224))
- Integrate GitHub actions ([#14](https://github.com/kunalnagar/encrypt0r/issues/14)) ([3cb309d](https://github.com/kunalnagar/encrypt0r/commit/3cb309dfb8882dabb9f510c2f74ffb7487c14873))

### [3.2.5](https://github.com/kunalnagar/encrypt0r/compare/v3.2.4...v3.2.5) (2020-08-02)

### Bug Fixes

- Electron vulnerability ([#13](https://github.com/kunalnagar/encrypt0r/issues/13)) ([2257a2a](https://github.com/kunalnagar/encrypt0r/commit/2257a2a098bde5b8c3475c670bdfb227d3a3531c))

### Chores

- **deps:** bump websocket-extensions from 0.1.3 to 0.1.4 ([#12](https://github.com/kunalnagar/encrypt0r/issues/12)) ([c2a45fc](https://github.com/kunalnagar/encrypt0r/commit/c2a45fc0037f84228023bc5b684be4a02afee3a3))
- **deps-dev:** bump grunt from 1.1.0 to 1.2.1 ([#11](https://github.com/kunalnagar/encrypt0r/issues/11)) ([d80cf2c](https://github.com/kunalnagar/encrypt0r/commit/d80cf2c19f08617907496170e991a80bacd923c0))

### [3.2.4](https://github.com/kunalnagar/encrypt0r/compare/v3.2.3...v3.2.4) (2020-08-01)

### Chores

- Integrate dependabot ([#10](https://github.com/kunalnagar/encrypt0r/issues/10)) ([59b88cb](https://github.com/kunalnagar/encrypt0r/commit/59b88cbdcd4ce5f7bc64e911d4161c4c3798176a))

### [3.2.3](https://github.com/kunalnagar/encrypt0r/compare/v3.2.2...v3.2.3) (2020-06-30)

### Chores

- Fix travis ([b8e1075](https://github.com/kunalnagar/encrypt0r/commit/b8e1075859b83fcde69d66ae2515dba7638b57a5))
- Fix Travis release ([#9](https://github.com/kunalnagar/encrypt0r/issues/9)) ([a4531b5](https://github.com/kunalnagar/encrypt0r/commit/a4531b5a7f0ceccec3c4681c29ce5a8fc3f2de30))
- Fix vulnerabilities ([#8](https://github.com/kunalnagar/encrypt0r/issues/8)) ([21d9fa8](https://github.com/kunalnagar/encrypt0r/commit/21d9fa811f922b785a528f50552832b48a352004))

### [3.2.2](https://github.com/kunalnagar/encrypt0r/compare/v3.2.1...v3.2.2) (2020-06-20)

### Bug Fixes

- package.json, package-lock.json & .snyk to reduce vulnerabilities ([#7](https://github.com/kunalnagar/encrypt0r/issues/7)) ([3882a0f](https://github.com/kunalnagar/encrypt0r/commit/3882a0f0dcbc6c09b00e05fcccf376d35fa308bb))

### Chores

- Release v3.2.2 ([eeeaeb2](https://github.com/kunalnagar/encrypt0r/commit/eeeaeb22a3290e36534304aa03d80538a148242c))

### [3.2.1](https://github.com/kunalnagar/encrypt0r/compare/v3.2.0...v3.2.1) (2020-06-12)

### Chores

- Fix Travis ([b0114c8](https://github.com/kunalnagar/encrypt0r/commit/b0114c8b6a79b7b131f550e25183b75fc536a836))
- Split GitHub actions ([#6](https://github.com/kunalnagar/encrypt0r/issues/6)) ([c219466](https://github.com/kunalnagar/encrypt0r/commit/c219466644a926f364a46d0200193e0fdfdde588))
- Switch back to Travis ([880a803](https://github.com/kunalnagar/encrypt0r/commit/880a803b620c25cd675202387daad8524fd48399))
- Trigger ([1a5bede](https://github.com/kunalnagar/encrypt0r/commit/1a5bedeaf40a6ad7d4f11fdfa0a5477e11e82ae5))
- Trigger run ([ea8661e](https://github.com/kunalnagar/encrypt0r/commit/ea8661e6d89d8a6365d984f0f149d39a241868da))
- Trigger run ([9821903](https://github.com/kunalnagar/encrypt0r/commit/982190343269a78eb217825a39ae496dcc039c34))

## [3.2.0](https://github.com/kunalnagar/encrypt0r/compare/v3.1.3...v3.2.0) (2020-06-06)

### Chores

- Fix vulnerabilities ([#5](https://github.com/kunalnagar/encrypt0r/issues/5)) ([7e50e6f](https://github.com/kunalnagar/encrypt0r/commit/7e50e6f4c8946c1248c0531a68585e2e559b38f1))

### [3.1.3](https://github.com/kunalnagar/encrypt0r/compare/v3.1.2...v3.1.3) (2020-04-25)

### Chores

- fix vulnerabilities ([a4680fd](https://github.com/kunalnagar/encrypt0r/commit/a4680fd2f5f6e55ef90968e2a0a4386d1688daf2))

### [3.1.2](https://github.com/kunalnagar/encrypt0r/compare/v3.1.1...v3.1.2) (2020-03-22)

### Chores

- **deps:** fix vulnerabilities ([e04b692](https://github.com/kunalnagar/encrypt0r/commit/e04b692cff0d015a790c17fb100b18dffbe1d604))

### [3.1.1](https://github.com/kunalnagar/encrypt0r/compare/v3.1.0...v3.1.1) (2020-03-16)

### Chores

- Upgrade node version ([#3](https://github.com/kunalnagar/encrypt0r/issues/3)) ([a6d892e](https://github.com/kunalnagar/encrypt0r/commit/a6d892e499c67b4d82a450e6f7e22c7053379a25))
- **docs:** add links to badges ([5028e35](https://github.com/kunalnagar/encrypt0r/commit/5028e353ffca1acf6c9ee1e1d312016df05d1d0c))
- **docs:** update badges ([9557d2a](https://github.com/kunalnagar/encrypt0r/commit/9557d2a9c8102227933b8f30ba59b4f9e04b1082))
- **tooling:** restrict node version ([69d82f7](https://github.com/kunalnagar/encrypt0r/commit/69d82f7fd28d6436807865723271de392b1ff563))

## [3.1.0](https://github.com/kunalnagar/encrypt0r/compare/v3.0.8...v3.1.0) (2020-02-26)

### Bug Fixes

- **travis:** revert back to old config ([622bba9](https://github.com/kunalnagar/encrypt0r/commit/622bba9caa7eab68c4f7e1e6908481b0222833f0))
- **travis:** skip cleanup true ([813e1f0](https://github.com/kunalnagar/encrypt0r/commit/813e1f00bf344295805652f19378fde97b7470e0))
- travis build ([58867af](https://github.com/kunalnagar/encrypt0r/commit/58867af3b42dc6d088971fe89111d3ba61cb2ecb))

### Chores

- add linting and better builds ([c8ec729](https://github.com/kunalnagar/encrypt0r/commit/c8ec7290b64a7e33bda132f6249cf30d41a30081))

### [3.0.8](https://github.com/kunalnagar/encrypt0r/compare/v3.0.7...v3.0.8) (2019-08-27)

### [3.0.7](https://github.com/kunalnagar/encrypt0r/compare/v3.0.6...v3.0.7) (2019-07-25)

### [3.0.6](https://github.com/kunalnagar/encrypt0r/compare/v3.0.5...v3.0.6) (2019-07-13)

### [3.0.5](https://github.com/kunalnagar/encrypt0r/compare/v3.0.4...v3.0.5) (2019-07-09)

### [3.0.4](https://github.com/kunalnagar/encrypt0r/compare/v3.0.3...v3.0.4) (2019-06-16)

### [3.0.3](https://github.com/kunalnagar/encrypt0r/compare/v3.0.2...v3.0.3) (2019-06-14)

### [3.0.2](https://github.com/kunalnagar/encrypt0r/compare/v3.0.1...v3.0.2) (2019-06-10)

### [3.0.1](https://github.com/kunalnagar/encrypt0r/compare/v3.0.0...v3.0.1) (2019-06-09)

## [3.0.0](https://github.com/kunalnagar/encrypt0r/compare/v2.0.5...v3.0.0) (2019-06-03)

### [2.0.5](https://github.com/kunalnagar/encrypt0r/compare/v2.0.4...v2.0.5) (2019-05-19)

### [2.0.4](https://github.com/kunalnagar/encrypt0r/compare/v2.0.3...v2.0.4) (2019-05-10)

### [2.0.3](https://github.com/kunalnagar/encrypt0r/compare/v2.0.1...v2.0.3) (2019-04-11)

### [2.0.1](https://github.com/kunalnagar/encrypt0r/compare/v2.0.0...v2.0.1) (2019-04-09)

## [2.0.0](https://github.com/kunalnagar/encrypt0r/compare/v1.0.2...v2.0.0) (2019-04-08)

### [1.0.2](https://github.com/kunalnagar/encrypt0r/compare/v1.0.1...v1.0.2) (2019-04-08)

### [1.0.1](https://github.com/kunalnagar/encrypt0r/compare/v1.0.0...v1.0.1) (2019-04-08)
