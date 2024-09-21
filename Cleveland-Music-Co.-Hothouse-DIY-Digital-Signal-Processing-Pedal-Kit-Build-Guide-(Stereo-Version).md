> [!NOTE]
> **THIS IS THE BUILD DOC FOR THE STEREO VERSION OF THE HOTHOUSE.** If you bought the mono version, the build guide can be found [here](https://github.com/clevelandmusicco/HothouseExamples/wiki/Cleveland-Music-Co.-Hothouse-DIY-Digital-Signal-Processing-Pedal-Kit-Build-Guide-(Mono-Version)). If you're not sure what you have, look at the largest PCB in the kit to confirm: the stereo version will read "Stereo" along the right edge of the face.

> [!WARNING]
> Many of the pictures in this guide feature the mono version of the PCBs, and some steps have no pictures at all. Apologies in advance for any confusion! We're working to take more pictures and update the guide as quickly as possible. In the meantime, the picture of the guts of a fully-assembled pedal near the top of this guide is the best source of truth.

![hothouse-front-1k](https://github.com/user-attachments/assets/739efb6c-dfa7-435d-a245-e95e415d3cec)  
*The Cleveland Music Co. Hothouse DIY Digital Signal Processing Pedal Kit*

> [!TIP]
> **IF YOU PURCHASED AN ASSEMBLED HOTHOUSE, YOU CAN SKIP TO [INSTALLING THE DAISY SEED IN AN ASSEMBLED HOTHOUSE](#installing-the-daisy-seed-into-an-assembled-hothouse),** but it's still recommended that you read (or at least skim) through the guide so you understand what has already been done to this point. The pictures of the inside of the pedal are helpful in any case.

**PLEASE READ THIS ENTIRE DOCUMENT BEFORE YOU BEGIN!** This can’t be stressed enough. Seriously. Once you’ve seen all the pictures and you’ve read all the steps, you’ll be far better able to visualize what you’re trying to accomplish as you go along. And, most importantly, you’ll be far less likely to make frustrating mistakes.

This is a living document. Please check back regularly for updates. For suggestions, corrections, etc., please email info@clevelandmusicco.com. 

## Overview
The [Cleveland Music Co. Hothouse](https://clevelandmusicco.com/hothouse-diy-digital-signal-processing-platform-kit/) is a compact pedal kit for the [Electrosmith Daisy Seed DSP](https://electro-smith.com/products/daisy-seed). You can use the Hothouse to easily get your Daisy Seed DSP projects off the breadboard and onto your pedalboard, and / or you can simply compile and flash any of the code in [the companion GitHub repo](https://github.com/clevelandmusicco/HothouseExamples) to your Hothouse.

What you’ll need:

* An Electrosmith Daisy Seed (65MB RAM recommended!)
* Some experience with soldering and basic electronics DIY
* A soldering iron and solder
* Flush cut soft wire cutters ([these are great](https://www.amazon.com/gp/product/B00FZPDG1K/))
* A small flat-blade screwdriver
* A Phillips head screwdriver
* Small needle nose pliers
* 8mm, 10mm, and 14mm deep sockets with wrench or spinner handle ([try these](https://lovemyswitches.com/rocket-sockets-pedal-building-socket-set/))
* Third hand / helping hand tool (optional)
* Blue painter’s tape (optional)

### Review the kit contents

![kit-inventory](https://github.com/user-attachments/assets/4acbe20e-facd-42b7-b917-6c4af9221c8f)

Ensure you have all of the components pictured above:
* 1 – enclosure with backplate and screws
* 1 – Audio and DC I/O PCB
* 1 – Hothouse Main PCB
* 1 – Switching and LED PCB
* 1 – 2” 6-pin ribbon cable
* 1 – 1” 6-pin ribbon cable
* 2 – 20pin 2.54mm pitch female headers
* 2 – red 3mm LEDs
* 1 – DC power jack
* 2 – Neutrik audio jacks with mounting nuts
* 6 – B10K potentiometers with mounting nuts and washers
* 6 – knobs
* 3 – pot covers
* 3 – ON-OFF-ON toggle switches with mounting nuts and washers
* 2 – momentary foot switches with mounting nuts and washers

### Order of operations
As of this writing, we have not done a video of the build process ... but wait ...

> [!IMPORTANT]
> [Floyd Steinberg has!](https://www.youtube.com/watch?v=lpyahWmTahI) This is an awesome video presenting how he built, programmed, and uses the Hothouse.

[![Electrosmith Daisy Seed with Cleveland Music Hothouse DIY pedal/synth tutorial and demo](https://img.youtube.com/vi/lpyahWmTahI/0.jpg)](https://www.youtube.com/watch?v=lpyahWmTahI)

As great as the above video is, there are a few things that differ from the build guide that follows: namely, Floyd assembles the MONO VERSION in the video. You are about to build the STEREO VERSION. So, watch the video, skim the guide, compare the two, and then engage your thinking gland. Just know that following the steps below in the presented order will help you avoid some frustrating pitfalls. So, even if you’re an experienced solder jockey, don’t go all [MacGyver](https://youtu.be/h2KTPmrT8xY?si=MdGozeW8IVImU9Pk); do the following and in the order listed!

For reference, here’s a picture of an assembled Hothouse. As you go through the build, refer back to this image if you’re unsure of what the end product is supposed to look like. In particular, note which side of the PCBs the components go on, and which side gets soldered. It is extremely tricky to de-solder components with more than 2 solder pins, and this build is comprised of almost entirely such components.

![hothouse-stereo-guts](https://github.com/user-attachments/assets/c8018be4-bf6a-4546-8475-5d9b87e67c6f)  
*Gut shot of a finished Hothouse pedal*

## Assemble the main PCB

![top_09_09_2024, 14_59_59](https://github.com/user-attachments/assets/ee4579b8-5a63-4f5b-a885-610c28596cf6)  
*Hothouse Main PCB*

### 1. Solder the 20 pin female headers (x2)

> [!NOTE] 
> A helping hand tool might be useful for this step.

There are 2 long lines of 20 staggered pads running left-to-right on the top half of the PCB. You will be soldering 1 header into each line. The headers should be assembled so the solder joints are on the back of the PCB (the side that reads **#HEYJELLYBEAN**) and the black plastic bits are on the top side with all the components (refer to the pictures).

Solder 1 pin on each header and ensure the positioning is correct before soldering the rest. Adjust as necessary. Now, rinse and repeat 38 more times :)

![headers-installed](https://github.com/user-attachments/assets/7602a83a-aab0-473e-879f-06f71bfd198d)  
*Headers install perpendicular to the PCB face ... NO LEANING!*

> [!IMPORTANT]
> Your Daisy Seed will eventually plug into these headers, so take care to ensure they are parallel and perpendicular to the PCB face as in the above image of an assembled PCB. This is **CRITICAL** for proper alignment of the USB port with the cutout in the enclosure.

> [!TIP]
> Some builders have reported that putting the headers on the pins of their Daisy Seed before soldering them to the PCB makes it easy to keep the headers perpendicular. With this approach, the Daisy Seed is used as a makeshift jig.

### 2. Solder the shorter 6-pin ribbon cable

It might seem strange doing this so soon, but it must be done before soldering in the potentiometers. Otherwise, you won't have access to solder this cable in after the pots are in place. This will be more clear a few steps from now.

Flip the main PCB over to the side that reads **#HEYJELLYBEAN**. Remove the pre-scored insulation from one end of the 1" ribbon cable. From underneath the PCB, insert the wires through the 6 holes at the top of the PCB (just above POT 2) and use the ribbon cable as a kickstand as seen below. The orientation of the red stripe is not important.

![short-6-pin](https://github.com/user-attachments/assets/23657f69-dc26-48ab-b520-0758517b9bc3)  
*Use the ribbon cable like a kickstand*

Use a small bead of solder on each of the bare wires. Reminder: the solder goes on the side that reads **#HEYJELLYBEAN**. Ultimately, this short cable will connect to the I/O & Power daughterboard as seen in this image of a fully-assembled pedal.

![6-pin-assembled](https://github.com/user-attachments/assets/c1843985-a734-4772-8a0a-4e0d8a329538)  
*The short ribbon cable in a fully-assembled Hothouse*

### 3. Mask the enclosure with blue painter’s tape (optional but worth it)

Why blue painter’s tape? Because it is lower tack than the white stuff. The latter can leave behind gunk you don’t want to deal with.

Since the hole layout on the enclosure is symmetrical (making it identical on the front and back), it serves as a handy jig for holding the switches and potentiometers while soldering. Simply mask the face of the pedal to protect it from scratches, splattering flux, etc.

Cover the face of the enclosure with blue painter’s tape making the overlapping seams as thin as possible. Then use an X-Acto knife to cut an “X” into the tape over each hole (except the LED holes). Take care not to cut into the powder coat of the enclosure.

![blue-tape](https://github.com/user-attachments/assets/b13aa47e-a2c1-4712-925a-599adc383e49)  
*The enclosure masked off and ready to be used as a jig*

### 4. Solder the potentiometers (x6)

> [!CAUTION]
> In the following sections, it is stated many times it is **CRITICAL** for the PCB to be soldered level and plumb to the pots and switches. This can't be stressed enough. If the PCB is not plumb and level, you may have difficulty aligning the Daisy Seed's USB port with the enclosure cutout when you assemble the pedal later.
>
> Follow these steps, take your time and be extra meticulous. It will pay off later with a USB port that is perfectly centered in the cutout as in the picture below.
>
> ![centered-usb](https://github.com/user-attachments/assets/5c79f580-4b6f-4367-8428-1e9eb1d92086)  
> *A perfectly-centered USB port. So satisfying.*

Remove the washers and nuts from the potentiometers and set them aside for now.

Use a pair of needle nose pliers to break the small locating tabs off each potentiometer. (Leaving these tabs in place would stop the potentiometers from sitting flush against the enclosure.)

Place the 3 clear plastic pot covers on 3 of the 10K pots. There is a slight cutout in the lip of each pot cover; this cutout should be oriented toward the solder pins so the pot cover slides down as far as possible on the pot body. These pots will be soldered into the _POT4_, _POT5_, and _POT6_ positions on the PCB. The covers keep the pots from shorting on the back of the PCB.

![pot456-pads](https://github.com/user-attachments/assets/8cacf50e-cabe-439f-8e43-5b42a6546e0c)  
*Solder pads for pots 4, 5, and 6*

With the masked enclosure face-up, insert the 3 pots into the corresponding _KNOB 4_, _KNOB 5_, and _KNOB 6_ enclosure holes with the solder pins facing up and oriented toward the bottom of the enclosure (where the foot switch holes are). Place the PCB over the pins so that all 9 pins come through the pads. Solder each pin while keeping the PCB level.

![pots456](https://github.com/user-attachments/assets/8a363f87-74bd-4e3a-a423-55a8e902a012)  
*Orient the pots like this*

> [!WARNING]
> In the picture below, the Daisy Seed headers are not soldered in to the PCB. But if you're following these steps, the headers will already be there. That's a good thing, because if you soldered the pots in first (as in the picture), you would not be able to solder the headers in since you wouldn't have access to the back of the PCB! This picture was made simply to demonstrate how to orient and solder the pots. 

![pots456-pcb](https://github.com/user-attachments/assets/c1044440-6db7-46b9-bfd3-7aeaf9c51d7b)  
*Work the PCB down on to the pins for soldering*

You’ll be using this jig technique for much of the rest of the build.

Now, repeat the process with the remaining 3 pots, but insert them into the _KNOB 1_, _KNOB 2_, and _KNOB 3_ enclosure holes. Position the PCB so the pins come through the _POT1_, _POT2_, and _POT3_ pads. Solder each pin while keeping the PCB level.

![pot123-pads](https://github.com/user-attachments/assets/1fb6c9d6-28b6-4b45-96f1-ee9d95ff5132)  
*Solder pads for pots 1, 2, and 3*

![allpots-pcb](https://github.com/user-attachments/assets/8fd7670a-fd74-40d9-8a5d-7e07c3c3e168)  
*All 18 solder pins coming through the PCB*

### 5. Solder the toggle switches (x3)

Remove all of the washers and nuts from from the toggle switches. Put a nut back on each toggle switch and tighten it all the way to the switch body. The interior lock washer and tabbed finish washer are optional (we usually discard them).
       
Place the 3 switches into the corresponding _SWITCH 1_, _SWITCH 2_, and _SWITCH 3_ enclosure holes with the solder lugs up and oriented vertically. Ensure the writing on the side of the switches is consistent: the ON-OFF-ON writing should be facing the same direction on all 3 switches.

Place the PCB on the switches so all 9 solder lugs come through the corresponding _SW_1_, _SW_2_, and _SW_3_ pads on the PCB.

Be ready to feed a healthy dose of solder as you solder a lug on _SW_1_. Then solder a lug on _SW_2_. Then _SW_3_, and repeat the sequence on different lugs. The idea is to round-robin the operation so you don’t overheat a switch. Repeat until all 9 lugs are soldered.

> [!WARNING]
> If you hold the soldering iron to a lug for more than 2-3 seconds, it’s a good idea to take a break from that switch and wait a moment or two before returning to it. We don’t want to smell melting epoxy!

### 6. Solder the 2” 6-pin ribbon cable
       
Remove the pre-scored insulation from one end of the 2” 6-pin ribbon cable. From the backside of the PCB, insert the pins of the ribbon cable through the 6 solder pads along the bottom edge of the PCB, so the wires protrude out the top of the PCB. The cable is stiff enough to act like a kickstand and hold the PCB up. Solder the 6 wires on the face of the PCB. In the picture below, you can see that the solder is on the top side of the PCB. 

![switching-ribbon-cable](https://github.com/user-attachments/assets/52a1eb1f-a1a4-4d3f-9832-2baa46bbf393)  
*2" 6-pin ribbon cable ready to solder*

Set the assembled main PCB aside and move on to the switching and LED PCB.

## Assemble the switching and LED PCB

![image](https://github.com/user-attachments/assets/7fa015e9-d35f-42b1-9dc5-11d8e7b4b8ff)  
*Hothouse Switching & LED PCB*

### 1. Solder the foot switches (x2)

Remove the washers and nuts from both momentary foot switches. Put a nut back on each foot switch and tighten it until about 3-4mm remain between the nut and switch body. This measurement isn’t critical, but it helps to keep the foot switches from sticking up too high on the face of the pedal. Discard the white nylon washers and set the other hardware aside for later.

Insert the foot switches into the corresponding _FOOTSWITCH 1_ and _FOOTSWITCH 2_ enclosure holes with the solder lugs sticking up and the switches oriented with the curved end facing out and the straight end facing in. (The back of the PCB indicates this orientation, but remember that this is the BACK of the PCB and you will be soldering on the TOP like the image below!)

![footswitch-solder](https://github.com/user-attachments/assets/56075720-b0d6-4943-9521-ea178253f9cf)  
*Solder on this side!*

Place the PCB on the 4 solder lugs with the top side of the PCB up (matching the picture above). There is some available wiggle room to allow for manufacturing tolerances, but it’s best to try to solder the switches as close to one another as possible. This ensures clearance between the switches and the enclosure walls later.

Be ready to feed a lot of solder as you solder each of the 4 lugs.

> [!IMPORTANT]
> **DO NOT solder the LEDs yet!**

## Assemble the audio I/O and DC power PCB

![image](https://github.com/user-attachments/assets/16628157-e360-4f05-b403-bd6495aec96e)  
*Hothouse Audio I/O and DC Power PCB*

### 1. Solder the DC jack (x1)

> [!NOTE]
> A helping hand tool could be useful here.

Place the DC power jack on the BACK of the PCB (there is a footprint on the silkscreen) and solder the pins on the TOP. The side you should be soldering reads “Solder this side”. The jack should protrude from the edge of the PCB.

### 2. Solder the audio jacks (x2)

Insert the audio jack pins through the BACK of the PCB with the female jacks facing the same direction as the DC power jack. All three jacks should be oriented the same direction and slightly protrude from the edge of the PCB.

The audio jacks make a handy table that you can easily rest the PCB On while you solder.
       
![table](https://github.com/user-attachments/assets/eb1f28dc-9771-47d6-8ed0-b7bde0d4fd6f)  
*Using the audio jacks as a table jig*

### 3. Solder the 1” 6-pin ribbon cable

Remove the remaining pre-scored insulation from the 1” 6-pin ribbon cable. Insert the 6 wires through the back of the PCB so the wires protrude from the top. The cable is stiff enough to support the assembled I/O & Power PCB while you solder, but a helping hand tool might also be useful. Solder the 6 wires in place.

## Final assembly

### 1. Solder the Main PCB to the Switching & LED PCB with the ribbon cable.

There are several ways to do this using the enclosure as a jig (be creative), but a helping hand tool might be the easiest. Use the method that is most comfortable for you.

The Main PCB is connected to the Switching & LED PCB by mating the 2” ribbon cable to the corresponding pads. Again, it’s probably best conveyed with a picture.

![hothouse-stereo-guts](https://github.com/user-attachments/assets/c8018be4-bf6a-4546-8475-5d9b87e67c6f)   
*Remember this picture? Here it is again for convenience*
       
### 2. Dry fit the assembly

1. Remove the blue painter’s tape from the enclosure.
2. Now you’re going to load the whole PCB assembly into the enclosure as in the previous picture. This will require you to bend and shape the ribbon cables a little bit; particularly the 2” cables. Gently push the Switching & LED PCB toward the Main PCB until the entire assembly fits into the enclosure.
3. Gently bend the short ribbon cable so the I/O PCB moves toward the 20-pin headers, insert the foot switches, toggle switches, and potentiometers into the back of the enclosure, through the holes and out the face side. Ensure there is a snug fit. You may have to push down on the main PCB a little to further shape the 2” ribbon cables.
4. Test the fit of the I/O PCB by inserting the shafts of the audio jacks through the holes on the top of the enclosure. This is a tight fit, so be patient and take your time.

At this point, everything should fit without force. The only adjustments you might need to make are to the shape of the ribbon cables.

### 3. Final assembly

> [!NOTE]
> The pictures in the following section are outdated and show the old mono version of the Hothouse, which had more ribbon cables. Please ignore these and refer to the LEDs in these images.

1. Remove the dry fitted PCB assembly.
2. Insert the 2 LEDs through the provided pads on the Switching & LED PCB so that the LEDs will feed through from the back of the enclosure. The longer leg goes in the pad marked with a + (this is the anode). To hold the LEDs in place while you do final assembly, splay the legs just slightly; only enough to keep the LEDs from falling out easily.  
![splayed-leds](https://github.com/user-attachments/assets/89638af7-c13d-4134-b534-aa1021e5d9ec)  
*Gently splay the LEDs like this so they don't fall out*
3. Now, holding the PCB assembly with the controls facing you, lower the enclosure over the pots and switches until they all come through. This is easier said than done, so a little wiggling will be required.
4. Once the controls are through the holes, place a washer and nut on each potentiometer and hand tighten.
5. Place a nut (no washer included) on each toggle switch and hand tighten.
6. Place a washer and a nut on each foot switch and hand tighten.
7. Flip the enclosure over and carefully feed the LEDs down and through the LED holes so the bulbs poke through the face. The holes are just the right size and won’t let the LEDs fall through. Solder and trim the leads.

![leds-ready](https://github.com/user-attachments/assets/73ef0a06-1578-479f-997c-f36bcdb58173)  
*The LEDs ready to be pushed down through the holes*

![leds-in](https://github.com/user-attachments/assets/e2f99daf-a105-47da-9468-5879b2eec2f1)  
*The LEDs pushed down through the holes and ready to be soldered and trimmed*

### 4. Hardware dressing

You’re just about done!

1. Use your sockets to tighten all the nuts on the face of the enclosure.
2. Use your small flat head screwdriver to put the knobs on the potentiometers.
3. Insert your Daisy Seed into the headers with pin 1 in the lower left hand position (and the USB connector facing left as in the pictures).
4. Insert the audio jacks through the top holes of the enclosure and secure them with the provided nuts. There is a little bit of tolerance in this operation; use it to position the DC jack so it is roughly centered in the hole drilled for the barrel connector.
5. Put the enclosure backing on with the provided screws and a Phillips head screwdriver.

Congratulations! You’re ready to use your Hothouse.

## Installing the Daisy Seed into an assembled Hothouse

If the Hothouse is already assembled and you want to replace or install the Daisy Seed, the procedure is really simple.

1. Use a Phillips head screwdriver to remove the screws from the enclosure backing and set the backing and screws aside.
2. Insert the Daisy Seed into the headers with pin 1 in the lower left hand position (as seen in the pictures in this guide).
3. Put the enclosure backing on with the provided screws and a Phillips head screwdriver.

## Some usage tips

* It’s highly recommended that you use the [ST LINK V3 MINI Debugger](https://electro-smith.com/products/st-link-v3-mini-debugger) with the Hothouse. This allows you to flash and debug the Daisy Seed while leaving it in the enclosure. The debugger’s flat ribbon cable rests underneath the enclosure (with the back off!) while the Hothouse sits on your work surface. Access to the JTAG header is not obstructed.
* When flashing or debugging with the ST LINK, make sure to supply 9V via the Hothouse’s DC jack. Otherwise, you will see an error similar to this when trying to program or debug the Daisy Seed:  
```console
Info : STLINK V3J13M4 (API v3) VID:PID 0483:3754
Info : Target voltage: 0.003204
Error: target voltage may be too low for reliable debugging
Error: init mode failed (unable to connect to the target)
```
