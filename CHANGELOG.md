# Changelog

## [0.2.0](https://github.com/zyx1121/stick/compare/v0.2.0...v0.2.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* stick, one tool for Linux and Windows hosts ([#5](https://github.com/zyx1121/stick/issues/5))

### Features

* MCP tools that run commands in tmux locally or over SSH ([#1](https://github.com/zyx1121/stick/issues/1)) ([9f1be35](https://github.com/zyx1121/stick/commit/9f1be3534bf6bbe6265b61874e6e0eccec1c38b1))
* stick, one tool for Linux and Windows hosts ([#5](https://github.com/zyx1121/stick/issues/5)) ([b895e9e](https://github.com/zyx1121/stick/commit/b895e9e1de9da98973d2624f518558707a0b0455))


### Bug fixes

* **exec:** explain why the posix runner refused its script folder ([#14](https://github.com/zyx1121/stick/issues/14)) ([18e70f0](https://github.com/zyx1121/stick/commit/18e70f0f2bd1f1a62967c71fc1a9aadae0693494))
* **exec:** save posix scripts in a private 0700 folder and sweep old ones ([#11](https://github.com/zyx1121/stick/issues/11)) ([a5aa59f](https://github.com/zyx1121/stick/commit/a5aa59f0eb14a5786e0fa604a3335fd9664c4d01))
* **exec:** save Windows scripts in %TEMP%\stick and sweep old ones ([#16](https://github.com/zyx1121/stick/issues/16)) ([6905dc3](https://github.com/zyx1121/stick/commit/6905dc398fa2e188d649656886bffb89b7ab1609))
* **exec:** tell a script that exits 255 from an ssh failure ([#10](https://github.com/zyx1121/stick/issues/10)) ([2197d72](https://github.com/zyx1121/stick/commit/2197d72e8cebfaeb8a1df3143ce12d9245f62d99))
* **exec:** tighten the posix runner sweep and cover more refusal paths ([#15](https://github.com/zyx1121/stick/issues/15)) ([f1c5f4e](https://github.com/zyx1121/stick/commit/f1c5f4ef0b48fff4beb1e15887468a613929ffd1))
* stop the Windows program when exec times out ([#9](https://github.com/zyx1121/stick/issues/9)) ([cac882b](https://github.com/zyx1121/stick/commit/cac882b986f05d8fbb0610c43946c9dd2e8860f6))


### Continuous integration

* align with the house repo standard ([#20](https://github.com/zyx1121/stick/issues/20)) ([dcee8af](https://github.com/zyx1121/stick/commit/dcee8af56873d49c3d792041d85684b9e246e49c))
