# General Info about LEDs, Power, etc

## Connecting and controlling LED Strips for fun and profit:
       
Most LED strips (WS2811, WS2802b) come with male and female 3-pin jst connectors on either side. It would therefore be very convenient to make some converters that convert 3-pin jst to usb, for purposes of transferring 5V power. On the data side, we need controllers that can utilize a 3-pin JST connector to receive 5V power and GND and also transmit data. Note that it is possible to do all of this from just the Data In side of a strip (though robustness to power surges might become a problem for longer strands) by either running all power through the microcontroller's 5v regulator (for microcontrollers that aren't fully 3.3V, that is) or by splitting power to run into VIN on the microcontroller and the VIN on the LED strip separately. In the former case, we could then shrink wrap the entire microcontroller and let the female usb port be used both for powering (via external usb power bank) and for reprogramming. If the power rail is split, then we could not be able to run power into the usb port used for (re)programming the device since this is directly connected to VIN, so we'd need to do one of the following:
1) have two usb ports available (one for power and one for programming)
2) have one usb port available for power only (and lose the ability to reprogram)
3) choose a microcontroller that can be reflashed/reprogrammed via wifi (ESP chipset) so that a hardware programming port is unneeded

For interactivity, it might be nice to either include a button or a way to control them with an IR remote if different modes are desired

Note that if the controller includes a lithium battery and charging circuit, the external USB power banks could then be "hot swapped" without losing light-- I'm not sure if this would ever be useful, but it's worth pointing out
    
## Portable power

The original arduino can be powered via a wide range of voltage inputs (I believe something like 5-24V)-- this makes it very useful to use when powering directly from 12V SLA batteries

Many other microcontrollers nowadays come with jst connectors and lithium charging circuitry for easy lithium polymer or lithium ion power and charging (via usb)-- I love this as a portable power solution because the power supplied by usb power banks is notoriously spotty. The problem is that portable usb power banks are designed to charge devices (like phones), not power them. Therefore, they auto-shutoff during times where the current draw is too low-- in times of too low current draw, the power bank thinks the device is fully charged and shut itself off to prevent overcharging the device. Thus, if a microcontroller goes into a low-power state, the power bank may disrupt the power enough the entire circuit resets or stays powered off. If a lithium charging circuit is in place, however, this gives us a buffer of sorts to deal with brown outs from the usb charging bank-- creating an uninterruptible power supply effectively. 

For raspberry pi (zeros), I experimented with 
1) a jst/lithium shim connected directly to the GPIO pins 
2) a hat that sits on top of the pi and houses a lithium (AA-sized) battery
3) a board that houses a 18650 lithium battery (laptop cell) and outputs 5v as well as 3.3v

No. 1 is the smallest add-on for battery-powering the rpi, but provides no means for charging (check this to make sure)

No. 2 is the cutest, also very small, though the AA-sized lithium batteries top out at 750mAh
        
No. 3 is beefier and bigger and allow for incredibly high amperages (great for mobile LED power), but uses the usb power port, so the form factor is a bit bulkier than #1 and #2. 
            
## Mishaps

I lost board definitions for the esp8266 when booting arduino ide and no way to get them back without internet. Luckily, my dad had the definitions on his windows laptop, but since the files were not cross-platform, I never was able to reflash the talisman on my linux laptop 

A whole bunch of 12V SLA batteries did not show up at Hagey's and so we didn't have enough batteries for kitchen, hugbot, charging station, and ambient lighting-- this made it difficult to keep talisman charged, hugbot powered, etc. Ideally, for 24/7 uptime, we want each battery to be "doubled" so that one set is always trickle charging (or solar charging) and one set is always running our lights and electronics.

kitchen lighting came undone at a terminal connector and no one noticed resulting in non-working lights for most of the burn

I spent way too much time looking for the right cables, connectors, and boards. Next year, we need to be much more organized with respect to our inventory-- there were numerous hours of lost time here
    
In general, unless an extreme circumstance calls for this, there should be a "feature freeze" a week before coming to the playa. Debugging new features/ideas on-playa is a recipe for headaches. 
    
