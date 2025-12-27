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

![inventory](https://github.com/user-attachments/assets/68a16fe4-6a6f-40e4-9e7c-ce2b61fb3468)  

Ensure you have all of the components pictured above:
* 1 – Enclosure with backplate and screws
* 1 – Audio and DC I/O PCB
* 1 – Hothouse Main PCB
* 1 – Switching and LED PCB
* 1 – 2” 6-pin ribbon cable
* 1 – 1” 6-pin ribbon cable
* 2 – 20pin 2.54mm pitch female headers
* 2 – Red 3mm LEDs
* 1 – DC power jack
* 2 – Neutrik audio jacks with mounting nuts
* 6 – B10K potentiometers with mounting nuts and washers
* 6 – Knobs
* 3 – Dust seals
* 3 – ON-OFF-ON toggle switches with mounting nuts and washers
* 2 – Momentary foot switches with mounting nuts and washers
* 1 - 100uF 25V Panasonic aluminum electrolytic capacitor

Occasionally, some of the solder pins on the potentiometers get slightly bent during shipping. This is normal. Gently bend the pins back into position before continuing.

> [!IMPORTANT] 
> **If you are providing your own custom enclosure for the Hothouse, a 125B size enclosure is recommended.** You can source your enclosure wherever you like, but the suggested options are:
> 1. Order an enclosure from Tayda and purchase the custom drill services using [this template](https://drill.taydakits.com/box-designs/new?public_key=Q2luT1FRTVZRM3Bab01YbXd3eituUT09Cg==).
> 2. If you'd like to drill your own enclosure, use [this template](https://clevelandmusicco.com/wp-content/uploads/2025/09/hothouse_drill_template.pdf) from the official web site.
>
> If you're using a different size enclosure, it must be larger than a 125B. And good luck to you, hacker! :neckbeard: 

### Order of operations
Following the steps below in the presented order will help you avoid some frustrating pitfalls. So, even if you’re an experienced solder jockey, don’t go all [MacGyver](https://youtu.be/h2KTPmrT8xY?si=MdGozeW8IVImU9Pk); perform the following steps in the order presented!

For reference, here’s a picture of an assembled Hothouse. As you go through the build, refer back to this image if you’re unsure of what the end product is supposed to look like. In particular, note which side of the PCBs the components go on, and which side gets soldered. It is extremely tricky to de-solder components with more than 2 solder pins, and this build is comprised of almost entirely such components.

![gutshot](https://github.com/user-attachments/assets/e5d9006d-0b8b-4fde-9e8d-bef56fe74ef0)  
*Gut shot of a finished Hothouse pedal. Refer back to this image often as you proceed through this guide.*

## Assemble the main PCB

![main_pcb](https://github.com/user-attachments/assets/2f32b322-0944-40bd-b90e-4fff1d01720d)  
*Hothouse Main PCB (no SMD components pictured) - **TOP** on the left, **BOTTOM** on the right*

### 1. Solder the 20 pin female headers (x2)

> [!NOTE] 
> A helping hand tool might be useful for this step.

There are 2 long lines of 20 staggered pads running left-to-right on the top half of the PCB. You will be soldering 1 header into each line. The headers should be assembled so the solder joints are on the back of the PCB and the black plastic bits are on the top side with all the components (refer to the pictures).

Using the minimum amount of solder required, solder the 2 outermost pins on each header and ensure the positioning of the headers is correct. "Correct" means the headers are perpendicular to and flush against the PCB. Adjust and reflow the solder if necessary. Now, rinse and repeat 36 more times 😉 **DO NOT USE MORE SOLDER THAN NEEDED!**
 
![headers](https://github.com/user-attachments/assets/9dda98aa-8173-4d93-9325-9cfa49a56019)  
*Headers install perpendicular to the PCB face ... NO LEANING!*

> [!TIP]
> Some builders have reported that putting the headers on the pins of their Daisy Seed before soldering them to the PCB makes it easy to keep the headers perpendicular. With this approach, the Daisy Seed is used as a makeshift jig.

### 2. Solder the shorter 6-pin ribbon cable (x1)

It might seem strange doing this so soon, but it must be done before soldering in the potentiometers. Otherwise, you won't have access to solder this cable in after the pots are in place. This will be more clear a few steps from now.

Flip the main PCB over to the side that reads **#HEYJELLYBEAN**. Remove the pre-scored insulation from one end of the 1" ribbon cable. From underneath the PCB, insert the wires through the 6 holes at the top of the PCB (just above POT 2) and use the ribbon cable as a kickstand as seen below. The orientation of the red stripe is not important.

![short-cable](https://github.com/user-attachments/assets/f0a19b5c-cf42-41ce-8c92-af6a1d66ae49)  
*Use the ribbon cable like a kickstand*

Use a small bead of solder on each of the bare wires. Reminder: the solder goes on the side that reads **#HEYJELLYBEAN**. Ultimately, this short cable will connect to the I/O & Power daughterboard as seen in the image a fully-assembled pedal at the beginning of this guide.

### 3. Mask the enclosure with blue painter’s tape (optional but worth it)

Why blue painter’s tape? Because it is lower tack than the white stuff. The latter can leave behind gunk you don’t want to deal with.

Since the hole layout on the enclosure is symmetrical (making it identical on the front and back), it serves as a handy jig for holding the switches and potentiometers while soldering. Simply mask the face of the pedal to protect it from scratches, splattering flux, etc. Then use an X-Acto knife to cut an “X” into the tape over each hole (except the LED holes). Take care not to cut into the powder coat of the enclosure.

![enlosure-masked](https://github.com/user-attachments/assets/025e6bab-7128-49df-8a03-099e50489740)  
*The enclosure masked off and ready to be used as a jig*

### 4. Solder the potentiometers (x6) and toggle switches (x3)

> [!WARNING]
> In the following sections, it is stated many times that it is **CRITICAL** for the PCB to be soldered level to the pots, switches, and enclosure face. **If the PCB is not level, you may have difficulty aligning the Daisy Seed's USB port with the enclosure cutout later.**
>
> So, follow these steps, take your time and be extra meticulous. It will pay off later with a USB port that is perfectly centered in the cutout as in the picture below.
>
> ![centered-usb](https://github.com/user-attachments/assets/5c79f580-4b6f-4367-8428-1e9eb1d92086)  
> *A perfectly-centered USB port. So satisfying.*

Prepare the potentiometers by removing the washers and nuts from each pot and set them aside for now. Use a pair of needle nose pliers to snap the small locating tabs off each pot. (Leaving these tabs in place would stop the pots from sitting flush against the enclosure.)

Place the 3 clear plastic dust seals on 3 of the 10K pots. There is a slight cutout in the lip of each seal; this cutout should be oriented toward the solder pins so the pot cover slides down as far as possible over the pot body. The seals keep the pots from shorting on the back of the PCB.

Prepare the toggle switches by removing the washers and nuts from each switch. **Now, put a locking washer back on each toggle switch, followed by a nut. Tighten the nut by hand. This is important for keeping the PCB level while soldering.** Set the other three nuts aside until final assembly. The tabbed finish washer can be discarded.

![toggle-closeup](https://github.com/user-attachments/assets/90bbb44e-52b5-4ed7-903f-b71ef9e50ab3)  
*Place a locking washer and **THEN** a mounting nut on each toggleswitch*

With the masked enclosure face-up, insert the two outer toggle switches, one pot with a dust seal in the _KNOB 5_ hole, and two bare pots into the _KNOB 1_ and _KNOB 3_ holes of the enclosure. Place the components with the solder pins and lugs facing up and oriented toward the bottom of the enclosure as in the picture below. Also, place the 2 toggle switches so that the text on the sides of the switches face the same direction. (We like the "ON OFF ON" text on the left, so the groove on the shaft of each switch points up.)

![first-components](https://github.com/user-attachments/assets/5cf91b4e-3474-45f4-87c0-e56de6722c94)  
*Select pots and switches in the enclosure*

Now carefully lower the main PCB down over the solder pins and lugs as in the following picture. The pot pins should come through the POT3, POT1, and POT5 holes (three pins each). The solder lugs should come through the _SW_3_ and _SW_1_ holes (three lugs each).

![first-components-ready-solder](https://github.com/user-attachments/assets/4a566a6b-a11b-4444-96f8-61c201b7715f)  
*The first pots and switches ready to solder*

This first solder joint is important and the explanation is a little complex, so read it a few times before proceeding.

You are going to solder the middle lug on _SW_3_. While you do this, you need to obsessively do three things:
1. Ensure the PCB is level and parallel to the face of the enclosure,
2. Keep the pots and switches flush and perpendicular to the enclosure face, and ...
3. Gently apply pressure to slide the PCB toward the footswitch end of the enclosure without tipping the pots or switches.

This sounds trickier than it is in practice, so read that last bit again until you're confident.

Now, while performing all three of these things, solder the middle lug of _SW_3_. **Be prepared to feed a lot of solder!**

> [!TIP]
> When soldering toggle switches, if you hold the soldering iron to a lug for more than 2-3 seconds, it’s a good idea to take a break from that switch and wait a moment or two before returning to it. We don’t want to smell melting epoxy!

After soldering the middle lug on _SW_3_, perform the following steps **while still obsessing over the PCB level and position, and keeping the switches and pots flush to the enclosure**:
1. Solder the middle lug of _SW_1_. Recheck for level and position and reflow the solder if needed.
2. Solder the middle pin on _POT5_. Recheck for level and position and reflow the solder if needed.
3. Solder the middle pins on _POT3_ and _POT1_.

At this point you have a stable base for the rest of the switch and pot soldering operations. You have soldered 5 of 27 total pins and lugs. You can proceed to place the remaining pots and switches in any order you like and solder just the middle lug of each. **Be sure to use the 2 remaining pots with dust seals for _POT4_ and _POT6_!**

![first-components-tacked](https://github.com/user-attachments/assets/9a4be08d-61bb-4705-96d1-e8a8de45408c)  
*A level PCB with 1 lug on each component soldered*

Once you have one 1 lug soldered on each component, check one last time that you're happy with the level and position of the PCB. Adjust if needed. Finally, solder the remaining lugs and pins. _**Go slowly and continue to focus on keeping the PCB level and parallel to the enclosure.**_

### 5. Solder 100uF power filtering capacitor (x1)

1. Orient the capacitor on the top of the PCB so the long lead goes through the square solder pad marked "+". The shorter lead is on the side of the capacitor marked "-" and goes through the round solder pad.  
![filter-cap](https://github.com/user-attachments/assets/384fe8b2-5d05-4c31-b28f-9705cfaa5ced)  
*The 100uF capacitor ready to solder*
2. Solder the capacitor in place applying the solder in the back of the PCB (the side that reads **#HEYJELLYBEAN**).  
![filter-cap-btm](https://github.com/user-attachments/assets/914af812-8aaf-4613-9e59-e9c386a89418)  
*Solder the filter cap on the bottom of the PCB*
3. Trim the excess leads.

### 6. Solder the 2” 6-pin ribbon cable (x1)
       
Remove the pre-scored insulation from one end of the 2” 6-pin ribbon cable. From the backside of the PCB, insert the pins of the ribbon cable through the 6 solder pads along the bottom edge of the PCB, so the wires protrude out the top of the PCB. The cable is stiff enough to act like a kickstand and hold the PCB up. Solder the 6 wires on the face of the PCB. In the picture below, you can see that the solder is on the top side of the PCB. 

![io-ribbon-cable-rdy](https://github.com/user-attachments/assets/ba4bf3f5-1334-4ee8-a59c-f04b3b01c276)  
*2" 6-pin ribbon cable ready to solder*

Set the assembled main PCB aside and move on to the switching and LED PCB.

## Assemble the switching and LED PCB
  
![switching-led-pcb](https://github.com/user-attachments/assets/064ea50a-9434-4c55-9ea2-531a5efa6d5f)  
*Hothouse Switching & LED PCB - **TOP** on the left, **BOTTOM** on the right*

### 1. Solder the foot switches (x2)

Remove the washers and nuts from both momentary foot switches. Put a nut back on each foot switch and tighten it until about 3-4mm remain between the nut and switch body. This measurement isn’t critical, but it helps to keep the foot switches from sticking up too high on the face of the pedal later. Set the other washers and nuts aside for final assembly.

Insert the foot switches into the _FOOTSWITCH 1_ and _FOOTSWITCH 2_ enclosure holes with the solder lugs sticking up and the switches oriented with the curved end facing outward. (The back of the PCB indicates this orientation, but remember that this is the BACK of the PCB and you will be soldering on the TOP like the image below!)

![footswitch-solder2](https://github.com/user-attachments/assets/a886227f-9bb2-48a0-94e3-4a3818e506c9)  
*Solder on this side!*

Place the PCB on the 4 solder lugs with the top side of the PCB up (matching the picture above). By design, there is some available wiggle room to allow for manufacturing tolerances, but it’s best to try to solder the switches as close to one another as possible and to keep them straight. This ensures clearance between the switches and the enclosure walls later.

**Be ready to feed a lot of solder as you solder each of the 4 lugs!**

> [!CAUTION]
> **DO NOT solder the LEDs yet!**

## Assemble the audio I/O and DC power PCB

![io-pcb](https://github.com/user-attachments/assets/75de20e4-b00f-4ded-a1c3-9d19b894c558)  
*Hothouse Audio I/O and DC Power PCB - **TOP** on the left, **BOTTOM** on the right*

### 1. Solder the DC jack (x1)

> [!NOTE]
> A helping hand tool could be useful here.

Place the DC power jack on the BACK of the PCB (there is a footprint on the silkscreen) and solder the pins on the TOP. The side you should be soldering reads “Solder this side”. The jack barrel will protrude past the edge of the PCB.

> [!TIP]
> If you don't have a helping hand tool, get creative; we like to use a pair of needle nose pliers.
>
> ![dc-jack-solder](https://github.com/user-attachments/assets/63fdcae4-0981-412c-bf1f-2edc3deddbde)

### 2. Solder the audio jacks (x2)

Insert the audio jack pins through the BACK of the PCB with the openings facing the same direction as the DC power jack opening. All three jacks should be oriented the same direction and slightly protrude past the edge of the PCB.

The audio jacks make a handy table that you can easily rest the PCB on while you solder.
       
![audio-jacks](https://github.com/user-attachments/assets/a6ad2445-19da-4dfb-a64e-f7d4b9309a61)  
*Using the audio jacks as a table jig*

## Final assembly

### 1. Solder the Main PCB to the Switching & LED PCB with the ribbon cable.

There are several ways to accomplish this using the enclosure as a jig (be creative), but below is a picture of how we like to do it. The rigidity of the ribbon cable is enough to hold everything in place like a jig.
 
![final-assembly-1](https://github.com/user-attachments/assets/8b319042-dde1-41b4-a8f6-e7d01493668a)  
*Using the enclosure as a jig while soldering the ribbon cable to the Switching & LED PCB*

Remove the pre-scored insulation from the ribbon cable. Insert the 6 wires through the back of the PCB and position the assembly as in the picture. Solder the 6 wires on the top side of the Switching & LED PCB.

### 2. Solder the Audio I/O & DC Power PCB to the Main PCB

Again, there are several ways you can do this, but here's a picture of how we do it.

![io-ribbon](https://github.com/user-attachments/assets/3c042dba-acf7-4274-8857-5acd61a7ae01)  
*The 1" ribbon cable is stiff enough to hold the assembled PCB up*

Insert the Main and Switching PCB assembly into the enclosure while gently bending the 2" ribbon cable that joins them. Remove the pre-scored insulation from the 1" ribbon cable and rest the Audio I/O & DC Power PCB on top of the 6 wires as in the picture. Now, solder the 2 outer wires, one at a time, while holding the PCB level. Once the 2 outer wires are soldered, you can solder the remaining 4 wires without needing to level the PCB.

![io-ribbon-outer](https://github.com/user-attachments/assets/7652df92-c4e9-4bde-b61a-aa0f50f7987e)  
*The 2 outer wires soldered and holding the PCB level*
       
### 3. Final assembly

1. Remove the painter's tape from the enclosure.
2. Insert the 2 LEDs through the provided pads on the Switching & LED PCB so that the LEDs will feed from the inside of the enclosure and out the LED holes. The longer leg goes in the pad marked with a + (this is the anode). To hold the LEDs in place while you do final assembly, splay the legs just slightly before inserting them; just enough to keep the LEDs from falling out easily.

![leds-splayed](https://github.com/user-attachments/assets/855b2347-6ed1-4729-af1c-f0b9692b0637)  
*Gently splay the LEDs like this so they don't fall out*

3. Gently push the Audio I/O & DC Power PCB toward the Daisy Seed headers, keeping the audio jacks slightly pointed down toward the Main PCB (this will allow clearance for the next step).
4. Now, insert the whole assembly into the enclosure so the pots and switches all come through the face while simultaneously inserting the audio jacks through the holes on the top of the enclosure. This is easier said than done, so a little wiggling will be required. Just be patient and don't apply force.
5. Check the alignment of the Daisy Seed headers with the USB cutout. There is a little bit of tolerance that should allow you to move the Main PCB in the control holes until everything is in alignment.

![aligned-headers](https://github.com/user-attachments/assets/9c6273b9-b226-4c01-8f4a-6aec0a2b3f2c)  
*All this attention to detail was about making sure these headers align perfectly*

6. Holding the Main PCB in position, turn it over and place a nut (no washer needed) on each toggle switch and hand tighten.
7. Place a washer and nut on each potentiometer and hand tighten.
8. Place a washer and a nut on each foot switch and hand tighten.
9. Flip the enclosure over and carefully feed the LEDs down and through the LED holes so the bulbs poke through the face. The holes are just the right size and won’t let the LEDs fall through. Solder and trim the leads.

![leds-ready](https://github.com/user-attachments/assets/eca168fc-1f88-4f77-9e47-335025cc8e78)   
*The LEDs ready to be pushed down through the holes*
  
![leds-inserted](https://github.com/user-attachments/assets/d7d42146-7829-41e4-af8e-5e94a0beacea)  
*The LEDs pushed down through the holes and ready to be soldered and trimmed*

### 4. Hardware dressing

You’re just about done!

1. Use your sockets to tighten all the nuts on the face of the enclosure.
2. Use your small flat head screwdriver to put the knobs on the potentiometers.
3. Secure the audio jacks sticking through the top holes of the enclosure with the provided nuts. There is a little bit of tolerance in this operation; use it to position the DC jack so it is roughly centered in the hole drilled for the barrel connector.
4. Insert your Daisy Seed into the headers with pin 1 in the lower left hand position (and the USB connector facing left toward the rectangle cutout in the enclosure).

> [!TIP]
> The short ribbon cable will bend just slightly during this operation. To control the direction of the bend, use a small tool (screwdriver, needle nose pliers, etc.) to gently bow the ribbon cable away from the Daisy Seed headers.
>
> ![ribbon-cable-bend](https://github.com/user-attachments/assets/fdd2ce38-91e5-4fdc-afc5-34f59920e629)

5. Leave the enclosure backing off while you program the Daisy Seed (at least the first time!). This is because you will either be using a [ST LINK V3 MINI Debugger](https://electro-smith.com/products/st-link-v3-mini-debugger) or a USB cable to flash it. For the mini debugger you'll need access to the JTAG header on the Daisy Seed, while the USB approach requires access to the RESET and BOOT buttons. However, you can [program the hardware controls](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/ResetToBootloader) on the Hothouse to take care of the reset to bootloader operation for you, if you wish.
6. Once you've got the Daisy Seed programmed as you like, put the enclosure backing on with the provided screws and a Phillips head screwdriver.

![done](https://github.com/user-attachments/assets/4b071255-ddb2-4990-b42b-4a821fb9ead4)  
***Congratulations! You’re ready to use your Hothouse.***

## Installing the Daisy Seed into an assembled Hothouse

If the Hothouse is already assembled and you want to replace or install the Daisy Seed, the procedure is really simple.

1. Use a Phillips head screwdriver to remove the screws from the enclosure backing and set the backing and screws aside.
2. Insert the Daisy Seed into the headers with pin 1 in the lower left hand position (USB connector pointed toward the enclosure cutout).
3. Leave the enclosure backing off while you program the Daisy Seed (at least the first time!). This is because you will either be using a [ST LINK V3 MINI Debugger](https://electro-smith.com/products/st-link-v3-mini-debugger) or a USB cable to flash it. For the mini debugger you'll need access to the JTAG header on the Daisy Seed, while the USB approach requires access to the RESET and BOOT buttons. However, you can [program the hardware controls](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/ResetToBootloader) on the Hothouse to take care of the reset to bootloader operation for you, if you wish.
4. Once the Daisy Seed is programmed as you like, put the enclosure backing on with the provided screws and a Phillips head screwdriver.

## About power

> [!CAUTION]
> **The Hothouse requires a 9V center negative power supply!** This is the industry standard for effects pedals, so using a power supply purpose-made for a BOSS-style pedal or pedal board would be fine. There is reverse-polarity protection in the Hothouse, so if you accidentally plug in a center positive supply for a short period of time, your Daisy Seed and the Hothouse itself will probably not be damaged. However, this can't be guaranteed, so please take care when selecting your power supply. It should have this symbol on it (which matches the graphic on the Hothouse enclosure):
>
> ![image](https://github.com/user-attachments/assets/b55e34c8-f1f9-4722-b60f-4d760491c665)

### More about power

* The Hothouse uses operational amplifiers to buffer the audio in and out of the Daisy Seed. These operational amplifiers are powered by the 9V supply. So, the Hothouse cannot produce sound without the 9V supply.
* With a USB cable plugged in but no 9V supply, you might be able to get the LEDs on the Hothouse to light up (depending on what code you have flashed on it). This is because the 5V supplied by USB is sufficient to power the Daisy Seed itself, but you will never hear sound coming from the Hothouse without a 9V supply powering the operational amplifiers.

## What's next?

Now, to get some software running on your Hothouse! Head over to the [10-Minute Quick Start](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start). 
