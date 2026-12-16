# Changelog

## Unreleased

* **scope:** the placeholder image tag (`-arm64`/`-amd64`) follows the scope architecture ([#99](https://github.com/nullplatform/scopes-lambda/pull/99))

## [0.14.2](https://github.com/nullplatform/scopes-lambda/compare/v0.14.1...v0.14.2) (2026-12-16)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.7 to 2.0.9 ([#132](https://github.com/nullplatform/scopes-lambda/issues/132)) ([fb01d1e](https://github.com/nullplatform/scopes-lambda/commit/fb01d1e000b39ecbbb6757af779e95f7eda0d56d))

## [0.14.1](https://github.com/nullplatform/scopes-lambda/compare/v0.14.0...v0.14.1) (2026-12-09)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.11 ([#130](https://github.com/nullplatform/scopes-lambda/issues/130)) ([9743f64](https://github.com/nullplatform/scopes-lambda/commit/9743f6428004515cedf3f13e31efafc333f349b9))

## [0.14.0](https://github.com/nullplatform/scopes-lambda/compare/v0.13.4...v0.14.0) (2026-11-20)


### Features

* **deployment:** group Lambda deployment steps into tracing stages ([380d816](https://github.com/nullplatform/scopes-lambda/commit/380d8168b73fa6f2fdb2666e8b2d0bf4a022a53f))
* **deployment:** group Lambda deployment steps into tracing stages ([51eeb35](https://github.com/nullplatform/scopes-lambda/commit/51eeb358a9a5032f67fb640590d315c5477e1f85))

## [0.13.4](https://github.com/nullplatform/scopes-lambda/compare/v0.13.3...v0.13.4) (2026-11-17)


### Bug Fixes

* **diagnose:** remove duplicated traced tag in load_functions step ([e032337](https://github.com/nullplatform/scopes-lambda/commit/e0323372aef1bdbda700d9c6394d018abdb8b7f5))
* **diagnose:** remove duplicated traced tag in load_functions step ([6e93d54](https://github.com/nullplatform/scopes-lambda/commit/6e93d5488da7f3d3181c7ea39f8b145ff25de518))

## [0.13.3](https://github.com/nullplatform/scopes-lambda/compare/v0.13.2...v0.13.3) (2026-11-16)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.9 ([#124](https://github.com/nullplatform/scopes-lambda/issues/124)) ([f1f7b50](https://github.com/nullplatform/scopes-lambda/commit/f1f7b50e8f6ef411546d4cbceca8f86e5fbe999c))

## [0.13.2](https://github.com/nullplatform/scopes-lambda/compare/v0.13.1...v0.13.2) (2026-11-12)


### Miscellaneous Chores

* release 0.13.2 ([24e5d65](https://github.com/nullplatform/scopes-lambda/commit/24e5d65b0d7c4cb1877c4892587a2b785870dfba))

## [0.13.1](https://github.com/nullplatform/scopes-lambda/compare/v0.13.0...v0.13.1) (2026-11-10)


### Bug Fixes

* **assume-role:** resolve the IAM provider from the scope's NRN ([c1860c3](https://github.com/nullplatform/scopes-lambda/commit/c1860c3a6e3f84407da64f9f91237f85981da31f))

## [0.13.0](https://github.com/nullplatform/scopes-lambda/compare/v0.12.2...v0.13.0) (2026-11-10)


### Features

* **package:** publish as "AWS Lambda" with the np-aws-lambda slug ([c24d02f](https://github.com/nullplatform/scopes-lambda/commit/c24d02fe5e7543478e1fcaf48f7286177dd449a1))
* **package:** publish the scope as a global package ([11429fa](https://github.com/nullplatform/scopes-lambda/commit/11429facee8c3f021b5871b768c8803318bc975b))
* **publish:** a prerelease does not move the package default ([ea956dd](https://github.com/nullplatform/scopes-lambda/commit/ea956ddba95c68a7b1c3d7ad227139c1030ad351))

## [0.12.2](https://github.com/nullplatform/scopes-lambda/compare/v0.12.1...v0.12.2) (2026-11-02)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.2 ([#105](https://github.com/nullplatform/scopes-lambda/issues/105)) ([c04fbad](https://github.com/nullplatform/scopes-lambda/commit/c04fbad0d0526f973ace85f2822d5f08fa4ec8cd))

## [0.12.1](https://github.com/nullplatform/scopes-lambda/compare/v0.12.0...v0.12.1) (2026-11-02)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.6 to 2.0.7 ([#104](https://github.com/nullplatform/scopes-lambda/issues/104)) ([0e76871](https://github.com/nullplatform/scopes-lambda/commit/0e76871cff5d7496fa03bcdbcce56a670775be25))

## [0.12.0](https://github.com/nullplatform/scopes-lambda/compare/v0.11.2...v0.12.0) (2026-11-02)


### Features

* **tracing:** trace lambda workflows and failure causes ([#96](https://github.com/nullplatform/scopes-lambda/issues/96)) ([878994e](https://github.com/nullplatform/scopes-lambda/commit/878994ec5dfec2ca831897d9c9de45b9321bc2be))

## [0.11.2](https://github.com/nullplatform/scopes-lambda/compare/v0.11.1...v0.11.2) (2026-10-27)


### Bug Fixes

* **specs:** keep every deployment type valid when restricting ([0920f3e](https://github.com/nullplatform/scopes-lambda/commit/0920f3eee2a9b9d4125aff5cbb8c071faa64ae13))

## [0.11.1](https://github.com/nullplatform/scopes-lambda/compare/v0.11.0...v0.11.1) (2026-10-26)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.3 to 2.0.6 ([290c81a](https://github.com/nullplatform/scopes-lambda/commit/290c81a53cbe9f30baa8dd05734e33e9e7874b17))
* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.3 to 2.0.6 ([1445815](https://github.com/nullplatform/scopes-lambda/commit/1445815704dfc7db56818fa36435c9aec5f543c4))

## [0.11.0](https://github.com/nullplatform/scopes-lambda/compare/v0.10.0...v0.11.0) (2026-10-23)


### Features

* **scope:** match the placeholder image tag to the scope architecture ([#99](https://github.com/nullplatform/scopes-lambda/issues/99)) ([d10146d](https://github.com/nullplatform/scopes-lambda/commit/d10146d7a28e12fcc6b58a1c55d13797c859c25d))

## [0.10.0](https://github.com/nullplatform/scopes-lambda/compare/v0.9.2...v0.10.0) (2026-10-16)


### Features

* **specs:** configurable deployment types ([c86fb70](https://github.com/nullplatform/scopes-lambda/commit/c86fb7050527e4b5d28df0677e9a72cb92202f94))

## [0.9.2](https://github.com/nullplatform/scopes-lambda/compare/v0.9.1...v0.9.2) (2026-10-16)


### Bug Fixes

* **deps:** bump nullplatform/scopes/worker-bridge from 2.0.1 to 2.0.3 ([#90](https://github.com/nullplatform/scopes-lambda/issues/90)) ([3da98b0](https://github.com/nullplatform/scopes-lambda/commit/3da98b0b5144c57043db253e19ff9853dc5ee2df))

## [0.9.1](https://github.com/nullplatform/scopes-lambda/compare/v0.9.0...v0.9.1) (2026-10-09)


### Bug Fixes

* **scope:** allow the state bucket to live in another region ([#88](https://github.com/nullplatform/scopes-lambda/issues/88)) ([6d4ad6c](https://github.com/nullplatform/scopes-lambda/commit/6d4ad6ca6691e8123d7361964feb44df56e34046))

## [0.9.0](https://github.com/nullplatform/scopes-lambda/compare/v0.8.3...v0.9.0) (2026-10-06)


### Features

* run the worker image as a non-root user ([#85](https://github.com/nullplatform/scopes-lambda/issues/85)) ([b0e6ffd](https://github.com/nullplatform/scopes-lambda/commit/b0e6ffd8eac09bd3697401e001784600931ca663))

## [0.8.3](https://github.com/nullplatform/scopes-lambda/compare/v0.8.2...v0.8.3) (2026-10-02)


### Bug Fixes

* **deps:** update dependency opentofu/opentofu to v1.13.1 ([#82](https://github.com/nullplatform/scopes-lambda/issues/82)) ([c740042](https://github.com/nullplatform/scopes-lambda/commit/c7400428e1a584ef42a3ad6e0ea3130170a45efc))

## [0.8.2](https://github.com/nullplatform/scopes-lambda/compare/v0.8.1...v0.8.2) (2026-09-30)


### Bug Fixes

* **scope:** make the diagnose actions run and report results ([#78](https://github.com/nullplatform/scopes-lambda/issues/78)) ([689186b](https://github.com/nullplatform/scopes-lambda/commit/689186b65f6015cff0a638c54fc6356d0a7b5aad))

## [0.8.1](https://github.com/nullplatform/scopes-lambda/compare/v0.8.0...v0.8.1) (2026-09-23)


### Bug Fixes

* **scope:** declare the provider categories the workflows read ([#76](https://github.com/nullplatform/scopes-lambda/issues/76)) ([3dbc7f7](https://github.com/nullplatform/scopes-lambda/commit/3dbc7f7818058b0517bcb0899c4e0f110e3f8e0a))
* **scope:** publish the dead letter queue to the version the alias serves ([#75](https://github.com/nullplatform/scopes-lambda/issues/75)) ([520d04d](https://github.com/nullplatform/scopes-lambda/commit/520d04d6a229f07d780781e4dad33009e99c381e))

## [0.8.0](https://github.com/nullplatform/scopes-lambda/compare/v0.7.4...v0.8.0) (2026-09-23)


### Features

* **scope:** grant KMS on a dead letter target encrypted with a CMK ([#73](https://github.com/nullplatform/scopes-lambda/issues/73)) ([77f54f4](https://github.com/nullplatform/scopes-lambda/commit/77f54f4ec43913947610fdc5c195b4eb2fd8ce69))


### Bug Fixes

* **scope:** don't revoke invoke permissions when the config is unreadable ([#72](https://github.com/nullplatform/scopes-lambda/issues/72)) ([62c9cd4](https://github.com/nullplatform/scopes-lambda/commit/62c9cd4d1eb89aa34048bc755d8e87909f3c6864))

## [0.7.4](https://github.com/nullplatform/scopes-lambda/compare/v0.7.3...v0.7.4) (2026-09-23)


### Bug Fixes

* **scope:** stop update-scope from skipping its last three steps ([#70](https://github.com/nullplatform/scopes-lambda/issues/70)) ([9402135](https://github.com/nullplatform/scopes-lambda/commit/9402135bd38386daa949bb79f5fcffa6bfd7e749))

## [0.7.3](https://github.com/nullplatform/scopes-lambda/compare/v0.7.2...v0.7.3) (2026-09-23)


### Bug Fixes

* post-merge cleanup — red tests, exit convention, install pin ([#66](https://github.com/nullplatform/scopes-lambda/issues/66)) ([9636a59](https://github.com/nullplatform/scopes-lambda/commit/9636a59b07fd2bfd140ea143c4b89cd4f4764a65))

## [0.7.2](https://github.com/nullplatform/scopes-lambda/compare/v0.7.1...v0.7.2) (2026-09-22)


### Bug Fixes

* **scope:** look up the placeholder in the registry the URI names ([#67](https://github.com/nullplatform/scopes-lambda/issues/67)) ([f2a7ff8](https://github.com/nullplatform/scopes-lambda/commit/f2a7ff80ef7f5d832a24335a6f5f9dd8548911c8))

## [0.7.1](https://github.com/nullplatform/scopes-lambda/compare/v0.7.0...v0.7.1) (2026-09-21)


### Bug Fixes

* **scope:** don't block delete when the Lambda function is already gone ([#55](https://github.com/nullplatform/scopes-lambda/issues/55)) ([f415ce9](https://github.com/nullplatform/scopes-lambda/commit/f415ce9f7b808a26d5e737834d86ce1b077be1e9))

## [0.7.0](https://github.com/nullplatform/scopes-lambda/compare/v0.6.0...v0.7.0) (2026-09-21)


### Features

* **lambda:** external invoke permissions, function DLQ and scope identity metadata ([#46](https://github.com/nullplatform/scopes-lambda/issues/46)) ([97ad426](https://github.com/nullplatform/scopes-lambda/commit/97ad426057068386ffcd06ece37f7e76cc2bc615))

## [0.6.0](https://github.com/nullplatform/scopes-lambda/compare/v0.5.1...v0.6.0) (2026-09-18)


### Features

* dependabot for base image bumps ([9842bb7](https://github.com/nullplatform/scopes-lambda/commit/9842bb7cfbcee3cc16f39a2aa6831039a04bacab))
* dependabot for base image bumps ([7bf0578](https://github.com/nullplatform/scopes-lambda/commit/7bf057870ead4861a74a34ccf158ee33a50feaca))


### Bug Fixes

* **ci:** auto-merge the release PR from workflow_run; Dependabot commits as fix(deps) ([bd11e9c](https://github.com/nullplatform/scopes-lambda/commit/bd11e9cc807cd160bb9061c2051d588dcb07489e))
* **deps:** bump nullplatform/scopes/worker-bridge from 1.0.0 to 1.1.1 ([6344f4c](https://github.com/nullplatform/scopes-lambda/commit/6344f4c387ab50da80d3e21adfe34fd2b37ded3d))

## [0.5.1](https://github.com/nullplatform/scopes-lambda/compare/v0.5.0...v0.5.1) (2026-09-14)


### Bug Fixes

* **deps:** bump OpenTofu to 1.12.6 ([#51](https://github.com/nullplatform/scopes-lambda/issues/51)) ([0dc177a](https://github.com/nullplatform/scopes-lambda/commit/0dc177a606519a0c31a485276a793932448de49b))

## [0.5.0](https://github.com/nullplatform/scopes-lambda/compare/v0.4.0...v0.5.0) (2026-09-05)


### Features

* add terraform module to install the lambda scope ([0020bd1](https://github.com/nullplatform/scopes-lambda/commit/0020bd133a61047dd21ed1713756670cee7d6af1))
* add terraform module to install the lambda scope ([9ea41c3](https://github.com/nullplatform/scopes-lambda/commit/9ea41c3514ed7d3f5ad1339c0931ec0500892ddf))
* build lambda worker image on worker-bridge base + register artifact ([4f15889](https://github.com/nullplatform/scopes-lambda/commit/4f15889dfc0fc2fdc94aceb6373f502f810a94bd))
* build lambda worker image on worker-bridge base + register artifact ([7e57fa5](https://github.com/nullplatform/scopes-lambda/commit/7e57fa5179c28a970f7cd56a65ab28452a5aaaf5))


### Bug Fixes

* **assume-role:** resolve the IAM provider by category instead of specification slug ([#50](https://github.com/nullplatform/scopes-lambda/issues/50)) ([348a1c9](https://github.com/nullplatform/scopes-lambda/commit/348a1c94ef6d19094de6ba7f348ed04dd0a6aea3))
* **docker:** bump tofu to 1.10.10 and retry its download ([#42](https://github.com/nullplatform/scopes-lambda/issues/42)) ([fda68df](https://github.com/nullplatform/scopes-lambda/commit/fda68df107a9f3aa655b5f56f1fcdca0c6684cb2))
* **docker:** install OpenTofu &gt;= 1.10 instead of alpine's 1.7.2 ([b10067b](https://github.com/nullplatform/scopes-lambda/commit/b10067b5e461889ac62411bb623e569ec4e6b81d))
* **docker:** install OpenTofu &gt;= 1.10 instead of alpine's 1.7.2 ([055b7ed](https://github.com/nullplatform/scopes-lambda/commit/055b7ed6377c2d365a905e612eb85e5df9c07473))

## [0.4.0](https://github.com/nullplatform/scopes-lambda/compare/v0.3.2...v0.4.0) (2026-09-02)


### Features

* add terraform module to install the lambda scope ([0020bd1](https://github.com/nullplatform/scopes-lambda/commit/0020bd133a61047dd21ed1713756670cee7d6af1))
* add terraform module to install the lambda scope ([9ea41c3](https://github.com/nullplatform/scopes-lambda/commit/9ea41c3514ed7d3f5ad1339c0931ec0500892ddf))

## [0.3.2](https://github.com/nullplatform/scopes-lambda/compare/v0.3.1...v0.3.2) (2026-08-26)


### Bug Fixes

* **docker:** bump tofu to 1.10.10 and retry its download ([#42](https://github.com/nullplatform/scopes-lambda/issues/42)) ([fda68df](https://github.com/nullplatform/scopes-lambda/commit/fda68df107a9f3aa655b5f56f1fcdca0c6684cb2))

## [0.3.1](https://github.com/nullplatform/scopes-lambda/compare/v0.3.0...v0.3.1) (2026-08-10)


### Bug Fixes

* **docker:** install OpenTofu &gt;= 1.10 instead of alpine's 1.7.2 ([b10067b](https://github.com/nullplatform/scopes-lambda/commit/b10067b5e461889ac62411bb623e569ec4e6b81d))
* **docker:** install OpenTofu &gt;= 1.10 instead of alpine's 1.7.2 ([055b7ed](https://github.com/nullplatform/scopes-lambda/commit/055b7ed6377c2d365a905e612eb85e5df9c07473))

## [0.3.0](https://github.com/nullplatform/scopes-lambda/compare/v0.2.0...v0.3.0) (2026-08-07)


### Features

* build lambda worker image on worker-bridge base + register artifact ([4f15889](https://github.com/nullplatform/scopes-lambda/commit/4f15889dfc0fc2fdc94aceb6373f502f810a94bd))
* build lambda worker image on worker-bridge base + register artifact ([7e57fa5](https://github.com/nullplatform/scopes-lambda/commit/7e57fa5179c28a970f7cd56a65ab28452a5aaaf5))
* **lambda:** declare the scope's available actions in its spec ([#35](https://github.com/nullplatform/scopes-lambda/issues/35)) ([7766a59](https://github.com/nullplatform/scopes-lambda/commit/7766a5926e16934cb6f67692ac484888a89421ca))


### Bug Fixes

* **lambda:** repair the metrics catalog and resolve each metric's statistic ([#33](https://github.com/nullplatform/scopes-lambda/issues/33)) ([a4642cc](https://github.com/nullplatform/scopes-lambda/commit/a4642cc3e1c46543f11165a3df4d6397d74b9bdc))

## [0.2.0](https://github.com/nullplatform/scopes-lambda/compare/v0.1.0...v0.2.0) (2026-07-31)


### Features

* add dynamic assume role support via scope-configurations provider ([085964a](https://github.com/nullplatform/scopes-lambda/commit/085964ac38c51559cf583e68469cc20c750d4962))
* add requirements module with IAM policies for Lambda scope operations ([d9ff61b](https://github.com/nullplatform/scopes-lambda/commit/d9ff61bbf712c2c39ea3479338aef5bf1afb88c7))
* **assume-role:** resolve role ARN from nullplatform IAM provider by selector ([779eef9](https://github.com/nullplatform/scopes-lambda/commit/779eef99afc7b328103b3b3b665c10b64d2efe97))
* dynamic assume-role support, configurable placeholder image & install tofu consolidation ([847e5fd](https://github.com/nullplatform/scopes-lambda/commit/847e5fd85650dedeac5b2db07caa9dc83117527b))
* **iam:** make Lambda execution-role prefix configurable ([23e2515](https://github.com/nullplatform/scopes-lambda/commit/23e25154a706e45f6101b23ff5561f7555e97123))
* **lambda:** optional public ALB in requirements module ([#30](https://github.com/nullplatform/scopes-lambda/issues/30)) ([fae610e](https://github.com/nullplatform/scopes-lambda/commit/fae610ebcd058165a093763775d99d9859ba1f76))
* **lambda:** update ZIP runtime list and default to nodejs22.x ([#31](https://github.com/nullplatform/scopes-lambda/issues/31)) ([d5982f0](https://github.com/nullplatform/scopes-lambda/commit/d5982f0326b14c43c2ad87119be441415a83c371))
* **placeholder:** make placeholder image configurable via PLACEHOLDER_IMAGE_URI_DEFAULT ([bd26af4](https://github.com/nullplatform/scopes-lambda/commit/bd26af424b97875ca50fbc16da8a0d06753f3ce6))
* **workflows:** assume IAM role via dedicated first step in every workflow ([5109c0e](https://github.com/nullplatform/scopes-lambda/commit/5109c0ef721f5128580bc8ba545658cb380e3fa8))


### Bug Fixes

* correct nullplatform provider version constraint in specs/tofu ([d49d2b9](https://github.com/nullplatform/scopes-lambda/commit/d49d2b983a2db8bd980a92173a2fd865316ee6a1))
* **deploy:** add missing diagnose.yaml workflow for diagnose-deployment action ([c04e9cc](https://github.com/nullplatform/scopes-lambda/commit/c04e9cc67aaa1f4de47fda2630417d7f51cb87db))
* **deploy:** ensure Lambda pull policy on the image's ECR repo before update ([2dc0a3e](https://github.com/nullplatform/scopes-lambda/commit/2dc0a3ef0836d525000998870cf106682ad01784))
* **iam:** add modern CloudWatch Logs tagging actions to lambda requirements policy ([b9e41d3](https://github.com/nullplatform/scopes-lambda/commit/b9e41d3bfdde1586a6f89cbb61e3b76b8a203ac2))
* **iam:** prefix lambda execution role with np-lambda- to match requirements policy ([97121e4](https://github.com/nullplatform/scopes-lambda/commit/97121e48ce48a57544fab74f987c213e2b61a1e3))
* read TOFU_STATE_BUCKET from .provider.aws_state_bucket as fallback ([3f89288](https://github.com/nullplatform/scopes-lambda/commit/3f89288f8b0246beb6011658249c6ef65e904d2a))
* remove automatic arch suffix from placeholder image URI ([fc8bc76](https://github.com/nullplatform/scopes-lambda/commit/fc8bc760f83316b69a07fb2eb3c32feb91da02c5))
* **specs/tofu:** bump aws provider constraint to ~&gt; 6.47.0 ([6752bee](https://github.com/nullplatform/scopes-lambda/commit/6752beefd4ebc313c936efd46c8d3e027b4022fe))
* **specs:** derive asset_type from deployment_type ([fa34054](https://github.com/nullplatform/scopes-lambda/commit/fa34054828af58dd6e6e0ba4bbd41628b8f5ca71))
* surface sts:AssumeRole errors to stdout for visibility in NP logs ([33842ec](https://github.com/nullplatform/scopes-lambda/commit/33842ec3194eee25162bddc5669cd0035a18bcd7))
* **tofu:** surface tofu apply stderr to stdout for visibility in NP logs ([684d9f7](https://github.com/nullplatform/scopes-lambda/commit/684d9f7fd5aab98a2686e55901fa62b27db9a9a1))
* use exact PLACEHOLDER_IMAGE_URI when explicitly set, skip arch suffix ([14d3ad5](https://github.com/nullplatform/scopes-lambda/commit/14d3ad54b4ee082c44037b4b1f746f0b45c35705))

## [0.1.0](https://github.com/nullplatform/scopes-lambda/compare/0.0.1...v0.1.0) (2026-07-31)


### Features

* add dynamic assume role support via scope-configurations provider ([085964a](https://github.com/nullplatform/scopes-lambda/commit/085964ac38c51559cf583e68469cc20c750d4962))
* add OpenTofu installation setup for Lambda scope ([#4](https://github.com/nullplatform/scopes-lambda/issues/4)) ([3439713](https://github.com/nullplatform/scopes-lambda/commit/343971373056cafe8dcf0e28991fce31b5beb058))
* add permissions boundary support to Lambda execution role ([#10](https://github.com/nullplatform/scopes-lambda/issues/10)) ([f4d893b](https://github.com/nullplatform/scopes-lambda/commit/f4d893b6c2dd761e703e6924f1e30a1d1e0815fa))
* add requirements module with IAM policies for Lambda scope operations ([d9ff61b](https://github.com/nullplatform/scopes-lambda/commit/d9ff61bbf712c2c39ea3479338aef5bf1afb88c7))
* adjust configuration ([#8](https://github.com/nullplatform/scopes-lambda/issues/8)) ([edecc50](https://github.com/nullplatform/scopes-lambda/commit/edecc502a1bfd0fa022c75212fe70a50a7ac472b))
* adjust configuration ([#9](https://github.com/nullplatform/scopes-lambda/issues/9)) ([47c2c57](https://github.com/nullplatform/scopes-lambda/commit/47c2c57e0cab77baf9780a7749c91362ab322983))
* adjust values ([#7](https://github.com/nullplatform/scopes-lambda/issues/7)) ([425d397](https://github.com/nullplatform/scopes-lambda/commit/425d397d1a418889f42b62c75ff3a67d00d07719))
* asset types support ([#3](https://github.com/nullplatform/scopes-lambda/issues/3)) ([6f58a3a](https://github.com/nullplatform/scopes-lambda/commit/6f58a3a5cebb9971f8a5a63e1d072049e2edca8b))
* **assume-role:** resolve role ARN from nullplatform IAM provider by selector ([779eef9](https://github.com/nullplatform/scopes-lambda/commit/779eef99afc7b328103b3b3b665c10b64d2efe97))
* dynamic assume-role support, configurable placeholder image & install tofu consolidation ([847e5fd](https://github.com/nullplatform/scopes-lambda/commit/847e5fd85650dedeac5b2db07caa9dc83117527b))
* **iam:** make Lambda execution-role prefix configurable ([23e2515](https://github.com/nullplatform/scopes-lambda/commit/23e25154a706e45f6101b23ff5561f7555e97123))
* implement entrypoints and base configuration for specs ([b34586f](https://github.com/nullplatform/scopes-lambda/commit/b34586f15daeac56c1f1c4ecd02757cfecb5dc3f))
* **install/specs:** add scope-configuration.json.tpl ([e39b5bf](https://github.com/nullplatform/scopes-lambda/commit/e39b5bfd24e956917327d8625d7f44401ece6b78))
* **install/specs:** add scope-configuration.json.tpl ([e25024b](https://github.com/nullplatform/scopes-lambda/commit/e25024b0d2be49c448dda25e28d9008f968a4600))
* **lambda:** optional public ALB in requirements module ([#30](https://github.com/nullplatform/scopes-lambda/issues/30)) ([fae610e](https://github.com/nullplatform/scopes-lambda/commit/fae610ebcd058165a093763775d99d9859ba1f76))
* **lambda:** update ZIP runtime list and default to nodejs22.x ([#31](https://github.com/nullplatform/scopes-lambda/issues/31)) ([d5982f0](https://github.com/nullplatform/scopes-lambda/commit/d5982f0326b14c43c2ad87119be441415a83c371))
* **placeholder:** make placeholder image configurable via PLACEHOLDER_IMAGE_URI_DEFAULT ([bd26af4](https://github.com/nullplatform/scopes-lambda/commit/bd26af424b97875ca50fbc16da8a0d06753f3ce6))
* tofu refactor ([#13](https://github.com/nullplatform/scopes-lambda/issues/13)) ([e753833](https://github.com/nullplatform/scopes-lambda/commit/e753833c283daec0df57ee51feae64412226138e))
* **workflows:** assume IAM role via dedicated first step in every workflow ([5109c0e](https://github.com/nullplatform/scopes-lambda/commit/5109c0ef721f5128580bc8ba545658cb380e3fa8))


### Bug Fixes

* correct nullplatform provider version constraint in specs/tofu ([d49d2b9](https://github.com/nullplatform/scopes-lambda/commit/d49d2b983a2db8bd980a92173a2fd865316ee6a1))
* **deploy:** add missing diagnose.yaml workflow for diagnose-deployment action ([c04e9cc](https://github.com/nullplatform/scopes-lambda/commit/c04e9cc67aaa1f4de47fda2630417d7f51cb87db))
* **deploy:** ensure Lambda pull policy on the image's ECR repo before update ([2dc0a3e](https://github.com/nullplatform/scopes-lambda/commit/2dc0a3ef0836d525000998870cf106682ad01784))
* **iam:** add modern CloudWatch Logs tagging actions to lambda requirements policy ([b9e41d3](https://github.com/nullplatform/scopes-lambda/commit/b9e41d3bfdde1586a6f89cbb61e3b76b8a203ac2))
* **iam:** prefix lambda execution role with np-lambda- to match requirements policy ([97121e4](https://github.com/nullplatform/scopes-lambda/commit/97121e48ce48a57544fab74f987c213e2b61a1e3))
* parameters ([#12](https://github.com/nullplatform/scopes-lambda/issues/12)) ([c63f0c1](https://github.com/nullplatform/scopes-lambda/commit/c63f0c16b1335f20ade3795105ebadd7aff05d84))
* permissions boundary and least-privilege IAM for Lambda scope ([#11](https://github.com/nullplatform/scopes-lambda/issues/11)) ([47e50d0](https://github.com/nullplatform/scopes-lambda/commit/47e50d005e498a3dfdb9f984d4486513e250c1e8))
* **publish:** remove hardcoded `--profile kwik` from ECR setup calls ([b076628](https://github.com/nullplatform/scopes-lambda/commit/b076628b97096fa87b8104a59d66c35fe2f8381d))
* **publish:** remove hardcoded `--profile kwik` from ECR setup calls ([cfc6e87](https://github.com/nullplatform/scopes-lambda/commit/cfc6e8757f6175577cdb0346170ffe9d35018d09))
* read TOFU_STATE_BUCKET from .provider.aws_state_bucket as fallback ([3f89288](https://github.com/nullplatform/scopes-lambda/commit/3f89288f8b0246beb6011658249c6ef65e904d2a))
* remove automatic arch suffix from placeholder image URI ([fc8bc76](https://github.com/nullplatform/scopes-lambda/commit/fc8bc760f83316b69a07fb2eb3c32feb91da02c5))
* **specs/tofu:** bump aws provider constraint to ~&gt; 6.47.0 ([6752bee](https://github.com/nullplatform/scopes-lambda/commit/6752beefd4ebc313c936efd46c8d3e027b4022fe))
* **specs:** derive asset_type from deployment_type ([fa34054](https://github.com/nullplatform/scopes-lambda/commit/fa34054828af58dd6e6e0ba4bbd41628b8f5ca71))
* surface sts:AssumeRole errors to stdout for visibility in NP logs ([33842ec](https://github.com/nullplatform/scopes-lambda/commit/33842ec3194eee25162bddc5669cd0035a18bcd7))
* **tofu:** surface tofu apply stderr to stdout for visibility in NP logs ([684d9f7](https://github.com/nullplatform/scopes-lambda/commit/684d9f7fd5aab98a2686e55901fa62b27db9a9a1))
* use exact PLACEHOLDER_IMAGE_URI when explicitly set, skip arch suffix ([14d3ad5](https://github.com/nullplatform/scopes-lambda/commit/14d3ad54b4ee082c44037b4b1f746f0b45c35705))
