# Exlink Multifunction Debugger | PCB Build & Bring-Up

Exlink is a pocket-sized tool for debugging embedded projects. It combines a serial console, a logic analyzer, and several other bench tools in one device. I thought that was pretty cool: instead of digging around for a separate tool every time a board doesn't behave the way I expect, I can keep this little device on my desk and use it to see what's going on.

## My build

I made a few small PCB tweaks to suit my build, then assembled the board and got it running. This was a replication project: my work was customizing, assembling, and bringing up the board, not designing the original circuit or firmware.

What I like most is that it isn't something I'll just build once and put away. In future experiments, I can use it to check whether a microcontroller is sending anything over serial or whether a signal is changing when I expect it to. That's the kind of tool I'd actually reach for at my bench.

## Credit

The original hardware and firmware are by [Expert电子实验室 (physicsexpert)](https://github.com/physicsexpert/Exlink_Tool). I really like how thoughtfully the design puts several tools I'd normally reach for separately into one small device. That's what made me want to build one in the first place.

See the [original project and licensing terms](https://oshwhub.com/expert/gai-jin-xin-exlink-duo-gong-neng-diao-shi-qi-fen-li-die-ban). This write-up does not redistribute the original PCB files, firmware, or images.

## Photos from the original project

These two photos show the upstream Exlink hardware, not my own build. They are linked rather than re-uploaded.

- [Assembled device](https://github.com/physicsexpert/Exlink_Tool/blob/main/picture/IMG20241010232657.jpg)
- [Internal board assembly](https://github.com/physicsexpert/Exlink_Tool/blob/main/picture/IMG_20241017_233955.jpg)

For my version, see [what I changed on the silkscreen](SILKSCREEN.md).
