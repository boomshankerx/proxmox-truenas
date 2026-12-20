# Changelog

## [1.0.127](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.126...v1.0.127) (2026-12-20)


### Bug Fixes

* Sort snapshots by creation transaction group in volume rollback checks ([7b94eb3](https://github.com/boomshankerx/proxmox-truenas/commit/7b94eb30c8470aaeaaae49e9a933556ac0acdacf))

## [1.0.126](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.125...v1.0.126) (2026-12-20)


### Bug Fixes

* Fix snapshot rollback blocker = $snapshot-&gt;{snapshot_name} ([aaaefbd](https://github.com/boomshankerx/proxmox-truenas/commit/aaaefbdc873b084f21972d827d6f0dc758db72ff))
* Improve error messages in volume rollback checks ([b990c1b](https://github.com/boomshankerx/proxmox-truenas/commit/b990c1b70df8f6a334962ff98466ab8630975f45))

## [1.0.125](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.124...v1.0.125) (2026-11-29)


### Bug Fixes

* Increase maximum API version to 17 ([73625a1](https://github.com/boomshankerx/proxmox-truenas/commit/73625a1d1cc61cf2c1e0d9718abaa94b9ec40ea6))

## [1.0.124](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.123...v1.0.124) (2026-11-08)


### Bug Fixes

* update zfs_list_zvol to use class method for parsing zvol list ([f54cf5f](https://github.com/boomshankerx/proxmox-truenas/commit/f54cf5f7686368548d1f1cda1ec94e7c188f414a))

## [1.0.123](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.122...v1.0.123) (2026-10-24)


### Bug Fixes

* Check for valid LUN when listing disks ([f8c73c8](https://github.com/boomshankerx/proxmox-truenas/commit/f8c73c8d20df4730155b6fa6da8b940cae7866cf))

## [1.0.122](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.121...v1.0.122) (2026-10-22)


### Bug Fixes

* Rename TrueNASPlugin to TrueNASNativePlugin to facilitate migration to the offical TrueNAS plugin. ([8a988d3](https://github.com/boomshankerx/proxmox-truenas/commit/8a988d3029138ce4c593f9f7982fc11fba604dc2))

## [1.0.121](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.120...v1.0.121) (2026-10-15)


### Bug Fixes

* Update maximum API version to 16 in TrueNASPlugin ([81f3e47](https://github.com/boomshankerx/proxmox-truenas/commit/81f3e47572bbf1a4ff41c8c0d8cee39acd9f1812))

## [1.0.120](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.119...v1.0.120) (2026-09-09)


### Bug Fixes

* **ui:** correct TrueNAS API key reference on provider change ([c025d1a](https://github.com/boomshankerx/proxmox-truenas/commit/c025d1a31eb827dbb055c786ec9a2652e13f6b30))
* **ui:** correct TrueNAS API key reference on provider change ([c4f1a30](https://github.com/boomshankerx/proxmox-truenas/commit/c4f1a30ec4df622b48af0af01a825ce440530686))

## [1.0.119](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.118...v1.0.119) (2026-08-17)


### Bug Fixes

* Refactor iSCSI LUN retrieval with consolidated retry logic in TrueNASPlugin ([a514e69](https://github.com/boomshankerx/proxmox-truenas/commit/a514e698ab6ff7c4ba4369d743a2652d37590466))

## [1.0.118](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.117...v1.0.118) (2026-08-17)


### Bug Fixes

* Improve error handling and add retries for iSCSI LUN retrieval in TrueNASPlugin ([74f7d3a](https://github.com/boomshankerx/proxmox-truenas/commit/74f7d3a1a9e2417bf772b82278269f5958feed60))

## [1.0.117](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.116...v1.0.117) (2026-08-17)


### Bug Fixes

* Update patch files for PVE 9.2.10 ([0e72a0c](https://github.com/boomshankerx/proxmox-truenas/commit/0e72a0c5606a1d7e3bf58c92cc759d7a1d6db44e))

## [1.0.116](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.115...v1.0.116) (2026-06-23)


### Bug Fixes

* Update maximum API version to 15 in TrueNASPlugin ([b1c3478](https://github.com/boomshankerx/proxmox-truenas/commit/b1c3478df65ea37cb64fafabab0b2afa4d77866c))

## [1.0.115](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.114...v1.0.115) (2026-05-13)


### Bug Fixes

* Update maximum API version to 14 in TrueNASPlugin ([b2674d1](https://github.com/boomshankerx/proxmox-truenas/commit/b2674d1ef3eae6157c1f3361bffbcc3b5692d33f))

## [1.0.114](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.113...v1.0.114) (2026-04-16)


### Bug Fixes

* Cast active status to integer in status method ([db7fc29](https://github.com/boomshankerx/proxmox-truenas/commit/db7fc2976084eae35e10dc2b836d2029c43ce7ee))

## [1.0.113](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.112...v1.0.113) (2026-03-09)


### Bug Fixes

* Increase maximum LUNs from 255 to 1024 ([a3e6122](https://github.com/boomshankerx/proxmox-truenas/commit/a3e61221147af61bc21c82d7e7eaefa847d37434))

## [1.0.112](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.111...v1.0.112) (2026-02-10)


### Bug Fixes

* Fix for [#114](https://github.com/boomshankerx/proxmox-truenas/issues/114) ([2f2876c](https://github.com/boomshankerx/proxmox-truenas/commit/2f2876cfeeb20a8f335b2ce2442db876e190eb63))

## [1.0.111](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.110...v1.0.111) (2025-11-24)


### Bug Fixes

* Bump supported APIVER to 13 ([a854097](https://github.com/boomshankerx/proxmox-truenas/commit/a8540976605ef3098f5fd98d998c64b410bdb6b0))

## [1.0.110](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.109...v1.0.110) (2025-11-24)


### Bug Fixes

* Added 0.5 second wait in create_base to prevent race condition ([bbaedf9](https://github.com/boomshankerx/proxmox-truenas/commit/bbaedf914904c94a57819708d1ffe6e4e3fd6aed))

## [1.0.109](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.108...v1.0.109) (2025-11-02)


### Bug Fixes

* Set max_payload_size for WebSocket frame to 1MB in TrueNAS client ([87f574d](https://github.com/boomshankerx/proxmox-truenas/commit/87f574d771508c8e0d9e70dc2b0ff7d9b0c0d9c3))

## [1.0.108](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.107...v1.0.108) (2025-11-02)


### Bug Fixes

* Add zfs_dataset_get method to retrieve dataset details in TrueNAS client. fixes[#98](https://github.com/boomshankerx/proxmox-truenas/issues/98) ([0fee851](https://github.com/boomshankerx/proxmox-truenas/commit/0fee85140bdaa6812da317edb8b4c3347f0a548c))

## [1.0.107](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.106...v1.0.107) (2025-10-28)


### Bug Fixes

* Ensure on_add_hook returns undef to fix pvesm error ([6643e33](https://github.com/boomshankerx/proxmox-truenas/commit/6643e331b7e044beaa5c8cad880b5ce06fbf96f0))

## [1.0.106](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.105...v1.0.106) (2025-10-21)


### Bug Fixes

* Revert changes to base path. Caused issues with patch version. ([0c28170](https://github.com/boomshankerx/proxmox-truenas/commit/0c2817043e0992e095aab5d1d4039b8b2c2a6724))

## [1.0.105](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.104...v1.0.105) (2025-10-21)


### Bug Fixes

* Return dynamic APIVER based on proxmox 8/9 ([53c2a6e](https://github.com/boomshankerx/proxmox-truenas/commit/53c2a6ea6fa1bd436b583bffed401fbe8a9f3bed))

## [1.0.104](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.103...v1.0.104) (2025-10-20)


### Bug Fixes

* Add version handling and improve iSCSI LUN management in TrueNAS client ([d77aafc](https://github.com/boomshankerx/proxmox-truenas/commit/d77aafc932dd0c3d68afff058732f6db8b78dd11))

## [1.0.103](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.102...v1.0.103) (2025-10-20)


### Bug Fixes

* Changed delete zvol retry wait time to 1 second ([bbe0a56](https://github.com/boomshankerx/proxmox-truenas/commit/bbe0a56118a39e6f1f80b638e84e1b81ac2e8da2))
* Changed the wrong log message for querying zpool. fixed. ([5ab6d73](https://github.com/boomshankerx/proxmox-truenas/commit/5ab6d73a7ecbb0d79b532a489dbabc8767922809))

## [1.0.102](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.101...v1.0.102) (2025-10-20)


### Bug Fixes

* Made logging for zvol list query debug only. ([c1d4a1f](https://github.com/boomshankerx/proxmox-truenas/commit/c1d4a1f923fac63191b679537c8ee64e7975aec8))
* Reduced APIVER to 11 to support proxmox 8.4 ([5509f42](https://github.com/boomshankerx/proxmox-truenas/commit/5509f423ae733a64a2f65db548725b7f3edce042))

## [1.0.101](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.100...v1.0.101) (2025-10-18)


### Bug Fixes

* Added target validation and default to secure connection ([36c7a76](https://github.com/boomshankerx/proxmox-truenas/commit/36c7a766d26e3c8a58a8548ed3b09e686e4f5563))
* Bump pve-manager to 9.0.11 ([402786c](https://github.com/boomshankerx/proxmox-truenas/commit/402786c304e7867c6d830894c7839cc776c9fca4))

## [1.0.100](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.99...v1.0.100) (2025-10-08)


### Bug Fixes

* Reintroduced replacement of / for - in extent name ([c5888ba](https://github.com/boomshankerx/proxmox-truenas/commit/c5888ba561799a06a87870dd1325fe78c64f2806))
* Removed content option since images is the only option for this plugin ([46b79f1](https://github.com/boomshankerx/proxmox-truenas/commit/46b79f18fd376ee963f3444635ac3cdeec6c8ec4))

## [1.0.99](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.98...v1.0.99) (2025-10-07)


### Bug Fixes

* Added content to native plugin options ([5a6d968](https://github.com/boomshankerx/proxmox-truenas/commit/5a6d96807a1e4f4106322c04763f754c837be764))
* Added default shared option to native plugin. ([96b5665](https://github.com/boomshankerx/proxmox-truenas/commit/96b5665885040d3fa091321bc621d8ddfb46fdd3))
* Default storage to shared in native plugin ([eb4fec6](https://github.com/boomshankerx/proxmox-truenas/commit/eb4fec64aa1f1593dd27f029753b80ff13fc7a3b))

## [1.0.98](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.97...v1.0.98) (2025-10-02)


### Bug Fixes

* Added format to plugindata ([a7a8b44](https://github.com/boomshankerx/proxmox-truenas/commit/a7a8b4431dfcb9694c047772a7a851a618f94a41))

## [1.0.97](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.96...v1.0.97) (2025-09-29)


### Bug Fixes

* Renamed native plugin TrueNASPlugin.pm ([d5a57ff](https://github.com/boomshankerx/proxmox-truenas/commit/d5a57ff294d550d35dfa292330882d9d85b0e73e))

## [1.0.96](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.95...v1.0.96) (2025-09-27)


### Bug Fixes

* Add sleep to prevent race condition during LUN creation ([a0a584d](https://github.com/boomshankerx/proxmox-truenas/commit/a0a584d9cde8854293e5407338b9792a1b0de343))
* Streamline Custom plugin truenas_client_init ([83f5af9](https://github.com/boomshankerx/proxmox-truenas/commit/83f5af902ccbe7b04c46664edcfb025ed60b0980))

## [1.0.95](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.94...v1.0.95) (2025-09-23)


### Bug Fixes

* Fixed progressive retry for deleting busy dataset ([1a52c72](https://github.com/boomshankerx/proxmox-truenas/commit/1a52c72ac4be0d58b190d0e4e191f841c315a786))

## [1.0.94](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.93...v1.0.94) (2025-09-22)


### Bug Fixes

* Changed Handshake failed message to warn ([aceec71](https://github.com/boomshankerx/proxmox-truenas/commit/aceec71011bb450043669947208fb99b26d6a4ab))

## [1.0.93](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.92...v1.0.93) (2025-09-12)


### Bug Fixes

* Added iscsi lun delete in free_image to prevent busy dataset issue ([62a6ced](https://github.com/boomshankerx/proxmox-truenas/commit/62a6ced64badddc2b6fc0da75226b25fc2a10fed))
* Added targetextent lun object to simplfy delete ([2bb3d05](https://github.com/boomshankerx/proxmox-truenas/commit/2bb3d0503456bc1e57859746127ed929e1a397ef))
* Delete targetextent before deleting extent for completness ([facc4d7](https://github.com/boomshankerx/proxmox-truenas/commit/facc4d75a4ef8db34f199c1d3623f7339c64333e))
* fixed bug in zfs_zvol_list ([62a6ced](https://github.com/boomshankerx/proxmox-truenas/commit/62a6ced64badddc2b6fc0da75226b25fc2a10fed))
* Removed array refrence in zfs_zvol_list ([cd8303d](https://github.com/boomshankerx/proxmox-truenas/commit/cd8303d469ba0b73f75a20ace1879bf9ab29f2f4))

## [1.0.92](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.91...v1.0.92) (2025-08-24)


### Bug Fixes

* Fixed v8 patch regression in get_base accepting $scfg ([c661ddd](https://github.com/boomshankerx/proxmox-truenas/commit/c661ddd905774fdbff8ed955289e966f42a1f7d4))

## [1.0.91](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.90...v1.0.91) (2025-08-24)


### Bug Fixes

* Fixed patch regression in get_base accepting $scfg ([3de046d](https://github.com/boomshankerx/proxmox-truenas/commit/3de046d8513b677ce4d39a4a4ef451446cf5c5da))
* Fixed v9 patch regression in get_base accepting $scfg ([1177a46](https://github.com/boomshankerx/proxmox-truenas/commit/1177a4658203d1389b437176847df4f62b6009bc))

## [1.0.90](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.89...v1.0.90) (2025-08-20)


### Bug Fixes

* Increased default timeout to 60 seconds ([19a8e2d](https://github.com/boomshankerx/proxmox-truenas/commit/19a8e2d0d8048fa5d6a5d99c49cfb6ac8d43d3f6))

## [1.0.89](https://github.com/boomshankerx/proxmox-truenas/compare/v1.0.88...v1.0.89) (2025-08-19)


### Bug Fixes

* Changing to versioned releases ([2095b07](https://github.com/boomshankerx/proxmox-truenas/commit/2095b07dd08e17c9790649aeb80715b280031837))
