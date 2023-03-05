Folgertech-prusa-i3

Workflow. Download an stl file from thingiverse or somewhere else. Use Ultimaker cura to take stl file, add in start and end gcode commands, and then "slice" to create final gcode. Import gcode into octoprint which is connected to the 3d printer. The 3d printer then reads the gcode and prints the object

## Ultimaker Cura

The slicer to create gcode from stl files

## Octoprint 

Provides a snappy web interface for controlling consumer grade 3d printers

Website:  https://octoprint.org/

Docs: https://docs.octoprint.org/en/master/ 


Seems like a good place to start -> https://www.google.com/search?client=firefox-b-1-d&sxsrf=ALeKk01Aqb23tx17kNtcwj78B9_Llrzhag:1613019062517&q=set+up+a+printer+profile+for+folgertech+prusa+i3+3d+printer&spell=1&sa=X&ved=2ahUKEwj8yvKhhOHuAhXHZs0KHVu7CJYQBSgAegQIBxAw&biw=943&bih=908

Figure out how to use octoprint and then maybe gcode...

## Notes from Sebastian

This is the start g-code

```
; Ender 3 Custom Start G-code
M140 S{material_bed_temperature_layer_0} ; Set Heat Bed temperature
M190 S{material_bed_temperature_layer_0} ; Wait for Heat Bed temperature
M104 S160; start warming extruder to 160
G28 ; Home all axes
G29 ; Auto bed-level (BL-Touch)
G92 E0 ; Reset Extruder
M117 Getting the extruder up to temp!
M104 S{material_print_temperature_layer_0} ; Set Extruder temperature
M109 S{material_print_temperature_layer_0} ; Wait for Extruder temperature
; purge line
G1 Y-3.0 F1000.0 ; go outside print area
G1 X55.0 F2000.0 ; Move the extruder to X=55mm
G1 Z0.3 F1000.0;  Move the extruder to Z=0.3mm
G92 E0.0;  set current extruder position to 0.  Does not extrude.
G1 X240.0 E25.0 F2200.0 ; move the extruder to X=240mm, while extruding 25mm of filament
G1 Y-2.0 F1000.0; move the extruder to Y=-2.0mm
G1 X55.0 E25 F1400.0 ;move to X=55 while extruding 25mm of filament.
G1 Z0.20 F1000.0; move to Z=0.2mm.
G1 X5.0 E4.0 F1000.0; move to X=5mm, while extruding 4mm of filament.G92 E0 ; reset extruder
G1 Z2.0 F3000 ; move z up little to prevent scratching of surface
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish
; End of custom start GCode
```
 
Where it says ;purge line is where I made a mistake, the next couple of lines need to be edited
 
End g-code
```
M104 S0 ;extruder heater off 
 G91 ;relative positioning
 G1 E-1 F300  ;retract the filament a bit before lifting the nozzle, to release some of the pressure
 G1 Z+0.5 E-5 X-20 Y-20 F{speed_travel} ;move Z up a bit and retract filament even more
 G28 X0 Y0 ;move X/Y to min endstops, so the head is out of the way
 M84 ;steppers off
 G90 ;absolute positioning
```
 
thingiverse.com for 3d models
 
Cura or Slic3r for converting stl models into gcode
 
Thingiverse group (but it’s pretty dead :disappointed:) https://www.thingiverse.com/groups/folgertech-prusa-i3/forums/general
 
This is the mod that I did for the threaded rods: http://folgerforum.com/t/lead-screw-upgrade-tutorial/110

The hotend was replaced for an e3dv6 (lite I believe)

I also added the belt tensioner on X axis and can't remember what other mods I've printed for it lol
 
http://folgerforum.com/t/lead-screw-upgrade-tutorial/110

Oh, the BLTouch

and one more forum: 

https://reprap.org/forum/list.php?406

0.4 mm tip

### Learning gcode and Marlin

**gcode** - G-code is the most widely used computer numerical control programming language. It is used mainly in computer-aided manufacturing to control automated machine tools, and has many variants

Marlin is an open source firmware for the RepRap family of replicating rapid prototypers - popularly known as "3D printers". 

Firmare is a specific class of computer software that provides the low level control for a device's specific hardware

Arduino runs a firmware called **Marlin**

### Printing nozzle

Supposedly have the `e3dv6 lite` tip. 0.4 mm nozzle

### Dalton notes

Manual installation: https://octoprint.org/download/#installing-manually

Next steps
- Add pre/post print and attempt a new print
- Make a copy and then back up to new instance
- Make sure I can print