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

<img width="850" alt="image" src="https://github.com/vaadin/intellij-plugin/assets/106965834/6be2fd60-8f00-4e74-8093-0701238eb4ee">

There are 4 channels available in job configuration:
- Stable - for official releases
- beta, alpha - for pre-releases
- pre-alpha - for testing

## Marketplace Vaadin account

<img width="600" alt="Vaadin account on Marketplace" src="https://github.com/vaadin/intellij-plugin/assets/106965834/cd859f24-d6df-4df1-836a-44b7da4f9ffd">

Ask Marcin or Stepan for more information.