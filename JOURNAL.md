---
title: "WinnerTakesItAll"
github: "https://github.com/opilitethesmartdev/winnertakesitall"
description: "Allwinner H618 / 4GB LPDDR4 RAM Compute Module Board\n(trying to salvage my two shorted Orange Pi Zero 2W's 😭)"
created_at: "2026-12-26"
total_time: "6h"
---

# December 27, 2026: First devlog, routing lpddr4 (help 😭)
<!-- fabricate:entry 8035 -->

So, let's see how it began ....
A long, long time ago, on a faraway land, there were 2 Orange PI Zero 2Ws with 4GB RAM.
They were powerful boards, and very expensive (40$ each). 
![](https://fabricate.hackclub-assets.com/ace7bddb247ab5427ebcb7ab7ff139388e91fa23c83ad3331e25cc011d704ac2/image-jpeg/20261227_110501.jpg)
However, they were broken.
Because one 13 year old kid wanted to solder the usb pads .... (yeah ikik)
So for many many years, these boards laid unused in my salvage box. Until, Fabricate appeared (insert sparkle effects). And I realized ... i could make my own board for them for free!
So i took my .... *cold* air rework station (pls give me some proper soldering tools 😭🥀🙏), and took the cpu and the ram off. 
Advantages: i basically have the components, so i can reap most of the scraps.
Disadvantages: uhhh how tf do i do this?
Anyways, here is a closeup of the victims:
![](https://fabricate.hackclub-assets.com/26b41efbb87a105a60ec2c7779df5fbb1e9585ceec53cf606ee14a0ef6868bed/image-jpeg/20261227_110654.jpg)
And what was left of the board after i was done:
![](https://fabricate.hackclub-assets.com/433f734819ca667944204fbd9b8a6c5ee62c8f9bac38d6223f607d15856265e6/image-jpeg/20261227_110525.jpg)
(yes its another board i forgot to prepare photos 😭)
So i opened kicad, started a new project, and hunted for the symbols:
![](https://fabricate.hackclub-assets.com/ec66b9cf49ff5140df43863b8b5d5ce99ba1b45170aeb1b12bdff8a0aa8bca8f/image-png/image.png)
Uhhh ... **and hunted for the symbols**:
![](https://fabricate.hackclub-assets.com/1c3de00d541e0288ba94ee7b2f2a90ffae94c6ab9047e3c6271356efba721def/image-png/image.png)
**huh?** 😭😭
Well it turns out the H618 doesnt exist (yayy 😭🥀)
But the H616 does, so i took that:
![](https://fabricate.hackclub-assets.com/6df2ecb861da21e7345f0c10cb37c9f8b3937766ff233ba1ddecb90f6d059e93/image-png/image.png)
"*But hey, opi, what if the h616 is differnt and doesnt work?*"
Well uh, idk 🤷‍♂️.
The RAM was worse because not even LibraryLoader had it, but i luckily found the LCSC entry and converted the EasyEDA model to kicad:
![](https://fabricate.hackclub-assets.com/b0269645c6d482b26eb3bd3b2c724dd6e2dc5e199b52d843c8e0335da9e7e134/image-png/image.png)
Off we go:
![](https://fabricate.hackclub-assets.com/4c5a0b32243aa8799a632d4e1e6bb7704dfdb7b42848c9084e3a398243435ddb/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4a7acd2591d8181e7980bf42bdb92f969fa07a60cc23b7024754142c8cf202a5/video-mp4/Screen%20Recording%202026-12-27%20131751.mp4)
I also had to modify the symbol because for some reason some of the Chip Select and Clock Enable pins were labeled as NC, (it had me crine for a bit because fym no CS1 and no CKE1 😭😭🥀).
After I figured that out, i started the pin assignments, following the orange pi zero 2w schematics:
![](https://fabricate.hackclub-assets.com/a67e54150eac07b1a943471f7fafee348f4199f05c5aa04011d454bad7654e24/image-png/image.png)
And saw the **abomination** that is their wiring:
![](https://fabricate.hackclub-assets.com/f14a2bdc08433681cd4cbf1c8fac419b8f4c60c03eb6ba1d97dcc3fe8eefe546/image-png/image.png)
I tried to follow it, but genuinely gave me headaches, so i just rewired it like a sane person would:
![](https://fabricate.hackclub-assets.com/56338e5036fdaa5ec73f05b7d283d7a8df34862750d68fdd318913f5f2d517d0/video-mp4/20261227-1219-33.0266757.mp4)
Then went to routing, where i made this:
![](https://fabricate.hackclub-assets.com/34eeb22287d8bcc2e7ca51d0e620d8e5d8cd34568969725804734c8bdcf6546d/image-png/image.png)
I already wired one quadrant and began the second. I decided to make the back layer ground (+ emergency bridges), and the region right under the ram and cpu in in1 layer for vdd_sram (don't ask about v18_sram).
Tbh I might change the namings a bit, to be more *stylish* ✨✨, but yeah, this is my progress 😭

**Total time spent: 6h**
