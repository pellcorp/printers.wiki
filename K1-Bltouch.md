# Introduction

## Why would you do this?

I grew tired of the quagmire of creality gcode and the heat up, nozzle wipe, cool down, level process using the prtouch every single print, that would take forever.

I wanted my life to be simpler, even if that meant going back to paper levelling again, which with a feeler guage and the Probe Calibrate tool on klipper takes a minute anyway, for each nozzle temp, I currently only to PETG and PLA, so I only have to worry about 2 z-offset, and I can take care of that in a printer profile in orca slicer.

My end goal was as vanilla klipper as I could along with vanilla gcode similiar to my Ender 3 V1 and V3 SE, both of which run vanilla klipper.

## What is the process

The K1 has a cr touch mount point and a port on the nozzle pcb for a touch probe, luckily a bltouch also works a treat.

## The Model

I used this model from printables: https://www.printables.com/model/666186

## What is the process

The basics are documented in the discord, there is a document by Fernando titled instructions_for_connecting_the_bl_2.docx, I used this as the basis of my work

So you can actually do this with the default version of klipper on the k1, but you must root the printer first, this is easiest explained by going to https://github.com/Guilouz/Creality-K1-Series

Once you have root and can login to your printer, the process continues.

First of all you need to grab the bltouch.py file from klipper because creality for some reason deleted it from the k1 klipper but left a bunch of other files they don't use, who knows why.

TODO

## References

- All the information for this mod, I got from the D3Vil Design Discord, which you can get an invite to https://discord.gg/mr5JcCE5, and the mod topic is https://discord.com/channels/1154500511777693819/1181890048933773312


