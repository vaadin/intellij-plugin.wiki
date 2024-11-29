Available at https://plugins.jetbrains.com/plugin/23758-vaadin/

# Read before you start

⚠️  [Approval criteria](https://plugins.jetbrains.com/legal/approval-guidelines) - most important ⚠️ 

[Best practices](https://plugins.jetbrains.com/docs/marketplace/best-practices-for-listing.html)

[Approval guidelines](https://plugins.jetbrains.com/legal/approval-guidelines)

Plugin should follow consistent versioning rules (MAJOR.MINOR.PATCH)

There are multiple distribution channels available:
- Stable - official marketplace channels, visible by default to everyone
- beta, alpha, eap - popular common channel names available at `https://plugins.jetbrains.com/plugins/{beta, alpha, eap}/list`
- any other value - also possible, see [custom release channels](https://plugins.jetbrains.com/docs/marketplace/custom-release-channels.html)

# Publishing using Bender job

Easiest way is to use [intellij-plugin Bender job](https://bender.vaadin.com/buildConfiguration/Copilot_IntellijPlugin_BuildPlugin)

<img width="844" alt="image" src="https://github.com/vaadin/copilot-internal/assets/106965834/409cd730-cc32-49eb-aa3a-f591b517d04c">

Channels are automatically picked based on `Plugin version`:
- Stable - for official releases (MAJOR.MINOR.PATCH)
- EAP - for early access previews

After publication it is required to wait for JetBrains for approval:

<img width="600" alt="image" src="https://github.com/vaadin/copilot-internal/assets/106965834/7c86fbee-c42b-4f6b-99ec-28eeb4470bde">

# Release notes

Remember also to create user friendly [release notes](https://github.com/vaadin/intellij-plugin/releases/new) based on tag that has been automatically created by Bender.

<img width="600" alt="image" src="https://github.com/vaadin/copilot-internal/assets/106965834/f5adb584-3c19-4c24-a4c5-bea1a2585b35">

# EAP (Early Access Preview)

Each merged PR is automatically published to EAP channel.

To use EAP versions add https://plugins.jetbrains.com/plugins/eap/list to Custom Plugin Repositories

![image](https://github.com/user-attachments/assets/b8554690-8226-4f88-8b64-e5aec62688e8)

Stable version has priority over EAP, so uninstall it and after that you will have EAP version available in Marketplace:

![image](https://github.com/user-attachments/assets/e1810a53-a1d5-401a-a3a6-f5a69db7cf13)

# Marketplace Vaadin account

Ask marcin@vaadin.com or stepan@vaadin.com for more information.

# Debugging

To have a look into Kotlin sources, you need to attach them. Download zip bundle for proper branch from [IntelliJ repo](https://github.com/JetBrains/intellij-community) based on current `buildVersion` from `build.gradle.kts`. For `2023.3` branch will be `233`. Click `Choose sources` and point downloaded zip file, no need to extract contents.