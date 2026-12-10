<p align="center">
  <img src=".github/readme-banner.svg" alt="Thick banner" width="100%">
</p>

Thick is a satisfying ASMR calculator. It wins as sound and touch in the first two seconds, not as a calculator. Every key press answers with a synthesized click and a distinct haptic, so doing arithmetic feels like pressing a chunky physical device.


![Thick main screen](screenshot.png)

Status: working prototype. Built November 2026. Native rebuild in TypeScript with React Native (Expo), no WebView, built locally. Phone tested 10 December 2026: works perfectly, no issues found. Store release pending. No Play Store claim.

## What it does

- Full calculator on a uniform 4 column grid. Every key is at least 68 px, built for thumbs.
- A synthesized click for every key, sounds synthesized in code. Operator keys sound deeper, and equals answers with a chime.
- A distinct native haptic pattern for each function.
- Dark mode, and an in-app function guide that explains every key.
- Works fully offline. No account, no data collected, nothing leaves the device.

## The design

The interface is modeled on a real chunky device: a cream body, a black pixel display, a blue ring dial, and a green LED. The keypad keeps the pastel keys and the oversized feel of the hardware it is based on.

## How it is built

Thick is a native app written in TypeScript with React Native (Expo), no WebView. Sounds are synthesized in code, not audio files. State is kept in local device storage. Native rebuild built locally and phone tested 10 December 2026 with no issues found; store release pending.

## Showcase only

This repository is a showcase. It contains no source code and no build files, and nothing here is open source. The screenshot(s) above are showcase images only. See NOTICE.md.

## Contact

Built by Yash Dashrath, Pune, India.

- Email: yashdashrath18@gmail.com
- LinkedIn: https://www.linkedin.com/in/yash-dashrath
- Yash MediaWorks: https://www.linkedin.com/company/yashmediaworks/