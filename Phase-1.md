# Phase I: Analyzing Users, Competitors, and Initial Designs

## Introduction

Prismatic Launcher is a mod manager and game launcher for *Stardew Valley*. You can use this desktop application to install, manage, and run your game instance. You can also manage different instances with different sets of mods. In phase one of development we mostly focused on research in how to accomplish several goals related to the project. Our main goals were integrating SMAPI, developing a basic UI, designing a database, and installing and managing mods. We developed SMAPI integration and a basic UX experience.

## Methods

We conducted research through browsing the current documentation of tools surrounding *Stardew Valley* modding. We pulled from a variety of sources including the [QT documentation](https://doc.qt.io/), [Nexus Mods API documentation](https://api-docs.nexusmods.com/), and [SMAPI documentation](https://smapi.io/). We also used ChatGPT to determine if the product was feasible to develop with the tools we found during research. It also provided us with some details on how we should structure and implement the technologies we found.

## Findings

Our findings showed us that QT is a solid framework for building our UI, interacting with the Nexus Mods API is doable, and SMAPI integration while challenging, is very possible and will be a wanted feature. ChatGPT also recommend we provide a way to rate limit Nexus, as Nexus has a 500 request per hour limit, while also providing a way for premium Nexus users to use their premium account. In addition, when it comes to updating mods, SMAPI has a built in update checker.

## Conclusions

Our discoveries showed that we wanted a well thought out UI that is easy to navigate while providing integrations with Nexus Mods API for both free and premiere users. We also need SMAPI integration which we can leverage its built in update checker instead of checking through the Nexus Mods API.

## Caveats

Some caveats are any technical details provided by ChatGPT are theoretical, meaning generated code may not work. A bigger bottleneck is with Nexus mods API as it is rate limited. A bigger caveat is that our findings were based in technical details. We did not perform any surveys on Stardew Valley players outside of our team.