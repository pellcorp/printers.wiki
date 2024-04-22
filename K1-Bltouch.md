# Introduction

## What is this about?

The K1 has a cr touch mount point and a port on the nozzle pcb for a touch probe, luckily with a 3d print, a bltouch also works, and you can use a touch probe a bltouch instead of prtouch.

The prtouch uses the nozzle for levelling and order to do accurate levelling, you need to heat the nozzle up, wipe the nozzle, then cool it down so it does not ooze and then do the levelling.

## Why would you do this?

The startup process which requires heating up, wiping, cooling, levelling takes a long time, and I suspect the cooler nozzle might actually lead to some discrepancies in the levelling data too.   The prtouch code in the creality klipper fork is a binary blob, its not open source so we can't even modify and tweak it, the binary blob also seems to rely on a specific order of gcode commands too, so trying to modify the custom macros and gcode_macro.cfg files is very frustrating, in the end I grew tired of this quagmire of creality gcode and longed for something easier.

## What hardware do I need?

You need a 3D Print, 2 x M2 x 12mm screws, a bltouch and some bltouch mounting screws, a cr touch cable and some patience.

You can use this model: https://www.printables.com/model/666186, i printed it in ABS, just because i could, im not sure whether its required, but it seems like a good idea to print it in something heat resistant.

## Do I need to root my k1?

You rooting your K1 is a prerequisite and this is easiest explained by going to https://github.com/Guilouz/Creality-K1-Series

## Klipper configuration

This can be done with the default version of klipper on the printer.

There are a bunch of changes you need to make to klipper, including a couple of new python files that need to be copied to the klipper/klippy/extras directory, the klipper/mcu.py needs a change and you need to change the printer.cfg file.

## References

- All the information for this mod, I got from the D3Vil Design Discord, which you can get an invite to https://discord.gg/mr5JcCE5, and the mod topic is https://discord.com/channels/1154500511777693819/1181890048933773312

- The basics are documented in the discord, there is a document by Fernando titled instructions_for_connecting_the_bl_2.docx, I used this as the basis of my work

