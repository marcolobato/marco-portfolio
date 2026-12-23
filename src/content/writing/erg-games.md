---
title: "Rebuilding my rower’s games: Rowing Games"
date: 2026-12-22
description: "Phone games for rowing machine workouts. They help you hold your pace and keep your intended intensity, so you get a good workout in just 15 minutes."
image: "/images/writing/erg-games/01-phone-on-rower.jpg"
cardSummary: |-
  The games on my rowing machine threw off my rhythm, and they didn’t give me the cues I got from paid apps and YouTube workouts. Those had their own problem. If I stopped in the middle of a block, I had to start over.

  So I built my own, and learned how to make an app that talks to hardware. Rowing Games read the rower’s live data over Bluetooth, cue me like a coach, and let me pause and pick up where I stopped. Claude Code helped me stream the rower’s data and the audio cues. I did the design and rowed every test.
tools:
  - label: "Claude Code in VS"
  - label: "HTML, CSS and JavaScript"
  - label: "Web Bluetooth"
  - label: "Web Audio"
  - label: "Bluefy browser"
artifact:
  image: "/images/field-notes/erg-games-artifact.png"
  caption: "Try Rowing Games and sign up"
  # Links to the Rowing Games landing page, which links on to the game and the sign-up form.
  href: "/rowing-games/"
---

An erg is a rowing machine. I have a Concept2, and I used to row with Asensei, which pairs structured workouts with video of an instructor. The structure and the cues helped me pace myself and know how hard I was working.

Running and cycling are my main sports now. I don’t row enough to keep a yearly subscription. But when I just want to row, I miss the structure and I miss the cues. I want a good workout in 15 minutes, with something telling me when I drift.

So I made games that do that job, on my phone. I call them Rowing Games. They were also a way to learn something I had never done: build an app that depends on a piece of hardware, with Claude connecting my phone to the rower.

The picture at the top is a composed image of my ideal setup. I bought a magnetic MagSafe mount, so my phone sits on my rower. It plays Skipping Stones in the style of the PM5 UI.

---

## What the rower’s own games get wrong

The Concept2 has a monitor called the PM5, and it comes with games. They miss the mark for me. They throw off my rhythm and my intensity, and none of them feels like a structured 15-minute workout.

Fishing makes me change my power and rhythm to score. In a workout where holding a pace is the point, that works against me. Darts is better, but its targets never change.

Asensei was my go-to app for years. It taught me to use the erg and gave me great, structured workouts. But each session is tied to the instructor’s video. If I stop 21 minutes into a block to tend to my dog, I have to restart the whole block. The blocks are fixed, too. I can’t shorten a session, pause, redo a block or add one.

I liked Asensei’s workouts. But I’ve been using Claude to design my own software. So why not make my own games?

---

## One prompt to hear the rower

It started with a question. Could my PM5 talk to my phone, so I could make my own games? I asked Claude, and in one prompt it connected to the PM5 over Bluetooth. Concept2 publishes a public guide to the data the monitor shares, and Claude worked from it.

My intent was simple. A game should give me the cues the coach in the videos would. It should not reward me for rowing faster. It should reward me for holding the pace and intensity I set.

The aha moment came when Claude got my computer talking to the rower over Bluetooth. Then it helped me get the same link working on my phone, in a browser that supports it, and built the tools I needed to troubleshoot each step. Knowing I could do this gave me the nerve to take on my headphones next.

Then I turned from the technical side to the design: mood boards, a light and a dark look, and features inspired by the PM5, now made for my phone.

![A mood board from the visual design work](/images/writing/erg-games/02-mood-board.png)
*I stayed close to the PM5’s own screens and games, with a little Game Boy, instead of a mobile UI. Simple games on low-resolution screens have to read well from a distance.*

![The same game screen in light mode and dark mode, side by side](/images/writing/erg-games/03-light-and-dark.png)
*Light and dark, both built on the PM5 monitor.*

---

## Two games that reward my pace

**Pyramid Darts.** A crosshair moves with my stroke rate, and a dart lands every two seconds. I started here, improving the PM5’s own Darts game to get a first version with everything working. Each workout climbs three pyramids, for example: 90 seconds at 24 strokes a minute, 60 at 26 and 30 at 28, with an easy paddle after each step. A dart on the exact rate scores 10.

![Two Pyramid Darts screens side by side: a light screenshot mid-workout, and a dark exploration with pixel art rings like ripples on water](/images/writing/erg-games/04-pyramid-darts.png)
*Left, Pyramid Darts mid-workout. Right, a first exploration with water and more of the pixel art style I started playing with.*

<!-- Same video pattern as the project pages: inline style for width and corners.
     autoplay + muted + loop plays it like a GIF; playsinline keeps it in the page
     on iPhone; controls lets people pause it, which WCAG asks for on motion over 5 s. -->
<video autoplay muted loop playsinline controls aria-label="Pyramid Darts in landscape, replaying a real row: a dart on the bull, then a miss when the stroke rate jumps to 31" style="width: 100%; border-radius: 8px; margin-top: var(--space-md); margin-bottom: var(--space-xs); display: block;">
  <source src="/images/writing/erg-games/09-pyramid-darts.mp4" type="video/mp4" />
</video>
<em>Pyramid Darts in landscape. A dart on the bull, then a miss when my rate jumps to 31.</em>

**Skipping Stones.** Once I had a game that worked and that I could train with, I could focus on what I love as a designer: the concept and how the game feels. I came up with skipping stones, inspired by the ripples you see on the water when you row. Beyond pace, it rewards power, so I get a real workout. A weak stroke sinks the stone short. It has three levels: Easy, Medium and Hard.

Skipping Stones is the one I play most. I like the water. If I push too hard or come up short, I can see it at a glance in where the stone lands. I don’t have to read a number.

<video autoplay muted loop playsinline controls aria-label="Skipping Stones in landscape with the power bars, replaying a real row: a stone on the bull, then one that falls short when the stroke rate jumps to 31" style="width: 100%; border-radius: 8px; margin-top: var(--space-md); margin-bottom: var(--space-xs); display: block;">
  <source src="/images/writing/erg-games/08-skipping-stones.mp4" type="video/mp4" />
</video>
<em>Skipping Stones, with the power bars. On the bull, then a stone that falls short when my rate jumps to 31.</em>

With the concept set, I designed for distance. I sized the game for portrait and landscape modes on my small phone, so I could read the numbers and the power graph from the seat.

---

## Designing around delayed data

This is the part I am proudest of. First, getting the connection to work at all. Then making the games work inside what the rower can actually send.

I had Claude build me a test tool: a data explorer that shows every number the PM5 sends, live, with the power curve and heart rate. It taught me something I needed to know. The PM5 sends the power curve after each stroke, not while I am pulling.

![The data explorer side by side: on my phone showing a power curve, and on my laptop showing live PM5 numbers and a power curve while testing](/images/writing/erg-games/06-data-explorer.png)
*Left, the data explorer on my phone. Right, on my laptop while testing. The power curve arrives once the stroke is over.*

So the games had to be designed around a number that shows up after the stroke is done. So each game responds to the stroke I just finished. Darts shows its power and its curve next to the stroke before. Skipping Stones uses its power to decide how far the stone flies.

Rhythm needed the same kind of thinking. The game has a metronome with a 3-2-1 count on the way back. In Bluetooth headphones, the sound arrived late. A metronome that lags tells you the wrong moment. Now it leads. With the headphones setting on, it plays 0.2 seconds early.

I found the right timing by rowing with it. My test tools had the app measure how well I answered each cue, at the catch and at the end of the stroke. Over a few workouts, that showed me how much lead to bake in. It began as a developer setting. Once the timing felt right with my AirPods, I kept it as a headphones setting, since different headphones can have different delays. I also rowed workouts at different stroke rates. At the slowest rate, I checked that the cue still comes early enough to push a little harder before the stroke ends.

---

## Pause any time

This brings me back to the problem I started with. Now I can pause any time and pick up right where I left off, even if the page crashes or the rower disconnects.

![The pause menu, with buttons to resume, restart the step or end the workout](/images/writing/erg-games/07-pause-and-resume.png)
*When I pause, I can resume, restart the step or end the workout.*

Testing was tiring, too. At some point I got tired of rowing, so I built a practice mode. It plays back a recorded workout without the rower, so I can make demos and videos and show the app to people for feedback.

---

## What’s next

Before I keep building without feedback, I’m making a [landing page](/rowing-games/) to see how many people want to try it. [Sign up](https://docs.google.com/forms/d/e/1FAIpQLSeDrxfbaVYRNm-O038jh8huMNLeWmB7XNH7ttclp_NcnEmQ2Q/viewform) and you get 15-minute workouts for 15 days.

I think a lot of people only have short windows to work out, like a gap at the gym. I am one of them.

I’m also excited to show it to coaches and people at my gym. I want to learn if trainers would like to upload their own programs, and if the games help the people they train stay engaged. Their feedback will shape the games too.

You can [open the game on your phone](https://marcolobato.github.io/erg-games/) now. On iPhone, download the Bluefy browser first,  since Safari can’t connect to the rower. At home, you can use your laptop too.

I’m collecting feedback. If you know someone who’d like to try it, share it with them. And if you’d pay for new games, tell me in the [sign-up form](https://docs.google.com/forms/d/e/1FAIpQLSeDrxfbaVYRNm-O038jh8huMNLeWmB7XNH7ttclp_NcnEmQ2Q/viewform).
