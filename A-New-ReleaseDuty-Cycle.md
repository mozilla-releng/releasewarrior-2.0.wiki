
1. Ideally, during the previous release cycle, remain aware of issues that have come up. If this is not possible, talk to the people active during the previous release duty cycle before you take over.

1. Connect to the merge day instance and ensure its environment is clean and ready for use.

1. Duplicate an existing sheet in [the google docs checklist](https://docs.google.com/spreadsheets/d/1hhYtmyLc0GEk_NaK45KjRvhyppw7s7YSpC9xudaQZgo/edit#gid=1158959417) and clear out the status that was carried over from the previous release.

1. Ensure you have [releasewarrior](https://github.com/mozilla-releng/releasewarrior-2.0#installing) installed and working.

1. If you are upgrading from an older version of taskcluster-cli, you may have to remove the `${HOME}/.config/taskcluster.yml` file to work with the new authentication method.