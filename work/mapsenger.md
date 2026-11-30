# Mapsenger

Student project · 2017

A real-time, map-based messenger that won two awards and funding from the UW Foster School of Business.

![Two phones running Mapsenger: a group chat and a map of nearby places](https://junethanaon.com/img/old/mapsenger/hero.webp)

## Overview

Mapsenger is a map-based instant messaging application that allows users to discuss, search, and share information about places to meet and activities to do. This app eliminates the pain points of having to alternate between messaging and map apps by having everything you need to arrange a hangout built right into one app.

For this project, my main contributions were creating the information architecture, designing interactive prototypes, running usability tests, and building the app.

**Team:** June, Jihoon

**Role:** UX designer and developer

**Date:** Nov 2016 – Apr 2017

**Prototyping:** Sketch, Origami Studio

**Coding:** JS, React, Redux, Mapbox, PubNub

**Awards:** 2018 UW Business Plan Competition Prototype Funding; 2018 UW Science and Technology Showcase Best Poster

Video: https://www.youtube.com/watch?v=gkj2GV8yEc0

_Mapsenger intro video on YouTube ↗_

## Existing issues

When meeting with friends, choosing a mutually ideal location for everyone requires constantly switching between apps for navigation, curated reviews, and social networking. That's because the decision needs a lot of geospatial data from everyone in the group.

![Diagram of how friends choose a place today, switching between message and map apps](https://junethanaon.com/img/old/mapsenger/sharing_poi.webp)

## Solution

We propose Mapsenger, a mobile application that aims to streamline decision-making among friends. Mapsenger is a map-based, real-time messaging app that allows users to discuss, search, and share places to meet among a group of nearby friends. It's a delightful fusion of chat and navigation apps: it uses a communication channel, a spatial search engine, and visualization to improve group decision-making with contextual geospatial data.

![Mapsenger chat, map, and share screens on phones next to chat, map, and share icons](https://junethanaon.com/img/old/mapsenger/cover-2nd.webp)

## Design process

![Design process: brainstorm, ideate and sketch, design and prototype, user testing, implement, then iterate](https://junethanaon.com/img/old/mapsenger/design_process.webp)

## Brainstorm

From that point, we started to discuss the pain points in transferring the information between the messenger and map. In order to solve this problem, we decided to bring chat, search, and place information into one app. As a team, we brainstormed potential solutions.

![Whiteboard sketches from the Mapsenger brainstorm](https://junethanaon.com/img/old/mapsenger/brianstorming.webp)

## Designing the information architecture

Our goal was to create a simple, user-centered app that minimizes the user's workload when sharing spatial information. We included only the core functions: chat, location search, distance calculation and visualization, location sharing, and information about points of interest (POIs).

![Mapsenger information architecture and task flow](https://junethanaon.com/img/old/mapsenger/Revised_task_flow.webp)

## Designing the behavior flow

Based on the information architecture, Mapsenger is made of three main components: chat, search, and map. We put the messenger on the first screen so users can chat and gather more information before searching for places. Then they can browse, choose, and share their POIs with their loved ones with a single tap on a marker.

![Mapsenger behavior flow connecting the chat, search, and map wireframes](https://junethanaon.com/img/old/mapsenger/interactionMap.webp)

## Paper prototype usability test

We iterated our wireframe design by conducting informal usability testing with the low-fidelity prototype. Our participants provided feedback on error-prevention methods, accessibility, and discoverability of the UI. Participants were five users, both men and women, aged 22 to 35. Each session lasted 20 minutes. We created a 15-minute task list for participants to follow, then interviewed them to capture their frustrations and impressions.

![Mapsenger paper prototype screens](https://junethanaon.com/img/old/mapsenger/paperPrototype.webp)

![Participants tapping through the paper prototype during usability testing](https://junethanaon.com/img/old/mapsenger/handUsability.webp)

Based on the research results, we discovered that pricing, rating, and distance are the main components that help users decide where to go, so we iterated on the design by adding that information to the list view.

![Updated list view that adds price, rating, and distance for each place](https://junethanaon.com/img/old/mapsenger/user_findingsI.webp)

## Wireframe and UI design

![Mapsenger wireframes and final UI screens on one long board](https://junethanaon.com/img/old/mapsenger/artboard1.webp)

## Interaction design

As we were designing the UI wireframe and components, we realized that the most important function of this app lies in the transition between chat and map. Using Origami, Jihoon tested out different types of transition. With some external and internal design critique, we settled on an interaction that animates the map avatars into message avatars (the first clip below). It gave a good hint about who was talking and who was where.

### Chat and map transition

![Map avatars animating into message avatars as the chat opens](https://junethanaon.com/img/old/mapsenger/map_chat1-poster.webp)

![A map pin opening into the chat with a message preview](https://junethanaon.com/img/old/mapsenger/map_chat2-poster.webp)

![Chat messages sliding up from the map](https://junethanaon.com/img/old/mapsenger/map_chat3-poster.webp)

### Chat and search transition

![The search bar expanding from the top of the map](https://junethanaon.com/img/old/mapsenger/jh_head-poster.webp)

![A chat message bar sliding in from the bottom of the map](https://junethanaon.com/img/old/mapsenger/jh_bottom-poster.webp)

## Implementation

This is my favorite part. **I love turning my ideas into something real and seeing them help others.** For this step, I used **React.js, Redux, PubNub, and Mapbox to build the map-based messenger service.**

![Redux, React, and PubNub logos](https://junethanaon.com/img/old/mapsenger/development_tools.webp)

### Breaking down the application

The first step was breaking the application into components. This helped me understand how many components I needed and which ones could be reused.

![Mapsenger screens broken down into header, body, and footer components](https://junethanaon.com/img/old/mapsenger/components.webp)

### Application architecture and components

Then I drew a diagram of the application's states and data flow to use as a reference while building. It helped me understand how the app works and which data to pass to each component.

![Diagram of the app container, components, and data flow](https://junethanaon.com/img/old/mapsenger/redux_flow.webp)

### From design to code

I imported the design from Sketch into Zeplin to get CSS properties, and used CSS animations to create the interactions in the app.

![Mapsenger source code open in a code editor](https://junethanaon.com/img/old/mapsenger/coding.webp)

![Mapsenger screens moving from Sketch into Zeplin, with CSS specs](https://junethanaon.com/img/old/mapsenger/sketch_zeplin.webp)

### Interaction design with CSS animation

I used CSS animations to recreate Jihoon's high-fidelity prototype from Origami Studio. Here are the interactions in Mapsenger.

![Transitional navigation: the header changing between chat and search](https://junethanaon.com/img/old/mapsenger/header-poster.webp)

_Transitional navigation I_

![Transitional navigation: the place list extending and minimizing](https://junethanaon.com/img/old/mapsenger/extend_minimize-poster.webp)

_Transitional navigation II_

![A new message popping up over the map](https://junethanaon.com/img/old/mapsenger/message_popup-poster.webp)

_New message pop-up_

## Final deliverable

![Mapsenger final demo: two phones chatting, searching for Thai food, and sharing a place on the map](https://junethanaon.com/img/old/mapsenger/final-poster.webp)

_Final demo_

Web page: https://junethanaon.com/#mapsenger
