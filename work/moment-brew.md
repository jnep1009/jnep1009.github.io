# Moment Brew

Student project · 2018

Smartphone-based AR for capturing and sharing special coffee moments.

![A hand holding a phone over a patterned coffee cup, showing an AR drawing](https://junethanaon.com/img/old/moment/hero.webp)

## Overview

What makes a moment special? Moment Brew is a mobile augmented reality product that allows users to visually express and capture their thoughts, feelings, and context of their unique coffee-accompanied moments and share them with others. It also opens up new possibilities for enhanced social interaction, as it allows users to draw in the same 3D world, both synchronously and asynchronously, even when they are physically apart.

For this project, my main contributions were designing features and building a partially functional mobile augmented reality app with Vuforia and Unity. I also took part in brainstorming, ideation, user research (social media data scraping and analysis), usability testing, prototyping, and designing the poster.

**Team:** June, Jihoon, Nichole

**Role:** Designer and prototyper

**Date:** Jan 2018 – Mar 2018

**Prototyping:** Sketch, Unity, Vuforia

Video: https://www.youtube.com/watch?v=mEUrTGneApQ

_Moment Brew concept video on YouTube ↗_

## Background

### What makes a coffee moment special?

People go to coffee shops for various reasons, and their experiences with coffee are often unique, whether it is solitarily enjoying coffee, studying with classmates, listening to ambient music, reading a book, visiting a new place, or trying a new drink. **There are hundreds of things people do over coffee. How can we help them capture or co-capture those moments in a more fun and meaningful way?**

Through our capstone project, we sought to explore how we can help people capture and share special and memorable moments more effectively. We focused on coffee drinking, which holds many ingredients of a unique, memorable moment, and followed an extensive human-centered design process over 10 weeks to create a solution that enhances how people capture and share their cherished memories.

## Process

![Process: research, ideate and sketch, design and prototype, user testing and evaluation, build](https://junethanaon.com/img/old/moment/process.webp)

## Research

We conducted a multi-methodology research effort to better understand how people define their “unique moments,” how they wish to capture them, their coffee-drinking experience & current use of technology, and how academic researchers have sought to explore these questions in their respective fields.

![Research methods: public ESM data analysis, user interviews, literature review, and contextual inquiry](https://junethanaon.com/img/old/moment/researchMethods.webp)

### What makes a moment special?

The uniqueness of a moment motivates people to capture and share it. With this card-sorting exercise, we wanted to know which ingredients make a moment special. This was an important interview question, because it helps us understand what components are prioritized over the others in a given moment. We also wanted to see whether coffee moments had different priorities. Emotion/feeling and people ranked highest in both the general and coffee-drinking contexts.

![Card sort ranking of what makes a moment special, in general and over coffee](https://junethanaon.com/img/old/moment/cardSort_result.webp)

We saw a hierarchy emerging in the participants’ responses: the seemingly separate components turned out to be codependent and ranked at different levels of influence. At the top, emotion/feeling positions itself as the bigger umbrella that’s influenced by other components. Similarly, there were some lateral and pseudo-influencing relationships. For example, weather is influenced by location/time. Activity and people can be related, since a meeting usually takes place when two or more people gather.

![Hierarchy of moment ingredients, with emotion and feeling at the top](https://junethanaon.com/img/old/moment/cardSort_combined.webp)

### How do people capture and share coffee moments today?

In order to understand people's current behavior in sharing and capturing coffee moments, we analyzed public ESM data from public Instagram posts containing “#starbucks.” We chose Starbucks because it is one of the largest coffee chains, and we speculated it would have a big social media presence. We used a Python script to scrape over 9,500 public posts, then manually categorized 3,000 randomly chosen posts.

![Analysis of a public #starbucks Instagram post, tagging context, drink, emotion, location, and weather](https://junethanaon.com/img/old/moment/igHash.webp)

### Extracting insights

Based on our research data, we distilled recurring themes and patterns across our research into 5 insights.

![Insight 1: people go to buy coffee not just to drink coffee](https://junethanaon.com/img/old/moment/i1.webp)

![Insight 2: people want to capture their moments visually](https://junethanaon.com/img/old/moment/i2.webp)

![Insight 3: people involve non-image components to augment their moment-capturing](https://junethanaon.com/img/old/moment/i3.webp)

![Insight 4: people treasure moments with one another](https://junethanaon.com/img/old/moment/i4.webp)

![Insight 5: people value their feelings and emotion in their moments](https://junethanaon.com/img/old/moment/i5.webp)

## Ideation

### Affinity diagram

To start out the ideation phase, we conducted an affinity diagramming exercise as a team to examine emerging patterns and groupings of objects, materials, and activities around coffee-drinking and moment-capturing.

![Affinity diagram of sticky notes on a wall](https://junethanaon.com/img/old/moment/IMG_2651.webp)

Based on the affinity diagrams and our previous research insights, we realized that the ideas around moment-capturing in the context of coffee drinking differ by the intent and the object of capture. We clustered them into the following three different user scenarios.

![Affinity clusters for three scenarios: takeout, solo, and social activity](https://junethanaon.com/img/old/moment/ideationCombined.webp)

These 3 user scenarios can be visualized as the user flow below. As this flow shows, the unique moments in coffee drinking can occur once the user picks up the drink.

![User flow showing where the three scenarios branch after picking up a drink](https://junethanaon.com/img/old/moment/3scenarios.webp)

## Brainstorm and sketch

Using the three insight-driven user scenarios, we conducted a series of sketching sessions to brainstorm and come up with possible features and methods that could potentially improve the current ways of moment-capturing in the context of coffee-drinking. The ideas spanned different stages of the three scenarios. Some focused on fun ways to capture moments, while others revolved around setting up a unique moment, such as social planning and coffee recommendations.

![Concept sketch 1, Digital Object Placer: placing digital objects around the drink](https://junethanaon.com/img/old/moment/sketch-7.webp)

![Concept sketch 2, Token of Relationship: capturing who a moment was with](https://junethanaon.com/img/old/moment/sketch-6.webp)

![Concept sketch 3, Coffee Recommender: suggestions based on mood and context](https://junethanaon.com/img/old/moment/sketch-5.webp)

![Concept sketch 4, Capture Reminder: a reminder to capture a moment](https://junethanaon.com/img/old/moment/sketch-4.webp)

![Concept sketch 5, Story-teller: adding the story of a special day to a moment](https://junethanaon.com/img/old/moment/sketch-3.webp)

![Concept sketch 6, Drink Avatar: decorating the drink in a photo](https://junethanaon.com/img/old/moment/sketch-2.webp)

![Concept sketch 7, Drawing Illustration: adding freeform drawings to a captured moment](https://junethanaon.com/img/old/moment/sketch-1.webp)

### Concept refinement

We conducted short semi-structured interviews and design evaluation on the sketches and storyboards to see which concepts best met people’s needs and the product’s purpose. Feedback from 4 participants on how they viewed our concepts helped us narrow the ideas down from many to a few.

![Design evaluation scores for each concept, with Drawing Illustration rated highest](https://junethanaon.com/img/old/moment/designEvaluation.webp)

Participants liked my idea, Moment Brew. It allows users to add 2D freeform drawings in a 3D world. It enables users to express and capture their thoughts, feelings, and experience in a visual way. It can also help them experience their special moments in a more meaningful and creative fashion. It also opens up possibilities for enhanced social interaction, since users can draw in the same 3D world at the same time, even when they’re physically far apart. They can also save these drawings to a geographic location or a fixed anchor point (e.g., a unique marker on an object) and share them with others who come across the same place or object later.

![Concept sketch 7, Drawing Illustration: adding freeform drawings to a captured moment](https://junethanaon.com/img/old/moment/sketch-1.webp)

## Design

### Moment Brew scenarios

![Moment Brew scenarios as a flow](https://junethanaon.com/img/old/moment/scenario.webp)

### Initial wireframe

![Initial Moment Brew wireframe sketched on a whiteboard](https://junethanaon.com/img/old/moment/initialWireframe.webp)

### Paper prototype

![Moment Brew paper prototype](https://junethanaon.com/img/old/moment/paperPrototype.webp)

### Interaction map

![Moment Brew interaction map connecting the app screens](https://junethanaon.com/img/old/moment/interactionMap.webp)

### UI design

![Moment Brew UI on four phones, showing AR drawings on a coffee cup](https://junethanaon.com/img/old/moment/uiDesign.webp)

## Design iteration

### Usability studies

For the evaluation phase, we used task-oriented usability testing and the Concurrent Think-Aloud (CTA) protocol to gather real-time feedback on our concept and prototype from the target user base. We wanted to start out by testing the paper prototype with a couple of participants, then iterating on the digital prototype with a few more participants based on their feedback. Our target users are people who:

- Are young adults and/or adults

- Have experience with smartphones and their cameras

- Buy coffee from cafes and coffee shops on a regular basis

- Use social media platform(s) on a regular basis

![Usability study sessions and findings for each task](https://junethanaon.com/img/old/moment/usabilityAll.webp)

## Final design

### Core functions

![Core functions: solo drawing, co-drawing, save and share, and the moment archive](https://junethanaon.com/img/old/moment/coreFunctions.webp)

### Core drawing features

![Annotated drawing screen showing the main drawing tools](https://junethanaon.com/img/old/moment/coreDrawing.webp)

## Implementation

After having a concrete design direction and final prototype, we took another step forward into the implementation process. We researched AR development to find the software and SDKs that best suit our app. In the end, we chose the Vuforia platform and the Unity game engine to build a partially functional mobile AR app. We chose them mainly because Vuforia’s Image Target feature can recognize and track objects by analyzing the contrast-based features the camera sees. That let us detect the cup from a unique pattern we designed for the cup sleeve.

![Unity and Vuforia logos](https://junethanaon.com/img/old/moment/technology.webp)

### Implementation process

![Implementation process, from the image target to the drawing canvas](https://junethanaon.com/img/old/moment/impleProcess.webp)

### How it works

![How drawing works: the camera detects the cup sleeve and draws on a 3D canvas](https://junethanaon.com/img/old/moment/howDrawing.webp)

### How to create a canvas

![Steps to create a drawing canvas on the cup](https://junethanaon.com/img/old/moment/buildingCanvas.webp)

## Final deliverable

Video: https://www.youtube.com/watch?v=dGAbiIkfXfI

_Moment Brew final demo, part 1 on YouTube ↗_

Video: https://www.youtube.com/watch?v=oMYc0e6M8K4

_Moment Brew final demo, part 2 on YouTube ↗_

## Reflection

This project gave me the chance to explore a new technology, augmented reality, with a human-centered approach. We took AR somewhere more user-centered, unlike the current trend that focuses heavily on gaming and entertainment.

My biggest growth was taking part in research and design, and building a working prototype, starting without good prior data or much academic research to build on.

### Limitations and concerns

- **Technical feasibility** We built only the solo drawing feature because we didn’t have enough resources (e.g., time and incentive) to build and deploy the other two features, collaborative drawing and the moment archive. Those need a web server and a real-time communication server.

- **Social interaction** We understand that too much smartphone use outdoors can make people feel disconnected or isolated from the real world. Moment Brew can ease this by connecting distant friends through sharing and co-capturing moments.

- **Privacy** The main concern with Moment Brew is unwanted use of the camera and microphone. This is a common issue for every smartphone-based AR app. We believe Moment Brew’s onboarding should give users the assurance and security they expect when the app asks for access to the camera, microphone, or location.

### Next steps

- Implement improvements and additional features based on user feedback

- Explore using this technology in the commercial coffee market

- Explore using this technology in fields beyond coffee

Web page: https://junethanaon.com/#moment-brew
