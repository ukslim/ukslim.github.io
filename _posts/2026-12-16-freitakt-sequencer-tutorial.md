---
title: "A MVAVE FM-1 FREITAKT sequencer tutorial"
description: "A hands-on tutorial for the FREITAKT sequencer on the M-VAVE FM-1"
image:
  path: /images/freitakt-sequencer-tutorial.jpg
  alt: "A tutorial step showing an illustrated FM-1 panel, with numbered highlights on the SEL, black 1 and SEQ buttons and the PATTERN page on its screen"
---

# A MVAVE FM-1 FREITAKT sequencer tutorial

Claude Code made me a [hands-on tutorial for the FREITAKT sequencer on the M-VAVE FM-1](https://john.hartnup.uk/fm1-freitakt-tutorial/freitakt-sequencer-tutorial.html),
illustrated from the firmware's own screens.

{% include image url="freitakt-sequencer-tutorial.jpg" w="600" link="https://john.hartnup.uk/fm1-freitakt-tutorial/freitakt-sequencer-tutorial.html" caption="A step from the tutorial" %}

The FM-1 is an extremely cute and very cheap (£45) Chinese-made synthesiser not much bigger than 
a mobile phone. As it comes, what it does is slightly underwhelming. It's a digital
computer in a box, and it runs an emulator that simulates an FM synthesiser.

But the reason it's set the synth world alight is that it's really easy to replace
the firmware, and a machine with an audio DSP, USB, a piano-like keyboard, a screen,
several knobs and buttons - well, the only limit is the imagination. Especially when
AI can write the code.

So there are hundreds of alternative firmwares to try, and one of them is Freitakt.

It seemed to me that Freitakt was good stuff, but I found it difficult to get the hang of,
and I found the manual difficult to follow. So I asked Claude Code to make me a beginner's
tutorial, which it did. Because the firmware is open source, it was able to extract knowledge from
the manual, the actual source code, and from general knowledge about the Elektron Model:Cycles which
it's heavily inspired by.

But since it was so successful, I wondered whether it could illustrate the tutorial.
I showed it a photograph of the hardware, and asked it to create a vector graphic that could be
used for illustrations - with switchable lights, a way to highlight buttons and knobs, and so on.

And I asked it to find a way to extract screen images from the firmware source code. Which it did.

One thing I'm finding a lot with recreational vibe coding, is that agents over-deliver. This is
sometimes problematic in professional use, since we're used to getting firm requirements, and deviating
is not expected. But I think we have to get past that somehow.

In this case, for example, the agent overdelivered:

 - by realising that the simulator it was using to extract screenshots, also gave it a way to
   validate the claims it made in the tutorial. Some assumptions were wrong, and this corrected them.
 - by building the image generator to not necessarily show the entire machine. If a step just refers
   to the keyboard, it'll just show the keyboard. It would not have occurred to me to ask for that.

The source is on GitHub at [ukslim/fm1-freitakt-tutorial](https://github.com/ukslim/fm1-freitakt-tutorial).
