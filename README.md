# BAM Activity Pilot — installers

Signed installers for the BAM Activity Pilot agent (macOS and Windows). Source is
maintained privately; this repo only distributes the installers.

## Download (always the latest release)

- **macOS:** https://github.com/tyler-bam-ai/activity-pilot-install/releases/latest/download/ActivityPilot.pkg
- **macOS Screen Recording profile:** https://github.com/tyler-bam-ai/activity-pilot-install/releases/latest/download/ActivityPilot-ScreenRecording.mobileconfig
- **Windows 11:** https://github.com/tyler-bam-ai/activity-pilot-install/releases/latest/download/ActivityPilot.msi

## What it collects

How work time is spent — which application is in use, active vs. idle time, and how
often the person switches tasks. It does **not** store or transmit screenshots or
screen recordings, window titles, web addresses, file names, or keystrokes. Everything
is reduced on the device to non-identifying categories and counts.

## Install — macOS

1. Push `ActivityPilot-ScreenRecording.mobileconfig` via MDM first (grants Screen
   Recording so the agent can measure on-screen text density and motion on-device —
   it never stores or sends any image or text).
2. Install `ActivityPilot.pkg` (signed + notarized). It installs a per-user background
   agent that starts at login. The upload settings are built in: nothing to copy.

## Install — Windows 11

Install `ActivityPilot.msi` (silent: `msiexec /i ActivityPilot.msi /qn`). It starts the
agent at each user's sign-in, and the upload settings are built in: nothing to copy.
Self-contained, no runtime to install. If an MDM installs it while someone is signed
in, the agent starts at their next sign-in.

## Where data goes

The agent spools locally and uploads on a timer to the endpoint in its config file,
built into the installers. With no endpoint set it collects locally only.
