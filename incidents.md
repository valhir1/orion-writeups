# Incidents

Six faults from 2026, each with symptom, cause, fix and what changed afterwards.

| When | What failed | Cause |
| --- | --- | --- |
| Earlier in 2026 | Timers stayed idle after a restart | An edit had cleared their start triggers |
| Earlier in 2026 | An accepted notification never appeared | The app had not asked for permission |
| Earlier in 2026 | A finished beta never reached the phone | The build was not assigned to the test group |
| 9 November | No internet for about eight hours | A stalled network device |
| 22 December | "No space left" on a disk with free space | Too many files |
| 27 December | The main model stopped | Another script used up the memory |

## Timers that never started again

- **Symptom:** After a cold start, 11 systemd timers did not run. One of them checked the other monitors.
- **Cause:** I had lengthened the interval of 15 timers with drop-in files. An empty `OnUnitActiveSec=` line clears the old interval, but it also clears every other relative trigger, including `OnBootSec=`. Nothing was left to start the first run.
- **Fix:** Each drop-in now sets all of its triggers again.
- **What changed:** After any timer edit I check that systemd lists a next run.

## A notification that was accepted but not shown

- **Symptom:** The push service accepted the message and the phone stayed silent.
- **Cause:** The app had registered the device without asking for permission to show notifications.
- **Fix:** The app asks at first launch and says so when notifications are off.
- **What changed:** The server records the permission of each device and no longer counts an accepted message as delivered.

## A beta that never reached the phone

- **Symptom:** The build had been uploaded and processed, but the phone still offered an older one.
- **Cause:** New builds were no longer added to the internal test group. I did not find out why the automatic assignment stopped.
- **Fix:** I assigned the build to the group explicitly.
- **What changed:** The release tool makes that assignment and confirms it before I am told to update.

## Internet outage with a healthy home network

- **Symptom:** On 9 November the internet connection was down for about eight hours, while local services kept working.
- **Cause:** Either the provider's gateway or the router had stalled. Both were restarted, so I cannot say which.
- **Fix:** Switching both off and on.
- **What changed:** A watcher can now restart the router during a longer outage, but no real outage has tested it yet. The procedure restarts one device at a time and tests name resolution with a made-up name, because a cached answer can hide a dead connection.

## Free space, but no new files

- **Symptom:** On 22 December new shells failed with "No space left on device" although the temporary file system had space.
- **Cause:** It had run out of inodes. One folder of old test runs alone used 1,014,721. The automatic cleanup removed nothing, because it only looked at how old the top folder was. It was the third time in December.
- **Fix:** Delete old runs one at a time, after checking that nothing is using them.
- **What changed:** The procedure measures again a minute later. If the number is still climbing, cleanup stops until the program that writes the files is found.

## A script that stopped the model

- **Symptom:** On 27 December the main model stopped answering. The container can still be shown as running, because only the engine inside it has ended.
- **Cause:** A script without a memory limit used up the memory and brought the model down.
- **Fix:** Start the model again once enough memory is free.
- **What changed:** The written procedure now gives heavy one-off scripts their own systemd scope with a memory limit, so that the script is stopped and not the model. Recovery starts by asking the engine whether a model is loaded.
