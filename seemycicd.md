---
layout: default
title: Squeng AG
description: building the right thing right
---

{% include navigation.md %}

## SeeMyCICD

SeeMyCICD shows how it got onto the phone: which commit and which run of its pipeline built it,
how it was installed, and what the pipeline is doing right now. Squeng AG publishes it free of
charge, in Switzerland only, to demonstrate and teach CI/CD from GitHub to Google Play and the
App Store. The app's code and its pipeline are public on
[GitHub](https://github.com/SquengAG/SeeMyCICD).

### Support

Questions, problems or suggestions? Open an
[issue on GitHub](https://github.com/SquengAG/SeeMyCICD/issues), or write to
[seemycicd@squeng.com](mailto:seemycicd@squeng.com), in English or German. Issues are public, so
use email for anything you'd rather not share.

A report is easiest to follow up on when it names the phone, the version of Android or iOS, and
what the app shows under *This build*.

A vulnerability in the pipeline, which signs and uploads the app, should be reported privately,
as the [security policy](https://github.com/SquengAG/SeeMyCICD/security/policy) explains.

### Privacy Policy

As of 9 December 2026

This policy covers the SeeMyCICD apps for Android and iOS. It says what personal data is
processed, by whom and why. It follows the Swiss Federal Act on Data Protection (FADP).

#### In short

- Squeng AG receives nothing from the app. There is no account, and there are no analytics, no
  crash reporting, no advertising and no server of Squeng AG's.
- The app reads public information about its own pipeline from GitHub. GitHub sees the phone's
  IP address, as any server does.
- The app stores nothing on the phone.

#### Controller

Squeng AG, at the address given in the [imprint](/impressum).
Email: [seemycicd@squeng.com](mailto:seemycicd@squeng.com)

#### What the app does

**It asks GitHub about its pipeline.** When the app opens, and whenever it is refreshed, it asks
GitHub's API (`api.github.com`) for the latest runs of the pipeline of the repository that built
it, `SquengAG/SeeMyCICD`. This information is public. The requests go straight from the phone to
GitHub, Inc., USA, without signing in and without passing through Squeng AG. With each request,
GitHub receives the phone's IP address and a header naming the app and its version. GitHub
processes them under its own
[privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

**It asks the phone how it was installed:** from Google Play, the App Store, TestFlight or a
developer's computer. On Android, the phone itself knows. On iOS, the operating system may ask
Apple's App Store. The app shows the answer and sends it nowhere.

**It links to GitHub.** The commits and runs that the app shows link to github.com. Opening one
leaves the app, and GitHub's privacy statement applies there.

**It keeps nothing.** The app shows what it has just read and forgets it when it is closed. It
asks for no permission beyond internet access, and it contains no analytics, crash-reporting or
advertising libraries.

#### App stores

The apps are distributed through Google Play and Apple's App Store, and test versions through
Play's testing tracks and TestFlight, under
[Google's](https://policies.google.com/privacy) and [Apple's](https://www.apple.com/legal/privacy/)
own privacy policies. Google and Apple provide Squeng AG with aggregate statistics, such as
downloads and countries, and with crash reports from people who allowed sharing them in their
phone's settings. These don't identify anybody.

#### Email and issues

Messages to seemycicd@squeng.com contain the sender's address and whatever the message itself
says. Squeng AG uses them only to answer. A message is deleted once the request has been dealt
with, unless the law requires keeping it. Email is handled by Microsoft as part of Microsoft 365,
with data stored in the EU and the EFTA.

Issues on GitHub are public, and GitHub's privacy statement applies to them.

#### Disclosure and transfers abroad

Personal data is neither sold nor shared for advertising. Apart from Microsoft for email, nobody
processes personal data on Squeng AG's behalf. GitHub, Google and Apple, which the app and the
stores talk to directly, are based in the USA.

Nobody is profiled, and no decision is made automatically about anybody.

#### Rights

The FADP grants a right of access to one's personal data, and the right to have it corrected or
deleted. Since the app sends Squeng AG nothing, this concerns email above all. Requests go to
[seemycicd@squeng.com](mailto:seemycicd@squeng.com).

Complaints can be lodged with the Swiss Federal Data Protection and Information Commissioner
(FDPIC, [edoeb.admin.ch](https://www.edoeb.admin.ch)).

#### Changes

This policy changes when what the app does changes, and the current version is always the one
here. The app's source code is public, so anyone can check what it sends where.
