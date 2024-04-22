# What is this about?

The K1 has a cr touch mount point and a port on the nozzle pcb for a touch probe, luckily with a 3d print, a bltouch also works, and you can use a touch probe a bltouch instead of prtouch.

The prtouch uses the nozzle for levelling and order to do accurate levelling, you need to heat the nozzle up, wipe the nozzle, then cool it down so it does not ooze and then do the levelling.

# Why would you do this?

The startup process which requires heating up, wiping, cooling, levelling takes a long time, and I suspect the cooler nozzle might actually lead to some discrepancies in the levelling data too.   The prtouch code in the creality klipper fork is a binary blob, its not open source so we can't even modify and tweak it, the binary blob also seems to rely on a specific order of gcode commands too, so trying to modify the custom macros and gcode_macro.cfg files is very frustrating, in the end I grew tired of this quagmire of creality gcode and longed for something easier.

# What hardware do I need?

- 1 x Mounting Adapter: https://www.printables.com/model/666186-creality-k1-bltouch-adapter
- 2 x M2 * 12mm screws
- 1 x CR Touch cable or custom-made cable: https://www.amazon.com/dp/B0BKPFY24M
- 1 x bltouch and mounting screws

I printed the model in ABS, according to the instructions on the printables page without supports.   I do not know if ABS is required, but I have a printer setup for abs so it was easy to do.

## Do I need to root my k1?

Rooting your K1 is a prerequisite and this is easiest explained by going to https://github.com/Guilouz/Creality-K1-Series

# Klipper configuration

This can be done with the default version of klipper on the printer.

## Python stuff

### Grab curl with SSL enabled

For whatever reason the k1 has wget and curl which don't always seem to properly support SSL, I don't honestly understand in what cases this works and it does not, but I have just made my life easier and get the guppyscreen curl version which is built with ssl and then you can download all the things without an issue, so run this from your terminal:

```
wget -q --no-check-certificate https://raw.githubusercontent.com/ballaswag/k1-discovery/main/bin/curl -O /tmp/curl
chmod +x /tmp/curl
```

### Downloads

```
/tmp/curl -s -L "https://github.com/Klipper3d/klipper/tree/master/klippy/extras/bltouch.py" -o /usr/share/klipper/klippy/extras/bltouch.py
/tmp/curl -s -L "https://github.com/Klipper3d/klipper/tree/master/klippy/extras/screws_tilt_adjust.py" -o /usr/share/klipper/klippy/extras/screws_tilt_adjust.py
```

### Fix bltouch timeout issue

```
sed -i 's/TRSYNC_TIMEOUT = 0.025/TRSYNC_TIMEOUT = 0.050/g' /usr/share/klipper/klippy/mcu.py
```

After this you need to restart klipper, which you can do with:

```
/etc/init.d/S55klipper_service stop
/etc/init.d/S55klipper_service start
```

## printer.cfg changes

We need to make some changes to your printer.cfg, which you can do from mainsail or fluidd

### Remove sections

You need to comment out or delete the **[prtouch_v2]** and **[bedmesh]** sections, I would just comment them out (put a # in front of each line)

### Add sections

Add **[bltouch]**:

```
[bltouch]
sensor_pin: ^nozzle_mcu: PA9
control_pin: nozzle_mcu: PA8
pin_move_time: 0.500
x_offset: 0.0
y_offset: 25.25
z_offset: 1.925
speed: 5
lift_speed: 5
samples:3
probe_with_touch_mode: true
samples_result: average
stow_on_each_sample: false
samples_tolerance: 0.01
samples_tolerance_retries: 5
sample_retract_dist: 3
```

Add **[bedmesh]**:

```
[bed_mesh]
speed: 500
horizontal_move_z: 8
mesh_min: 5,30
mesh_max: 210,209
probe_count: 12,12
algorithm: bicubic
bicubic_tension: 0.1
```

### Modify sections

In the **[stepper_z]**, you need to replace the **endstop_pin: tmc2209_stepper_z:virtual_endstop** with **endstop_pin: probe:z_virtual_endstop** and disable the position_endstop, so it should look like this:

```
[stepper_z]
step_pin: PB6
dir_pin: !PB5
enable_pin: !PC3
microsteps: 16
rotation_distance:8
gear_ratio: 64:20
#endstop_pin: tmc2209_stepper_z:virtual_endstop# PA15   #probe:z_virtual_endstop
endstop_pin: probe:z_virtual_endstop
#position_endstop: 0
position_max: 255
position_min: -5
```

## gcode_macro.cfg changes

The **variable_z_safe_g28** variable needs to be changed in the **PRINTER_PARAM** gcode section

From: `variable_z_safe_g28: 8.0` to `variable_z_safe_g28: 10.0`

Comment out the **CX_NOZZLE_CLEAR** in the **START_PRINT** gcode macro.

## Guilouz Helper Script changes

You need to disable the **[prtouch_v2_fan]** section

Restart klipper from fluidd or mainsail for all these changes

# What's next

You need to do z offset, use the Calibrate Probe tool from Fluidd or Mainsail for this and make sure it gets saved to the bottom of the printer.cfg file.

# References

- All the information for this mod, I got from the D3Vil Design Discord, which you can get an invite to https://discord.gg/mr5JcCE5, and the mod topic is https://discord.com/channels/1154500511777693819/1181890048933773312

- On the D3vil Design discord, there is a document by Fernando titled instructions_for_connecting_the_bl_2.docx

- https://www.youtube.com/watch?v=x8IswCfezDc
