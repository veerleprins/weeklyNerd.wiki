## Build in Amsterdam

_Given by [Fenna de Wilde](https://nl.linkedin.com/in/fenna-de-wilde)_

### Introduction

Build in Amsterdam is a digital agency that combines strategy, branding and e-commerce, also known as emotional clicks. The company consists of 30 people, 10 of which are developers. About half of these 30 people are women.

### Working method

- Starts with strategy - what do we want the user to experience
- goal: take the experience with you
- then wireframes for functionality

### Tech Stack

Within Build in Amsterdam, a lot of work is done with Next.js, contentful & Vercel.

### Case Study

The project presented was called mammut which was about mountaineering equipment. The assignment was to make a website for the most extreme clothing line. Together with mountaineer Danny Arnould, we looked at new climb routes. The weather conditions are really extreme, think about -40 degrees Celsius. A lot of cool content was shot during this project, this was really necessary for the website

Baikal - Mammut expedition. Bold photo with text over it. Taken along with Danny's story. Content is key.

Through animations, we wanted to convey information clearly - just like the clothes he was wearing.

Everything is scroll based. This is made to really take you as a user to that expedition. (it's a very long page) svg animation with climbing.

Intent; feeling from morning to evening.

we arrive at the last product; dark area, end of page.

(website has four different pages)

provide information about material with animations and scroll.

SVG - loti for animations.

KEY principles applied:

1. Use transform or opacity

- Javascript - style - layout - paint - composite layers (looks like a waterfall)
- blur would not go well because it is in paint phase. fixed by background changing opacity.

2. Avoid Layout Trashing

- Occurs when JavaScript repeatedly writes, then reads from the DOM, causing a document reflow.
- what you should NOT do: number of paragraph element. forced
- Request values only at first render and resize.

3. Animate with an rAFloop

- But you also don't want to animate in a scroll event.. but DO window.requestAnimationFrame(callback);
- useful for what? animate simultaneously.

4. Stop everything out of view
   -Intersection Observer API. - observes intersection between DOM element and viewport

- senses asynchronously.

Why handy?

- lazy loading media
- pausing videos
- pause animations
- hide fixed elements
