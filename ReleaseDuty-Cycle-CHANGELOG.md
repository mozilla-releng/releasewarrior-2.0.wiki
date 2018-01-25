Every time a new releaseduty cycle begings, new RelEng people are (re)ramping up. To ease the transition, we're keeping this CHANGELOG that should trace all the tools/productivity/infrastructure changes. This include high-level changes and should come into compliance with the rest of the documentation. 

## Dashboard

1. (during mergeday) Connect to the merge day instance and ensure its environment is clean and ready for use.

1. Duplicate an existing sheet in [the google docs checklist](https://docs.google.com/spreadsheets/d/1hhYtmyLc0GEk_NaK45KjRvhyppw7s7YSpC9xudaQZgo/edit#gid=1158959417) and clear out the status that was carried over from the previous release.

1. Ensure you have [releasewarrior](https://github.com/mozilla-releng/releasewarrior-2.0#installing) installed and working.

1. If you are upgrading from an older version of taskcluster-cli, you may have to remove the `${HOME}/.config/taskcluster.yml` file to work with the new authentication method.

## During 59.0 >= 2018-01-24

### Added 
- We track all major changes in this newly added CHANGELOG

### Changed 
- old release promotion based on [releasetasks](https://github.com/mozilla/releasetasks/) is dead. Everything is in-tree scheduled now. Changes are riding the trains

## During 58.0 >= 2017-11-15

### Added 
- The use of the new [releasewarrior](https://github.com/mozilla-releng/releasewarrior-2.0)

### Changed
- old how-tos are gathered under one roof in releasewarrior-2.0/old-howtos[releasewarrior-2.0/old-how-tos](https://github.com/mozilla-releng/releasewarrior-2.0/tree/master/old-how-tos) but they are gradually being migrated to the [wiki](https://github.com/mozilla-releng/releasewarrior-2.0/wiki) which becomes the single source of truth
- authentication method for [taskcluster-cli](https://github.com/taskcluster/taskcluster-cli#installation) changed

### Removed
- The use of old [releasewarrior](https://github.com/mozilla/releasewarrior/)
- dropped the need for QE signoffs in Balrog  

## During 57.0 >= 2017-09-27

### Added 
- A merge day instance has been added to ease the handover during mergedays but also for speed and reliability

### Changed
- Mergeduty dates shifted. We now merge `beta` to `release` and `cetral` to `beta` in the same day, keeping a relbranch for `beta` and hold from bumping the version number on `central`
- because of 57 and the aforementioned mergeduty change, *the exception becomes rule* so that for each new beta cycle X, we have X.0b1 and X.b2 **just** for `Devedition`, while `Firefox` starts at X.b3

### Removed
- dropped support for [tctalker](https://github.com/mozilla/tctalker) and solely rely on [taskcluster-cli](https://github.com/taskcluster/taskcluster-cli)