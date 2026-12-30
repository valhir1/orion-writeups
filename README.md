# ORION and the homelab

ORION is a private AI assistant that I designed and run on two servers at home. On a normal day it prepares a morning summary, sorts incoming mail, answers questions from my notes, and looks into scheduled tasks that failed overnight. It can also draft replies, which I approve before they are sent. I use it from a phone app and a terminal. The language models run on the same two servers and answer private conversations as well.

The first version dates from mid-2026, and it moved to its current workstation in December. As of 30 December 2026 the setup has more than 60 scheduled tasks, about 20 application containers, around 40 written procedures for faults and changes, and a suite of 23,614 automated tests for the ORION server.

## What I built and run

| Area | What is in place |
| --- | --- |
| Linux and systemd | More than 60 timers, and every service they start reports its own failure |
| Containers and VMs | Docker containers for applications and models, plus VMs for lab work and testing |
| Remote access | A VPN for administration and a separate tunnel with sign-in for the phone app |
| Backups | Nightly copies to two storage targets, with restores tested on 6, 21 and 29 December |
| Monitoring | Checks of the application, models, storage and internet connection, with a second look before an alert goes out |
| Release and rollback | A fixed test before a new server version is installed, and one command to restore the previous one |
| Model evaluation | The same tasks for the models being compared, scripted checks and blind review |
| iOS client | A SwiftUI app with hosted builds, beta distribution and push notifications |

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/overview-dark.svg">
  <img alt="The phone app and the terminal connect to the ORION server on the workstation. The ORION server uses the main model there, administers the applications on the storage server, and falls back to a smaller model on the storage server if the main model stops. Scheduled tasks send a nightly backup to the storage server, which keeps two copies." src="images/overview-light.svg">
</picture>

## Pages

| Page | What it covers |
| --- | --- |
| [How ORION works](orion.md) | A request from start to finish, what needs my approval, and an outage test |
| [Choosing models](choosing-models.md) | Which model did best at which kind of work, with the test results |
| [Operating the homelab](homelab.md) | Monitoring, finding a failed component, and changing a running task safely |
| [Backups](backups.md) | What is copied and what three restore tests showed |
| [Incidents](incidents.md) | Six faults with symptom, cause, fix and what changed |
| [iOS client](ios-client.md) | Why the web app was replaced and how a build reaches the phone |

## Who did the work

I set the requirements, decide which changes go in, test them and run the system. AI coding agents wrote most of the code under my direction, and a second agent reviewed the larger changes before installation. The figures on these pages come from dated test records and operating notes.
