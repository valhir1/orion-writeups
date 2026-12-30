# Operating the homelab

The homelab is two servers with separate roles.

| Server | What it runs |
| --- | --- |
| Workstation, one consumer graphics card | The ORION server, the main language model, the model router and more than 60 systemd timers |
| Storage server | About 20 application containers, VMs for lab work and testing, a smaller language model, and the backups |

I administer both over a VPN when I am away. The phone app reaches ORION through a separate tunnel that ends at a sign-in page.

## Monitoring

Small scripts do the checking, and a language model is only called once there is a fault to investigate.

| What is checked | What the check looks for |
| --- | --- |
| ORION server, router and tunnel | Whether each one answers |
| Storage on the workstation | Free space and the number of files, because either can run out first |
| Storage array, disks and main applications | Faults and stopped services |
| Main model | Whether it is loaded. It can be restarted automatically |
| Internet connection | Whether it is up. A longer outage can trigger a router restart, which has not been needed so far |
| Scheduled tasks | A failed service reports itself |

An alert goes out when a state changes and not on every run. The fault is checked again first, and the recovery is reported as well.

## Finding the failed component

A request from the phone passes through the tunnel, the ORION server, the router and the model. The first question is therefore where it still works.

| What I see | Where I look next |
| --- | --- |
| It fails at home and away | The server process, then recent installations |
| The server answers but a chat stalls | The router, then a small request to the model. A healthy router says nothing about the model behind it |
| It fails only away from home | Whether the tunnel reaches the sign-in page, then the internet connection itself |

The storage server also needs a check after its weekly backup, which stops and starts the containers one after another. I compare the names of the running containers with a saved list, because a total can look right while one container is missing. Some VMs are off on purpose, and the list keeps me from starting those.

## Changing a running task

1. Work on a copy of the script and test it with one good and one failing input. The copy writes to its own folder and sends no notifications.
2. Save the installed script and confirm that nobody changed it in the meantime.
3. Put the new file in place with a single rename, so that a half-written script can never run.
4. After the next run, check the exit status and read the output.
5. If it is wrong, put the saved file back. Anything already sent cannot be recalled, which is why the test copy stays silent.

Larger updates use an installer that does the same for many files. The one for 27 December 2026 replaced 38 files and was built to stop if any affected service was busy. Its 204 tests covered installation and rollback in a throwaway folder with a simulated service manager.

Rollback was needed for real on 29 December, when a change to model routing undid itself. Its final check asked each model a question that had no clear answer, so a sensible reply counted as a failure. I replaced the question, asked the new one 12 times of each model with 12 right answers from both, and the second installation passed.
