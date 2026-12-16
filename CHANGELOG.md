# Changelog

## [2.4.2](https://github.com/roadrunner-php/services/compare/2.4.1...2.4.2) (2026-12-16)


### Dependencies

* require google/protobuf 4.31.1 ([#36](https://github.com/roadrunner-php/services/issues/36)) ([fcdac44](https://github.com/roadrunner-php/services/commit/fcdac4425095fe189e6d588b88365a90a6cd9c4b))


### Code Refactoring

* move Psalm to vendor-bin and upgrade to Psalm 7 ([#28](https://github.com/roadrunner-php/services/issues/28)) ([3d084b1](https://github.com/roadrunner-php/services/commit/3d084b18028260bf57102ba49e39555e34df3973))

## [2.4.1](https://github.com/roadrunner-php/services/compare/2.4.0...2.4.1) (2026-10-19)


### Bug Fixes

* require roadrunner/roadrunner instead of spiral/roadrunner ([2286f8c](https://github.com/roadrunner-php/services/commit/2286f8c3163391b64e460edeaef2d3a7c6d117c7))

## [2.4.0](https://github.com/roadrunner-php/services/compare/2.3.0...2.4.0) (2026-10-10)


### Features

* migrate tests to Testo, require PHP 8.2 ([#21](https://github.com/roadrunner-php/services/issues/21)) ([a870150](https://github.com/roadrunner-php/services/commit/a8701509eab2d34b4d9a1b5e28dff84a4be444a8))
* support RoadRunner v3 ([#14](https://github.com/roadrunner-php/services/issues/14)) ([53354a5](https://github.com/roadrunner-php/services/commit/53354a52ea31a3ca1d800df16310b84861284da7))


### Bug Fixes

* declare the statuses() error key as present and nullable ([#24](https://github.com/roadrunner-php/services/issues/24)) ([6d866a3](https://github.com/roadrunner-php/services/commit/6d866a3e48b23b5c14b0526d3897b293c15da15d))


### Documentation

* refresh README ([#18](https://github.com/roadrunner-php/services/issues/18)) ([70100de](https://github.com/roadrunner-php/services/commit/70100dee7431a931c72e66e4363ddb96ceb7e5d2))


### Dependencies

* allow google/protobuf 5 ([e34c1f0](https://github.com/roadrunner-php/services/commit/e34c1f01208baf974c28ac04b07c11825f089b8d))


### Code Refactoring

* drop the redundant Status assertion in Manager::statuses() ([6d866a3](https://github.com/roadrunner-php/services/commit/6d866a3e48b23b5c14b0526d3897b293c15da15d))
