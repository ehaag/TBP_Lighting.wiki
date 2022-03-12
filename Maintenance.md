# Maintenance
I'm really not sure what sort of abuse this project will endure over the years that follow, so I'm only going to address a few things here. Feel free to reach out via the issue tracker if anything else comes up.



## Bulb Change

LEDs last forever, so hopefully this won't be too frequent of an occurrence.

### 1. Find
Find a spare LED bulb from the white box of stuff. If this makes no sense to you, read the [Contents](https://github.com/ehaag/TBP_Lighting/wiki/Contents) page.

### 2. Remove
It's easiest to keep the lamp shade on, and just to remove the bulb. When you do this, note the orientation of the bulb's wedge base to make your life easier when it's time to insert the new one. For clarity, the bulb is the yellow bit that's visible near the top of this image:

[[https://github.com/ehaag/TBP_Lighting/blob/main/img/Lamp_Side.jpg | width=500px]]

### 3. Replace
If you can't get the new LED back in, you're going to have to remove the lamp shade. The shade itself is held in place by a T15 Torx screw and 1/4" nut. It's usually easier to prevent the nut from spinning using your index finger, and rotating the shade counterclockwise to loosen the screw. From that point just unthread the nut by hand.



## Wall Adapter Replacement

I'm fairly certain that at some point the power supply is going to go missing. The best thing to do is to order another one of the same model (see the bill of materials in the pcb directory of this repo), but that might not be possible. Instead, the key things to match are:

* 12V DC output
* 2.5 x 5.5mm DC barrel plug **CENTER POSITIVE**
* 120V AC input
* US / North American style Edison / NEMA wall plug
* Minimum of 100mA DC current output OR 1.2W DC power output
* Double insulated construction (no ground pin)

If this makes your head spin, don't worry! I have included a picture of the original adapter below. If you still have concerns, find an EE professor to help you select a new wall adapter, or open an issue in the tracker of this repo. Note that the protection board built into the control unit will prevent damage from using the incorrect adapter, but it won't let you power the system.

[[https://github.com/ehaag/TBP_Lighting/blob/main/img/Acc_DCMarkings.jpg | width=500px]]