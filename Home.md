# intellij-plugin

Available at https://plugins.jetbrains.com/plugin/23758-vaadin/

## Read before you start

⚠️  [Approval criteria](https://plugins.jetbrains.com/legal/approval-guidelines) - most important ⚠️ 

[Best practices](https://plugins.jetbrains.com/docs/marketplace/best-practices-for-listing.html)

[Approval guidelines](https://plugins.jetbrains.com/legal/approval-guidelines)

Plugin should follow consistent versioning rules (MAJOR.MINOR.PATCH)

There are multiple distribution channels available:
- Stable - official marketplace channels, visible by default to everyone
- beta, alpha, eap - popular common channel names available at `https://plugins.jetbrains.com/plugins/{beta, alpha, eap}/list`
- any other value - also possible, see [custom release channels](https://plugins.jetbrains.com/docs/marketplace/custom-release-channels.html)

## Publishing using Bender job

Easiest way is to use [intellij-plugin Bender job](https://bender.vaadin.com/buildConfiguration/Copilot_IntellijPlugin_BuildPlugin)

<img width="844" alt="image" src="https://github.com/vaadin/copilot-internal/assets/106965834/409cd730-cc32-49eb-aa3a-f591b517d04c">

Channels are automatically picked based on `Plugin version`:
- Stable - for official releases (MAJOR.MINOR.PATCH)

After publication it is required to wait for JetBrains for approval:

<img width="600" alt="image" src="https://github.com/vaadin/copilot-internal/assets/106965834/7c86fbee-c42b-4f6b-99ec-28eeb4470bde">

## Release notes

Remember also to create user friendly [release notes](https://github.com/vaadin/intellij-plugin/releases/new) based on tag that has been automatically created by Bender.

<img width="600" alt="image" src="https://github.com/vaadin/copilot-internal/assets/106965834/f5adb584-3c19-4c24-a4c5-bea1a2585b35">

## Marketplace Vaadin account

Ask marcin@vaadin.com or stepan@vaadin.com for more information.
