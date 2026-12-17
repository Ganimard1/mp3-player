---
title: "MP3 player"
github: "https://github.com/Ganimard1/mp3-player"
description: "I've been recently playing my music on youtube music and spotify and there's so many ads, so I wanna download my music and play it independently and offline on this MP3 player"
created_at: "2026-10-03"
total_time: "31h 42m"
---

# October 7, 2026: Got all the footprints and symbols off of the internet
<!-- fabricate:entry 173 -->

Got all the footprints and symbols off of websites like snapEDA and github, execpt for the tp4056 charger module and a rechargeable battery. I shall add those later. Also wired up all the buttons toghether.

![](https://fabricate.hackclub-assets.com/922d1fa24e155fcfd0087f876e50e56da6b667574e0f2875b3833ee78f2e6447/image.png)

**Total time spent: 1h 30m**

# October 10, 2026: Added charger module symbol+footprint
<!-- fabricate:entry 319 -->

I could not find a symbol for the charger module for my battery so I had to make a symbol myself for the charger module. This was my first symbol ever, so that was pretty fun. Still haven't found the footprint or symbol for the battery itself.

![](https://fabricate.hackclub-assets.com/25a89bb9de09cd44f001dfd957e7345eb79b584188788c8182418b4434256e2d/image-png/image.png)

**Total time spent: 1h 54m**

# October 15, 2026: created button symbol and footprint
<!-- fabricate:entry 465 -->

Added the battery symbol and finished it's footprint. Added the charger module and made some progress with the wiring and added tactile button symbol+footprint which is custom made by me.

![](https://fabricate.hackclub-assets.com/87e902188fc14f12bdd848faf4c90f005dae245bdb248574419f772bb736d25b/image-png/image.png)

**Total time spent: 1h 42m**

# November 14, 2026: Complete overhaul of the component choices
<!-- fabricate:entry 2956 -->

Turns out my specific spec of the esp32 which I chose would require a bunch more parts to be added to the BOM for bluetooth connectivity to work, so I had to pick another spec of the es32 for bluetooth to work without any aditional hickups. This obviously meant that the routing had to be done all over again so the screenshot shows incomplete and frankly grossly disorganised routing.
![](https://fabricate.hackclub-assets.com/acc0450e61d8ac14f31b77abad45963dc2399a30fa6493fa47eaf8b532ca741a/image-png/image.png)

**Total time spent: 2h 12m**

# November 14, 2026 (entry 2): Schematic wiring
<!-- fabricate:entry 2963 -->

Made some progress with the schematic wiring. Replaced all global symbols for things like gnd and power with power flags so as to play nice with Kicad's ERC.

![](https://fabricate.hackclub-assets.com/ebd1094cb19225341b3e915770567402a465b306cd25536da22c7f587bbbafb9/image-png/image.png)

**Total time spent: 1h 30m**

# November 16, 2026: Finished schematic
<!-- fabricate:entry 3123 -->

I have finished wiring up the schematic. ERC returns scot free. Had to switch out the charger module footprint for a better one I found on github. Will shortly begin routing.

![](https://fabricate.hackclub-assets.com/e7c3cc2a1d3b913385aed6fb376eefbf8e78dadc7a47a4ab3a2611e46f0e0d7c/image-png/image.png)

**Total time spent: 1h 12m**

# November 26, 2026: Removed custom PCB
<!-- fabricate:entry 3933 -->

I have decided to not do a custom PCB and instead solder the whole thing toghether with wires on a bit of perfboard. This is for  principle reasons:
- I need modules for all my components rather than the standalone chip, and I can't find reliable footprints and symbols for the modules online.
- The whole thing will go inside a case anyway so no need for a custom PCB.

Now, I've just to design the enclosure for the whole thing, make firmware and update my github repo accordingly.

![](https://fabricate.hackclub-assets.com/7bc3947e5e41eb5fa52411e6f3c6f77888ea1c22910d8abbd51ca7ce9cb7968b/image-png/image.png)

**Total time spent: 5h 12m**

# December 4, 2026: Started case design
<!-- fabricate:entry 4608 -->

Started the preliminary case design. The depth is not quite correct and there are no cutouts for the I/O and there isn't a top plate. Still need to add those along with some polishing such as chamfering the edges. Then it'll be only the software left.

![](https://fabricate.hackclub-assets.com/0b236fc07f16b5ae8417ef39c32220cbebb6a43a0b24a44e8514019b98e4a8ad/image-png/image.png)

**Total time spent: 3h**

# December 13, 2026: Finished case design
<!-- fabricate:entry 6124 -->

I'm done with case design. It looks a bit odd because the hole for the headphone jack leaves ~1mm of material left which is not sturdy enough to support a bridge between the two covered portions. Onto firmware now

![](https://fabricate.hackclub-assets.com/daa9b53ea7ee25a59d13b6f87f152123015547e2032cdf284d22754061c5a495/image-png/image.png)
![](https://fabricate.hackclub-assets.com/70fcdb8a1a06f9405f669acaab83e4be4b89325dd1e2d3e86792ce0db34623bc/image-png/Screenshot%202026-12-13%20184935.png)
![](https://fabricate.hackclub-assets.com/90e511618626ea7da63accc8fd42d59c2765d18ecec29ec7eb65da642e8d5d1f/image-png/Screenshot%202026-12-13%20184943.png)

**Total time spent: 6h 18m**

# December 15, 2026: Completed firmware design
<!-- fabricate:entry 6353 -->

I locked in and completed the firmware. It probably won't work but shipping takes soo long I probably won't be able to get this completely finished with the scraps and everything. DISCLAIMER: AI was used to proofread and check my code.

![](https://fabricate.hackclub-assets.com/223549b98766f761ec3b47ac4c9efea774de0020215b19c7f52a668d8dab4c42/image-png/image.png)

**Total time spent: 7h 12m**

