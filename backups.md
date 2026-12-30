# Backups and restore tests

Every night the workstation copies its data to the storage server twice, first to a fast pool and then to a parity-protected array. I count a backup as working only after data has been restored from it, and that was tested three times in December 2026.

## What is copied

| Data | How |
| --- | --- |
| Notes and documentation | A Git repository with its full history |
| ORION's data and documents | A daily archive, seven kept |
| Scripts, timers and service definitions | Copied as files |
| Application settings | Copied with sensitive values left out |

Files that were changed or deleted stay available for another seven days. The task refuses to write when the storage pool is not mounted, and it tries three times before it reports a failure. Each destination records the time of its last copy, and the first one also notes when a part of the run failed. A current time on the pool with an old one on the array points to the second step.

## Restore tests

| Date | Restored from | Result |
| --- | --- | --- |
| 6 December 2026 | Pool | All 53 databases passed their integrity check and the notes repository cloned cleanly |
| 21 December 2026 | Array | 11,402 files and 60 intact databases. The newest commit matched the live repository at backup time |
| 29 December 2026 | Array | ORION restored and checked both data sets in 93 seconds. The copy was 18 hours old |

The first test also showed a gap. The data came back, but a rebuilt workstation would also need its scripts, timers and service definitions, and those existed only on the workstation. They were added to the nightly copy the same day.

The third test was a practice task that ORION did without a hint. A reviewer checked its figures on the machine and found them right, but rejected one piece of advice. ORION had suggested deleting the write-ahead files next to the databases, and those can hold the newest entries. The written procedure now says to keep the two together.

All three tests measured the recovery of data. Rebuilding a complete workstation takes longer and is a separate exercise. On the earlier system a rehearsal command also started the ORION server on the restored copy, without network access, and read back its tasks and conversations.

## The failure in October

On 14 October 2026 the storage server restarted and left the backup task with a stale network file handle. The task kept running on schedule, but for about 36 hours nothing was saved and nothing reported it. The repair was to mount the share again before every run and to fail loudly when a source is missing.

The current system uses a different backup method, but the lesson is part of its procedure. A backup is checked by the date and status on each destination, because a healthy scheduler does not prove that a copy was made. If files on the workstation have been damaged, the nightly task is paused first so that the next run does not copy the damage.
