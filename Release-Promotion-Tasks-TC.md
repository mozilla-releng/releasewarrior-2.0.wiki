## Requirements

* taskcluster-cli installed
* releasewarrior-2.0 installed
* ssh access to `buildbot-master85.bb.releng.scl3.mozilla.com`

## Push artifacts to releases directory

### Background

`releases`, `mirrors` and `CDN` are different terms for the same concept - the CDN from which shipped releases are served.

In the new TC release promotion for Fx59+, pushing doesn't happen automatically in ship-it (yet). We can [address this](https://trello.com/c/vOP7fml4/282-update-releaserunner3-to-automatically-run-the-push-flavor-rather-than-promote-for-certain-release-types). Until then, all pushing will be manually triggered.

### When - b2+ betas

- For beta's we want to push to releases directories as soon as the builds are ready. Relng can trigger the `push` action as soon as the `promote` action task finishes (you do not need to wait for all of the tasks in the promote phase to complete). In the future we can have this [happen automatically](https://trello.com/c/vOP7fml4/282-update-releaserunner3-to-automatically-run-the-push-flavor-rather-than-promote-for-certain-release-types). (We are also in [discussion with relman](https://bugzilla.mozilla.org/show_bug.cgi?id=1433284) about future plans around this step)

### When - releases

* Release Management will send an email to the release-signoff mailing list, with a subject line of the form: `[desktop] Please push ${version} to ${channel}` 

Examples:
- `[desktop] Please push Firefox 57.0.1 (build#2) to the release-cdntest channel`
- `[desktop] Please push Firefox 52.4.1esr to the esr-cdntest channel`

This subject is free-text and may not always be the same format, but will have the same information in. You shouldn't expect to see these emails for `devedition` or `beta` as they update the releases directory automatically.

Note: If they do not explicitly ask for `release-cdntest` it is okay to assume it is included. Please mention its inclusion in the reply, and ask for explicit channel names next time.

* The build should all be green - watch for failures in the update verify tests, especially.

### How

* Find the `promote` release promotion task, and copy its `taskId`.

* For now, we have to ssh to bm85 to generate the push graph.

```
ssh buildbot-master85.bb.releng.scl3.mozilla.com
sudo su - cltbld
cd /builds/releaserunner3/
source bin/activate
# set the action task id to the taskId of the promotion relpro action
PROMOTE_TASK_ID=M1QFL1R7RWCTReFLsRWmGw
ACTION_FLAVOR=push_firefox  # For devedition, use push_devedition
python tools/buildfarm/release/trigger_action.py --action-task-id $PROMOTE_TASK_ID --release-runner-config /builds/releaserunner3/release-runner.yml --action-flavor $ACTION_FLAVOR
# This will output the task definition and ask if you want to proceed.
```
  * The `taskId` of the action task will the `taskGroupId` of the next graph.

* Update releasewarrior:
    ```sh
    release task ${product} ${version} --resolve mirrors
    cd ../releasewarrior-data && git push
    ```

## Ship the release

### Background

The `ship` phase should be triggered when the release is signed off. It runs the `update bouncer aliases`, `mark as shipped`, and `bump version` tasks.

### When

An email will arrive to the release-signoff mailing list asking for a release to be pushed to the appropriate channel, such as 'release' for major releases, 'beta' for betas, and so on.

Examples
- `[desktop] Please push Firefox 58.0b5 to beta and DevEdition to aurora`
- `[desktop] Please push Firefox 57.0 (build#4) to the release channel (25%)`

### How

* Find the following taskIds (some taskIds may be missing if multiple phases are run together, since if you say "build me a snowman head" but we're missing the torso, that action will also build the torso.)
  * The decision taskId ('D' task in 'Gecko Decision Task opt' line in treeherder)
  * The push taskId ('push_<product>' task in 'Gecko Decision Task opt' line in treeherder) task that created the 'push to CDNs' graph.
  * The release promotion taskId  ('promote_<product>' task in 'Gecko Decision Task opt' line in treeherder) task that creates the release promotion graph, the bigger of the two.

For 'Action: Release Promotion' tasks, look for the 'Relpro' task in the 'Gecko Decision Task opt' line in treeherder and check the `release_promotion_flavor` on each.

Then:

```bash
# ship action, after having run both promote and push (RC behavior)
ssh buildbot-master85.bb.releng.scl3.mozilla.com
sudo su - cltbld
cd /builds/releaserunner3/
source bin/activate
PUSH_TASK_ID=Xiz4JZ20SwijU7bXrbVOaw
ACTION_FLAVOR=ship_firefox  # or ship_devedition or ship_fennec
PROMOTE_TASK_ID=Iym4bESbSqyrA8M2TsxAiw
# use the decision task id *of the revision you want to use to push and ship with*
DECISION_TASK_ID=VXZvAlW5TMy078ekVwpl_A
python tools/buildfarm/release/trigger_action.py --action-task-id $PUSH_TASK_ID --decision-task-id $DECISION_TASK_ID --previous-graph-ids $PROMOTE_TASK_ID --release-runner-config /builds/releaserunner3/release-runner.yml --action-flavor $ACTION_FLAVOR
# This will output the task definition and ask if you want to proceed.
```

  * The `taskId` of the action task will the `taskGroupId` of the next graph.

* Announce to release-signoff that the release is live
* Update releasewarrior:
    ```sh
    release task ${product} ${version} --resolve publish
    cd ../releasewarrior-data && git push
    ```

## Obtain sign-offs for changes

### Background

To guard against bad actors and compromised credentials we require that any changes to primary release channels (beta, release, ESR) in Balrog are signed off by at least two people.

### When

After the scheduled change has been created by the "updates" task, and prior to the desired release publish time

### How

* In context of the other rules, eg
    * Firefox release: <https://aus4-admin.mozilla.org/rules?product=Firefox&channel=release>
    * Firefox beta: <https://aus4-admin.mozilla.org/rules?product=Firefox&channel=beta>
    * DevEdition: <https://aus4-admin.mozilla.org/rules?product=Firefox&channel=aurora>
* Or using the Balrog Scheduled Changes UI: <https://aus4-admin.mozilla.org/rules/scheduled_changes>

Update releasewarrior:
```sh
release task ${product} ${version} --resolve signoff
cd ../releasewarrior-data && git push
```

Further details and examples can be found on the [[Balrog page|Balrog and Scheduled Changes]]

If this is a Release (not a beta, devedition or RC), then schedule an update in Balrog to change the background rate of the rule to 0% the next day.
* Go to Balrog and "Schedule an Update" for the "Firefox: release" rule that changes "backgroundRate" to 0 at 9am Pacific the following day. All other fields should remain the same.
