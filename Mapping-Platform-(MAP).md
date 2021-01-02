<a id="top"></a>
![logo](https://user-images.githubusercontent.com/9198668/85232285-68543380-b430-11ea-8353-1aafb79baf78.png)
***

## DOCUMENTATION STAGE: WIP - This documentation page is still a work in progress.

For API Endpoints documentation, please refer to this Stoplight page::
[API](https://theiofoundation.stoplight.io/docs/projectlockdown/docs/index.md)

For UXUI technical information as well as other diagrams, please refer to this Figma board:
[MAP](https://www.figma.com/file/aqMv7PnA2WXUabC5mT1Vvs/PROD-MAP-v2?node-id=0%3A1)





# Project Lockdown: Mapping Platform module

# Table of Contents
1. [About this module](#about-this-module)
2. [The module in Project Lockdown](#the-module-in-project-lockdown)
3. [General overview of the module](#general-overview-of-the-module)
4. [Accessing the module](#accessing-the-module)
5. [Contributing](#contributing)

6. [Abstract](#Abstract)
7. [Features](#Features)
   - 3.1 [Localization](#Localization)
8. [Geography](#Geography)
   - 3.1 [Territories](#Territories)
   - 3.2 [Regions](#Regions)

9. [Embedding](#Embedding)

***

# About this module

The Mapping Platform (MAP) module offers an accessible representation of the data in Project Lockdown.
It provides:
- An interactive map where DataSet Layers (DSL) are presented
- A StatsBox (SB) with contextual information valuable to the DSL
- A Time Slider (TS) to navigate through the DSL across time
- A Territory Detail Overlay (TDO) that showcases all the DSL data points organized by categories + a report view of them
- A Search box (S) to locate specific territories
- A Tab Menu (TB) that contains all the specific information of the DSL, from methodology to information on each data point
- A simple QueryString controlled interface that allows to customize the final user experience and embed the MAP in any other website

<a href="#top">Back to top</a>

# The module in Project Lockdown
The following diagram showcases how this Module integrates in the project:

<img src="https://github.com/TheIOFoundation/ProjectLockdown/blob/master/docs/Diagrams/%5BTIOF%20PLD%5D%20Docs%20%5BP%5D%20General%20Modules%20Diagram%20Focus%20MAP%20ENG%20v1.0.png" alt="MAP Module Diagram" title="MAP Module Diagram"/>

<a href="#top">Back to top</a>

# General overview of the module
The following diagram showcases the general design of the MAP module:

[WIP]

<a href="#top">Back to top</a>

# Accessing the module
To access the MAP, please visit
https://ProjectLockdown.earth (Status: DEPLOYED - To be converted into https://map.ProjectLockdown.world)

The MAP offers the possibility of using regional TLDs in order to customize the landing area in an easy, intuitive manner according to Project Lockdown's [regions](https://github.com/TheIOFoundation/ProjectLockdown/wiki/Mapping-Platform-(MAP)#regions).

- [Africa](https://ProjectLockdown.africa)
- [Asia](https://ProjectLockdown.asia)
- [Europe](https://ProjectLockdown.eu)
- [Middle East](https://ProjectLockdown.me)
- [South America](https://ProjectLockdown.lat)
- [North America](https://ProjectLockdown.us)
- Pacific (Note: currently no TLD has been identified. Should you have a suggestion, please let us know https://github.com/TheIOFoundation/ProjectLockdown/issues/57)

<a href="#top">Back to top</a>

# Contributing
The open GitHub Issues can be found here:

Pending tasks (Labels: Module: MAP + Stage: Ready)
https://github.com/TheIOFoundation/ProjectLockdown/issues?q=is%3Aopen+is%3Aissue+label%3A%22Stage%3A+Ready%22+label%3A%22Module%3A+MAP%22

Tasks in progress (Labels: Module: MAP + Stage: In Progress)
https://github.com/TheIOFoundation/ProjectLockdown/issues?q=is%3Aopen+is%3Aissue+label%3A%22Module%3A+MAP%22+label%3A%22Stage%3A+In+Progress%22

Upcoming tasks that are being prepared (Labels: Module: MAP + Stage: Not Ready)
https://github.com/TheIOFoundation/ProjectLockdown/issues?q=is%3Aopen+is%3Aissue+label%3A%22Module%3A+MAP%22+label%3A%22Stage%3A+Not+Ready%22

<a href="#top">Back to top</a>

# Geography

## Territories

See Territories policy

## Regions
Project Lockdown aims to empower local communities and has designed the whole platform with localization as a core objective and it does so by providing access to the mapping platform through different regional TLDs and a range of languages to experience the interface.

Available TLDs (per Region)
- [Africa](https://ProjectLockdown.AFRICA)
- [Asia](https://ProjectLockdown.ASIA)
- [Europe](https://ProjectLockdown.EU)
- [Middle East](https://ProjectLockdown.ME)
- [North America](https://ProjectLockdown.US)
- [South America](https://ProjectLockdown.LAT)


<img src="https://user-images.githubusercontent.com/9198668/85293216-9fc5ed00-b4cf-11ea-8a6e-6257b690fc81.png" alt="TLD areas on desktop" title="TLD areas on desktop" xwidth="100" xheight="100" />

<img src="https://user-images.githubusercontent.com/9198668/85293210-9d639300-b4cf-11ea-9874-ad7361de822d.png" alt="TLD areas on mobile" title="TLD areas on mobile" xwidth="100" xheight="100" />

<a href="#top">Back to top</a>






# Embedding

The mapping interface has also been designed so that it can be embedded in other websites and allowing a full customization of the user interface to integrate seamlessly with its host environment.
Examples can be seen in our [sample page of TLDs and embedding options](https://TIOF.Click/PLDSamples).

Note: The full list and description of parameters will be published soon.

<a href="#top">Back to top</a>


