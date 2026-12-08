# Changelog

## [2.0.1](https://github.com/grafana/plugin-actions/compare/bundle-types/v2.0.0...bundle-types/v2.0.1) (2026-12-08)


### 🔧 Chores

* **deps:** update actions/setup-node action to v7.2.0 ([#503](https://github.com/grafana/plugin-actions/issues/503)) ([2f439af](https://github.com/grafana/plugin-actions/commit/2f439af81184a35a7ab30809331fbd18939cc653))

## [2.0.0](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.8...bundle-types/v2.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* default to Node 22 in the Node-based actions ([#419](https://github.com/grafana/plugin-actions/issues/419))

### 🎉 Features

* default to Node 22 in the Node-based actions ([#419](https://github.com/grafana/plugin-actions/issues/419)) ([e7a39d2](https://github.com/grafana/plugin-actions/commit/e7a39d2fcaab23b3e31b86d6491a1da50c0317a2))

## [1.0.8](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.7...bundle-types/v1.0.8) (2026-10-20)


### 🔧 Chores

* **deps:** update actions/setup-node action to v7.1.0 ([#375](https://github.com/grafana/plugin-actions/issues/375)) ([424d2aa](https://github.com/grafana/plugin-actions/commit/424d2aa5cc9b580ffc102090577cd4793a0f0b6e))

## [1.0.7](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.6...bundle-types/v1.0.7) (2026-09-17)


### 🔧 Chores

* **deps:** update grafana/shared-workflows/create-github-app-token action to v1.0 ([#340](https://github.com/grafana/plugin-actions/issues/340)) ([3ed6f36](https://github.com/grafana/plugin-actions/commit/3ed6f3627b87e1739f3cc98df20c0cf2d9a557da))

## [1.0.6](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.5...bundle-types/v1.0.6) (2026-08-04)


### 🔧 Chores

* **deps:** update actions/setup-node action to v6.5.0 ([#283](https://github.com/grafana/plugin-actions/issues/283)) ([89f1c1f](https://github.com/grafana/plugin-actions/commit/89f1c1f9c776caabdd2ae0f2a087a64d341a4866))
* **deps:** update actions/setup-node action to v7 ([#297](https://github.com/grafana/plugin-actions/issues/297)) ([1e7bc28](https://github.com/grafana/plugin-actions/commit/1e7bc2891527edea2c5e682c8fe2e4451d4dab08))

## [1.0.5](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.4...bundle-types/v1.0.5) (2026-07-13)


### 🔧 Chores

* **deps:** update actions/setup-node action to v6.4.0 ([#260](https://github.com/grafana/plugin-actions/issues/260)) ([3e30713](https://github.com/grafana/plugin-actions/commit/3e30713c15032f5f007990895f670109433ca871))

## [1.0.4](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.3...bundle-types/v1.0.4) (2026-07-13)


### 🐛 Bug Fixes

* **bundle-types:** migrate to GATB and use GitHub API for signed commits ([#242](https://github.com/grafana/plugin-actions/issues/242)) ([ecd09d3](https://github.com/grafana/plugin-actions/commit/ecd09d3a463b23927e5f6cb73c131e3f114ca451))

## [1.0.3](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.2...bundle-types/v1.0.3) (2026-02-24)


### 🔧 Chores

* **deps:** update actions/create-github-app-token action to v2.1.4 ([#144](https://github.com/grafana/plugin-actions/issues/144)) ([fc465c0](https://github.com/grafana/plugin-actions/commit/fc465c0c762933c2824ffe71bc3c59676a88b1f2))
* **deps:** update actions/setup-node action to v5 ([#164](https://github.com/grafana/plugin-actions/issues/164)) ([78fa21c](https://github.com/grafana/plugin-actions/commit/78fa21caec491398393602502ae28fe3184c3a13))
* **deps:** update actions/setup-node action to v6 ([#175](https://github.com/grafana/plugin-actions/issues/175)) ([8e19900](https://github.com/grafana/plugin-actions/commit/8e19900577d14a8ac66c5e8299ce51522590c219))

## [1.0.2](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.1...bundle-types/v1.0.2) (2025-08-04)


### 📝 Documentation

* adding comments to tag where versions should be updated ([#103](https://github.com/grafana/plugin-actions/issues/103)) ([f04e214](https://github.com/grafana/plugin-actions/commit/f04e21488739016924156a57530ff8cb99041232))

## [1.0.1](https://github.com/grafana/plugin-actions/compare/bundle-types/v1.0.0...bundle-types/v1.0.1) (2025-07-21)


### 🐛 Bug Fixes

* **bundle-types:** use tibdex github app action so repos can find extension-types repo ([4a590d9](https://github.com/grafana/plugin-actions/commit/4a590d9d56d6b13940d3ad48f186d2752ece7d36))


### 🔧 Chores

* replace github-actiosn with plugins platform bot ([#76](https://github.com/grafana/plugin-actions/issues/76)) ([b788be6](https://github.com/grafana/plugin-actions/commit/b788be6746403ff9bae26d5e800794f2a5620b4c))
* switch back to official auth action ([#64](https://github.com/grafana/plugin-actions/issues/64)) ([7d391ab](https://github.com/grafana/plugin-actions/commit/7d391ab144fd10a78792386c7673a3b6feedf38b))
* Update workflows ([#62](https://github.com/grafana/plugin-actions/issues/62)) ([7d3424c](https://github.com/grafana/plugin-actions/commit/7d3424c2ecf660e43bb1ca90d877754575cf2e16))
* Use get-vault-secrets without exporting env variables ([#78](https://github.com/grafana/plugin-actions/issues/78)) ([15cf074](https://github.com/grafana/plugin-actions/commit/15cf0740d77683dddfedd2de814fc5b76556dbdd))
