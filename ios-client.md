# The ORION iOS client

ORION began with a web app on the phone. Its weak point was notifications. Tapping one often reopened the last screen instead of the message it was about, because the browser did not pass the tap on to the app. As a workaround the server kept a list of sent notifications, and the page guessed from it which one I had tapped. I replaced the web app with a native one written in SwiftUI.

## What the app does

The app talks only to the ORION server. Chat shows a reply while it is being written, and a request for approval appears inside the conversation. Other screens show the daily summary, the state of the servers and recent activity.

Because the server chooses the model and holds the conversation, many changes need no new app. The change on 30 December 2026 that lets the smaller model take over during an outage was a server update only.

## From a change to a build

The computer I develop on is not always switched on, so Xcode Cloud compiles the app.

1. A change starts from the latest source and touches only the app. Server changes are released separately.
2. The branch is pushed and a check run compiles the iOS and macOS versions.
3. A visual change is rendered as images and looked at before it is released.
4. After the merge, an archive run builds the app and uploads it to TestFlight.
5. The release tool assigns the build to the internal test group and confirms that it can be installed.

The fifth step was added after a build was uploaded and processed without ever reaching the phone. A successful upload says nothing about who can install the build. The final check is the build number on the phone itself, since the status report covers all of my devices together.

## Keeping the beta alive

A TestFlight build expires after 90 days. A daily task checks the date. When fewer than 35 days are left, it uses the newest finished build if that one lasts long enough and otherwise starts a new one. It starts at most one a week, so a problem at the build service does not turn into a row of failed attempts.

If an update breaks the app, TestFlight can install the previous build while the source is corrected.

## Two faults with the same pattern

Notifications and distribution both failed at a point where the service in between reported success. The push service had accepted a message that the phone did not show, and the build service had finished a build that the phone could not install. The [incidents page](incidents.md) describes both. In each case only a check on the phone showed the fault.
