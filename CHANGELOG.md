# Changelog

## [0.16.3](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.16.2...v0.16.3) (2027-01-02)


### Bug Fixes

* **apps:** run the read-only steps in check mode ([#90](https://github.com/jpe-ansible/ansible-youtrack/issues/90)) ([6ad58b3](https://github.com/jpe-ansible/ansible-youtrack/commit/6ad58b37aa9bddbe0e5972fd8c558827ba80d7f4))

## [0.16.2](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.16.1...v0.16.2) (2027-01-02)


### Performance

* **apps:** read the projects of the closure-log app once ([#87](https://github.com/jpe-ansible/ansible-youtrack/issues/87)) ([839d73c](https://github.com/jpe-ansible/ansible-youtrack/commit/839d73c78275aad4fb83119bfdf38b808f9cee26))

## [0.16.1](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.16.0...v0.16.1) (2027-01-02)


### Performance

* **service_users:** read each YouTrack list once per run ([#86](https://github.com/jpe-ansible/ansible-youtrack/issues/86)) ([6bd455c](https://github.com/jpe-ansible/ansible-youtrack/commit/6bd455c0e46d6c5f541b1497e4d3f19aeaf4bdfc))

## [0.16.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.15.2...v0.16.0) (2026-12-29)


### Features

* **custom_fields:** set whether new projects get a field ([#84](https://github.com/jpe-ansible/ansible-youtrack/issues/84)) ([55680a3](https://github.com/jpe-ansible/ansible-youtrack/commit/55680a395790b8261ba49a44ab3e13ffbf916e17))

## [0.15.2](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.15.1...v0.15.2) (2026-12-26)


### Performance

* **ci:** split Molecule behavior tests across parallel jobs ([#82](https://github.com/jpe-ansible/ansible-youtrack/issues/82)) ([f711e83](https://github.com/jpe-ansible/ansible-youtrack/commit/f711e83fcfe0ce640677bdb7cd8e4bf22d31f31b))

## [0.15.1](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.15.0...v0.15.1) (2026-12-24)


### Bug Fixes

* **ci:** set the Molecule limit from measured times ([#78](https://github.com/jpe-ansible/ansible-youtrack/issues/78)) ([66c42b8](https://github.com/jpe-ansible/ansible-youtrack/commit/66c42b8c5bd7790b85bb6eea6e6224779456d2bb))

## [0.15.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.14.1...v0.15.0) (2026-12-24)


### Features

* **hub_roles:** grant permissions the source role does not hold ([#75](https://github.com/jpe-ansible/ansible-youtrack/issues/75)) ([a4ba31e](https://github.com/jpe-ansible/ansible-youtrack/commit/a4ba31e6a614b596b77f5619370ce3d9b5579be1))
* **sharing:** share tags and saved searches with named users ([#77](https://github.com/jpe-ansible/ansible-youtrack/issues/77)) ([bbdd135](https://github.com/jpe-ansible/ansible-youtrack/commit/bbdd1353a367e0db7ff8b7bb0d5c5f8d4a92e3d9))

## [0.14.1](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.14.0...v0.14.1) (2026-12-22)


### Bug Fixes

* **service_users:** show the team report when the caller sets no_log ([#71](https://github.com/jpe-ansible/ansible-youtrack/issues/71)) ([7ae9871](https://github.com/jpe-ansible/ansible-youtrack/commit/7ae9871f823a089bf83325e1f71c8fa404809a24))

## [0.14.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.13.0...v0.14.0) (2026-12-22)


### Features

* **service_users:** join project teams when no team role can delete ([#69](https://github.com/jpe-ansible/ansible-youtrack/issues/69)) ([906dbff](https://github.com/jpe-ansible/ansible-youtrack/commit/906dbff6129eaa94ac4fd6be0d056ffd66bbcf1f))

## [0.13.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.12.2...v0.13.0) (2026-12-20)


### Features

* **apps:** post closures in the shared two-line Slack event format ([#66](https://github.com/jpe-ansible/ansible-youtrack/issues/66)) ([84d48e8](https://github.com/jpe-ansible/ansible-youtrack/commit/84d48e815a67d54a95cc65ac53a3e78c99e1526b))

## [0.12.2](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.12.1...v0.12.2) (2026-12-19)


### Bug Fixes

* **apps:** show the issue ID and the closer reason in the closure log ([#64](https://github.com/jpe-ansible/ansible-youtrack/issues/64)) ([6b98e83](https://github.com/jpe-ansible/ansible-youtrack/commit/6b98e838229e4f0b136594b562e3a2d7834dd589))

## [0.12.1](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.12.0...v0.12.1) (2026-12-19)


### Bug Fixes

* **hub_roles:** copy YouTrack role permissions ([#62](https://github.com/jpe-ansible/ansible-youtrack/issues/62)) ([b460a07](https://github.com/jpe-ansible/ansible-youtrack/commit/b460a07c8c46594eb522fe3c83f7a695d76f5381))

## [0.12.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.11.0...v0.12.0) (2026-12-19)


### Features

* **service_users:** remove undeclared roles from exclusive service users ([#59](https://github.com/jpe-ansible/ansible-youtrack/issues/59)) ([676e4c2](https://github.com/jpe-ansible/ansible-youtrack/commit/676e4c2b2eccd586947c5fb33a0fdf8f6ca0c2e7))


### Bug Fixes

* **hub_roles:** treat a target role without a permissions field as empty ([#60](https://github.com/jpe-ansible/ansible-youtrack/issues/60)) ([5d1a13d](https://github.com/jpe-ansible/ansible-youtrack/commit/5d1a13d7ff48571bdaf8736936320cb250c6b963))
* **service_users:** assign project-scoped roles through the YouTrack API ([#57](https://github.com/jpe-ansible/ansible-youtrack/issues/57)) ([b5688d8](https://github.com/jpe-ansible/ansible-youtrack/commit/b5688d82f8b1d0f668da429a75ff6968bd9b58ce))
* **service_users:** find a Hub role whose name has spaces ([#61](https://github.com/jpe-ansible/ansible-youtrack/issues/61)) ([f8f9bea](https://github.com/jpe-ansible/ansible-youtrack/commit/f8f9bea2c32c3f76096be8912387c42463aec4b9))

## [0.11.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.10.0...v0.11.0) (2026-12-19)


### Features

* **projects:** manage project time tracking ([#56](https://github.com/jpe-ansible/ansible-youtrack/issues/56)) ([dd0effc](https://github.com/jpe-ansible/ansible-youtrack/commit/dd0effc7ea9e6de7933e68fca688bab38f17a52a))


### Bug Fixes

* **custom_fields:** send empty defaults when an override bundle is attached ([#54](https://github.com/jpe-ansible/ansible-youtrack/issues/54)) ([ef08e50](https://github.com/jpe-ansible/ansible-youtrack/commit/ef08e50dadbc4a84a681467ce59ae62c0c0ed106))

## [0.10.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.9.0...v0.10.0) (2026-12-19)


### Features

* **group_project_roles:** ensure group project role assignments ([#51](https://github.com/jpe-ansible/ansible-youtrack/issues/51)) ([a20569e](https://github.com/jpe-ansible/ansible-youtrack/commit/a20569eca1bdd8341a7ab5ec3ffaed5e658720da))
* **hub_roles:** ensure Hub roles copied from a source role minus listed permissions ([#48](https://github.com/jpe-ansible/ansible-youtrack/issues/48)) ([dd086cc](https://github.com/jpe-ansible/ansible-youtrack/commit/dd086cce1bf4fafa650b2029c7f0694bcb710fe7))
* **service_users:** ensure YouTrack service users and their Hub roles ([#47](https://github.com/jpe-ansible/ansible-youtrack/issues/47)) ([6d99496](https://github.com/jpe-ansible/ansible-youtrack/commit/6d9949613ecc3e8f9a0f9641aacc6f3a333e39bb))


### Bug Fixes

* **apps:** read the project list's items key, not the dict method ([#53](https://github.com/jpe-ansible/ansible-youtrack/issues/53)) ([95f908f](https://github.com/jpe-ansible/ansible-youtrack/commit/95f908fae740f9428a7737fcf213fe9daa33b6d8))
* **service_tokens:** report API failures safely ([#52](https://github.com/jpe-ansible/ansible-youtrack/issues/52)) ([32877a7](https://github.com/jpe-ansible/ansible-youtrack/commit/32877a73a37229e19e6b37eb0c98a0ae8347c206))
* **service_users:** keep hub_roles during branch sync ([6d99496](https://github.com/jpe-ansible/ansible-youtrack/commit/6d9949613ecc3e8f9a0f9641aacc6f3a333e39bb))
* **service_users:** keep the global project response when the named lookup is skipped ([#50](https://github.com/jpe-ansible/ansible-youtrack/issues/50)) ([bc9b9d4](https://github.com/jpe-ansible/ansible-youtrack/commit/bc9b9d44f7d31e7716b4d31a26d30fd2f9ab594e))

## [0.9.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.8.0...v0.9.0) (2026-12-14)


### Features

* **apps:** install the closure-log app with JetBrains' youtrack-app CLI ([#46](https://github.com/jpe-ansible/ansible-youtrack/issues/46)) ([3146d94](https://github.com/jpe-ansible/ansible-youtrack/commit/3146d94e527bd808531bb3ac76e172700017a17e))
* **role_permissions:** remove listed permissions from named roles ([#43](https://github.com/jpe-ansible/ansible-youtrack/issues/43)) ([43d33d7](https://github.com/jpe-ansible/ansible-youtrack/commit/43d33d7c9fb61dcda86fd84f9ed85922047fcdfc))

## [0.8.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.7.2...v0.8.0) (2026-12-14)


### Features

* **custom_fields:** set per-project default values and detach fields ([#42](https://github.com/jpe-ansible/ansible-youtrack/issues/42)) ([1650324](https://github.com/jpe-ansible/ansible-youtrack/commit/1650324e9cb5a8ebe38044f65adb7f2a21cf6283))
* **projects:** add the projects role ([#39](https://github.com/jpe-ansible/ansible-youtrack/issues/39)) ([3f2cfc8](https://github.com/jpe-ansible/ansible-youtrack/commit/3f2cfc8528129f81d000b922ac9080fafe5164a0))

## [0.7.2](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.7.1...v0.7.2) (2026-12-12)


### Bug Fixes

* **ci:** run the merge gate on every result ([#34](https://github.com/jpe-ansible/ansible-youtrack/issues/34)) ([9268ad3](https://github.com/jpe-ansible/ansible-youtrack/commit/9268ad3845c03889f0ec7da2e724983789c38431))

## [0.7.1](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.7.0...v0.7.1) (2026-11-28)


### Bug Fixes

* **service_tokens:** read Hub page objects for users, services and tokens ([cc4cb1b](https://github.com/jpe-ansible/ansible-youtrack/commit/cc4cb1b8cb957a3561bc26c72f231d1c78cdd99b))

## [0.7.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.6.0...v0.7.0) (2026-11-25)


### Features

* add the service_tokens role ([#26](https://github.com/jpe-ansible/ansible-youtrack/issues/26)) ([3f3e119](https://github.com/jpe-ansible/ansible-youtrack/commit/3f3e1195deecdaa4fa11e1a804db7cb7389540f7))

## [0.6.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.5.0...v0.6.0) (2026-11-16)


### Features

* **custom_fields:** accept build, owned, user and version field types ([#23](https://github.com/jpe-ansible/ansible-youtrack/issues/23)) ([8aef209](https://github.com/jpe-ansible/ansible-youtrack/commit/8aef20995eb7a2a40a0b9cfd989d0854e90ea0f3))

## [0.5.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.4.0...v0.5.0) (2026-11-15)


### Features

* **bundles:** declare version, owned, build and user bundles and state colors ([#20](https://github.com/jpe-ansible/ansible-youtrack/issues/20)) ([c5b43d2](https://github.com/jpe-ansible/ansible-youtrack/commit/c5b43d206b82d491d7edc35f3c5e852c4e56fa6c))

## [0.4.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.3.0...v0.4.0) (2026-11-15)


### Features

* **custom_fields:** accept a bundle and can-be-empty setting per project ([#17](https://github.com/jpe-ansible/ansible-youtrack/issues/17)) ([a731e93](https://github.com/jpe-ansible/ansible-youtrack/commit/a731e939096c362f8bb028c89b77fd9e8e1edecb))

## [0.3.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.2.1...v0.3.0) (2026-11-14)


### Features

* **export:** add a role that reads the server configuration into a file ([#14](https://github.com/jpe-ansible/ansible-youtrack/issues/14)) ([72c8f37](https://github.com/jpe-ansible/ansible-youtrack/commit/72c8f375044d21472cc0f7ec8df21e52c92aaf4e))

## [0.2.1](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.2.0...v0.2.1) (2026-11-14)


### Bug Fixes

* **galaxy:** keep local and repository-only files out of the build ([#11](https://github.com/jpe-ansible/ansible-youtrack/issues/11)) ([7893af6](https://github.com/jpe-ansible/ansible-youtrack/commit/7893af6bf5e4ddca8bc532a9ece3e1d5f7b762c0))

## [0.2.0](https://github.com/jpe-ansible/ansible-youtrack/compare/v0.1.0...v0.2.0) (2026-11-14)


### Features

* **bundles:** add the bundles role ([111b89a](https://github.com/jpe-ansible/ansible-youtrack/commit/111b89a23e2e71aafaa88e130fea145f39d50c68))
* **custom_fields:** add the custom_fields role ([2faa986](https://github.com/jpe-ansible/ansible-youtrack/commit/2faa986c24fb400a482dd8f7969a79d90a4714b0))
* **link_types:** add the link_types role ([bf92923](https://github.com/jpe-ansible/ansible-youtrack/commit/bf929233de2e81a8b105dc233c372c0e1701b2a7))
* manage YouTrack bundles, custom fields and link types ([#5](https://github.com/jpe-ansible/ansible-youtrack/issues/5)) ([a05ea1f](https://github.com/jpe-ansible/ansible-youtrack/commit/a05ea1f4b0f1a120bd6d9752ebc85f1374cab4c1))

## Changelog
