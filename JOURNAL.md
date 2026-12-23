---
title: "DrawerWheel"
author: "konkair"
description: "An Arduino Leonardo R3 based DIY gaming steering wheel featuring belt driven Force Feedback, built inside a wooden drawer enclosure."
created_at: "2026-09-09"
---

# 2026-12-23: Updating the Github Repository

**Total time spent: 40m**

And probably my last journal...

I also set up and prepared the GitHub repository, rendered the latest versions of the models, and added them to GitHub.

I also re-exported and uploaded the models that were missing or that I had modified.

![image.png](https://cdn.hackclub.com/01a2a45f-f7e8-788f-8ada-2e0d8c8a4679/image.png)

The descriptions and other things are now simpler, since I decided not to use the desk clamp, so I removed its guide.

I also removed the 3MF files because they can cause problems when someone tries to use them if they don't own the same printer as me. And since I removed the desk clamp as well, no special settings are needed anymore.

# 2026-12-23: Final Design Touches

**Total time spent: 1h 40m**

I downloaded the SVG of the Porsche logo and 3D printed it. I also made a few more design touches to the steering wheel, but I didn't record a lapse (I was too lazy). I guess it's okay to count it as 1 hour, 40 minutes of lapse + 1 hour.

In addition to the Porsche logo, I covered the part of the steering wheel with the button openings with transparent film and applied black acrylic paint over it. This way, the button holes are no longer visible. I also attached and painted the "Drawer Wheel V1" text:

It looked like this before:

![image.png](https://cdn.hackclub.com/01a2a452-3949-7cb9-97a0-fdc3d51191dc/image.png)


and now it looks like this:

![image.png](https://cdn.hackclub.com/01a2a450-3391-7680-8ec6-71ff69fc67ac/image.png)


Also, the first Porsche logo I printed was too big, so I attached it to the airflow cover section of the steering wheel's case. At the same time, I printed and attached the hexagon piece of the airflow cover, and made an cover for the case out of cardboard:

![image.png](https://cdn.hackclub.com/01a2a454-4d3b-7a35-960f-4e1cde22392c/image.png)

With all these changes, the steering wheel currently looks like this:

![image.png](https://cdn.hackclub.com/01a2a455-eda8-701f-a855-920081894ba7/image.png)

# 2026-12-13: Final Assembly & Cooling Fan

**Total time spent: 2h 41m**

In the previous journal, I mentioned that I needed to extend the wires, remember? Well, I extended them by cutting the wires in the middle and soldering an extra piece of wire between the two ends.

![image.png](https://cdn.hackclub.com/01a26f35-3aa6-7f67-9a8c-33ac384f2c92/image.png)

Anddddd, after extending the wires, I was finally able to close the enclosure!

![image.png](https://cdn.hackclub.com/01a26f3b-7216-704d-9840-7b0afbce9b7e/image.png)

As you can see in the photo, I secured the wires with cable ties and stuff. They still look a bit messy, but I think it's not bad anyway.

I also glued a piece of MDF to the back since the fan was going to be installed there. And yes, I installed the fan too:

![image.png](https://cdn.hackclub.com/01a26f3d-44b5-7fe7-a50d-9692cf7dfdc8/image.png)

![image.png](https://cdn.hackclub.com/01a26f3d-82ee-7b56-8d6c-aab797ae2eb0/image.png)

I also glued a piece of cardboard to the top to prevent air from escaping. This thing blows out SO MUCH air, yep because this is an xbox360 fan...

I extended its cable and connected it to the same 12V power supply that the motor is connected to:

![image.png](https://cdn.hackclub.com/01a26f3f-5d24-7405-b7ba-c9122b284c94/image.png)

And here's a final photo showing the whole thing:

![image.png](https://cdn.hackclub.com/01a26f41-87aa-7ef9-a98a-805cb5009323/image.png)

# 2026-12-13: Arduino Enclosure Design & Wiring

**Total time spent: 5h 19m**

I decided to design an enclosure for the Arduino because I'm going to solder the wires directly to it, so the Arduino needs to stay firmly in place inside the enclosure. Also, the Arduino needed to be slightly elevated to make room for the soldered wires underneath it.

First, I looked at some existing models, but I couldn't find anything that looked like what I had in mind.

So, I designed this enclosure:

![image.png](https://cdn.hackclub.com/01a26f15-b1c7-73c5-a017-7e0de837fa6d/image.png)

![image.png](https://cdn.hackclub.com/01a26f16-12f6-707a-b7c0-89b8639ef332/image.png)

The Arduino's screw holes will fit onto these plastic circles, keeping the Arduino securely in place.

The rectangular opening on the side of the enclosure is where the soldered wires will come out.

Of course, for some reason, I rushed things and sent some parts to the 3D printer too early, before the model was completely finished. So, the enclosure I printed wasn't based entirely on the final version. The upper part was based on the final model, while the lower part was still based on the older version. For example:

![image.png](https://cdn.hackclub.com/01a26f1a-b0ed-7abb-a92b-47c085b38d48/image.png)

What you see here is a micro USB cable opening that I made using a soldering iron. Normally, I designed it like this in the model:

![image.png](https://cdn.hackclub.com/01a26f1b-5151-7092-8c83-c829dafd7370/image.png)

The opening consists of two separate parts, and when they are assembled, they form a single hole. However, since I had printed the lower part before modeling this opening, it didn't have the hole. The upper part did have it, though, so I had to make the opening in the lower part myself using a soldering iron.

Anyway, after designing the enclosure, I started soldering the wires to the Arduino.

I HATE SOLDERING. Trying to do it with both insufficient tools and my lack of skill results in an absolute disaster...

I also used a perfboard for the shared GND and VCC lines:

![image.png](https://cdn.hackclub.com/01a26f21-8eaf-7190-a2c3-1a73c4515f3e/image.png)

![image.png](https://cdn.hackclub.com/01a26f20-542a-722b-9784-a5ceb8a2d48d/image.png)

Yes, it's terrible workmanship, but does it work? It does :D

After finishing the soldering, I tested everything, and it worked perfectly. However, thanks to my AMAZING workmanship, I couldn't fit the Arduino into its enclosure. The wires were too short and were getting in each other's way, preventing the enclosure from closing (they weren't long enough to reach the openings I made for them). So, I need to extend a few wires...

And here's my amazing workmanship:

![image.png](https://cdn.hackclub.com/01a26f23-9b26-7d01-a1c7-baf0faa74716/image.png)

I also secured the enclosure in place using hot glue.

By the way, before soldering the wires, I had tested everything with jumper wires again. During that test, I thought I had fried this encoder too. I was about to lose my mind. But it turned out that I had simply made the connections incorrectly. And when I tried reconnecting everything to check whether it was fried, I somehow managed to make the connections incorrectly AGAIN... probably my head is too busy

# 2026-12-10: Encoder Replacement & Paddle Shift Wiring

**Total time spent: 3h 5m**

So guess what, after the last video where I tested the steering wheel (in the second previous journal), I accidentally short-circuited the encoder and fried it......

Remember how the force feedback looked weak in ETS2? I thought I'd download another game and test it there. After downloading it, while trying to connect the steering wheel to my computer, the exposed encoder wires I had left uninsulated touched each other: GND and VCC... There was no problem with the Arduino or anything else, I tested them, but the encoder wasn't working anymore.

So, I ordered a new encoder and installed it in its place:
![image.png](https://cdn.hackclub.com/01a260a3-0847-7126-98a8-73948324fbbf/image.png)

Before installing it, I wanted to shorten the screw I used to secure the encoder bracket to the frame, because the screws were too long and were scratching/crushing the encoder's outer casing. For example, the casing of the encoder I short-circuited was damaged like this:

![image.png](https://cdn.hackclub.com/01a26099-f7cc-78eb-a00a-04a7dda7c7e6/image.png)

However, I couldn't find any other screws that were shorter than this one but still long enough to secure the encoder bracket. So, I used 3 washers with each screw to effectively shorten the amount of screw sticking out. And it worked!

After that, I applied the same steps I had used on the previous encoder to this one: soldering two 4.7K resistors between the A, B, and VCC lines.

But this time, I insulated everything really well to prevent another short circuit:

![image.png](https://cdn.hackclub.com/01a2609c-a9ea-7403-90bf-6b4ffa80b190/image.png)

After that, I soldered the wires for the paddle shifter buttons and secured the buttons in their places inside the paddle shifters using hot glue.

Normally, I had designed screw holes for them, but I forgot to account for the metal soldering terminals on the back of the buttons when modeling those holes. Because of that, the screw holes on the buttons didn't line up with the holes I designed. But it wasn't a big problem since hot glue holds them pretty firmly anyway.

Finally, I connected the encoder and buttons to the Arduino and tested everything. Both the buttons and the encoder work perfectly!

However, there's just one problem: I made the paddle shifter button wires a little too short. As I turn the steering wheel, the wires get tangled and aren't long enough to move freely. So, I'll solder some extra wires onto their ends to extend them.

# 2026-12-10: Paddle Shift Assembly

**Total time spent: 43m**

I printed the Paddle Shift parts and glued the magnets into their slots using super glue. Since one of the magnet slots had an overhang, it didn't come out perfectly round, so I used a soldering iron to make it perfectly round.

After that, I screwed the parts together, and the feeling of the paddle shifters turned out really nice!

(Lapse 2 test video)

![image.png](https://cdn.hackclub.com/01a26093-7a0c-79d0-9669-643ca61002dc/image.png)

There is no button for now

# 2026-12-10: Pulley Reprint & Successful Test

**Total time spent: 32m**

I printed the pulley from scratch again, and this time, after inserting the insert nut into its slot in the pulley, I also melted some leftover filament onto its upper side to prevent the insert nut from coming out of its slot upwards:

![image.png](https://cdn.hackclub.com/01a2607b-4c7e-7966-a50c-2c95b94a71fd/image.png)

Then, I tested it again, and it worked perfectly without any problems!

Lapse 2 is the test video:

By the way, since this is just a steering wheel project, I connected an extra keyboard and I'm driving the car by pressing the keys with my foot... I'll make the pedals later :D

Also, the force feedback looks very weak in the video. This is probably related to the game I'm playing, because when I tested it in the software, it was actually quite strong, so there's no problem with that.

# 2026-12-10: Belt Tensioner Improvements & Pulley Issues

**Total time spent: 1h 31m**

As I mentioned in the previous journal, I extended the tiny support section and shortened the belt tensioner quite a bit:

![image.png](https://cdn.hackclub.com/01a26071-b52f-7dc5-b057-aa1f92a9f645/image.png)


Then, I 3D-printed it and secured it in place:

![image.png](https://cdn.hackclub.com/01a26072-f0f7-7bba-a146-bb3fed2de903/image.png)

The only problem with the previous belt tensioner wasn't just that it was flexing. In addition to that, the nut holding the toothless pulley in place was also coming loose. So this time, I used both a nylon lock nut and threadlocker.

After that, I tested everything. There were no problems with the belt tensioner during the test, but this time, the set screw of the 3D-printed pulley wasn't gripping the shaft tightly enough. So, I decided to tighten the set screw further, but as I tightened it harder, the insert nut came out of its slot...

# 2026-12-05: Assembly & Belt Tensioner Adjustments

**Total time spent: 2h 55m**

This time, I secured almost everything in its place. After gluing the motor holder/airflow part in place with hot glue, I also glued the remaining brackets. Normally, one of the brackets was supposed to be screwed in place, but I thought there was no need to bother with that since even the hot glue turned out to be pretty strong.

Then, remember how I mentioned that the belt was too loose? I ordered a shorter belt and it finally arrived, because the previous one was so loose that even the belt tensioner couldn't tighten it enough. I ordered the new belt with a length of 228 mm.

However, the section in the middle of the belt tensioner, where I can adjust the position of the bolt up and down, was too high, so it couldn't tension the belt properly. Because of that, I shortened the upper part and extended that slot further down:

![image.png](https://cdn.hackclub.com/01a246c3-d366-784d-99e6-7f3eed518975/image.png)

But this time, the belt tensioner wasn't strong enough and started flexing. When it flexes, the belt skips teeth. I need to extend that tiny support section at the back of the belt tensioner even further.

# 2026-12-05: Shaft Preparation & Motor Driver Success

**Total time spent: 3h 22m**

To determine the exact positions where the set screws of the pulley and couplers would meet the shaft, I put everything in place and secured the belt tensioner as well, because I needed everything assembled to figure out exactly where the pulley and couplers would sit.

Instead of shortening the long shaft I had, I thought I could simply put the excess part inside the steering wheel. However, with the PCBs inside the steering wheel, the entire shaft couldn't fit inside. So, I removed the PCBs inside the steering wheel. I wasn't going to use them anyway:

![image.png](https://cdn.hackclub.com/01a245ff-9f3d-79ce-997f-0467c5ceb4d2/image.png)

![image.png](https://cdn.hackclub.com/01a245ff-b86b-788f-bcf7-38639a406192/image.png)

After doing that, I put everything back in place and used a pen to mark the shaft through the holes where the set screws of the couplers and pulley would go. Then, I flattened those marked areas using a metal file:

![image.png](https://cdn.hackclub.com/01a2465c-1722-7b5c-b401-220a3cffe4e9/image.png)

After that, I used a soldering iron to fit the insert nuts into their slots in the couplers and pulley:

![image.png](https://cdn.hackclub.com/01a24660-f7c7-75e6-9799-b894da9c49a6/image.png)

It wasn't exactly clean work :D

Then, I wired up the NEW motor driver I bought, and this time I decided not to solder anything, because, well, yes, I had damaged the previous one by soldering... I used jumper wires to make the connections and tested it.

IT WORKS!!

Finally, I secured everything in its place (but still didn't fully tighten everything). However, the belt turned out to be way too loose...

# 2026-12-05: Installing & Aligning the KP000s

**Total time spent: 1h 20m**

While the KP000s were partially secured in their places, I removed the unnecessary piece at the back of the drawer so I could fit the shaft inside the drawer. I was going to remove that piece anyway to allow the fan to draw air more easily:

![image.png](https://cdn.hackclub.com/01a245e9-76e3-7ed4-8c63-7730383e33e9/image.png)

![image.png](https://cdn.hackclub.com/01a245ec-60fc-7857-bd61-e27f9a723e9c/image.png)

After that, I ran into another problem because I drilled the screw holes in the drawer one by one with my inexperienced hands. The KP000s weren't properly aligned with each other, so I widened the screw holes a little to give them more room for adjustment.

Then, I passed the shaft through the KP000s and determined their correct positions. I used a little hot glue to temporarily secure them so they wouldn't move while tightening the nuts.

This turned out to be a bit unnecessary because after removing the shaft, I tightened the nuts of the KP000s. However, this time I tightened them too much, causing the KP000s to sit too firmly against the surface, and the shaft wouldn't fit through them anymore.

So, I decided to tighten the nuts while the shaft was still inside the KP000s and leave them slightly loose. This small amount of looseness allows both KP000s to make slight alignment adjustments according to the shaft's position, preventing them from restricting its movement.

![image.png](https://cdn.hackclub.com/01a245e5-b900-7e93-af34-25140621d1a3/image.png)

# 2026-12-05: Motor Driver Troubleshooting

**Total time spent: 1h 15m**

When it didn't work with the Arduino IDE either, I realized that there was a problem with one of the PWM signals because the motor was only spinning in one direction. Since the pad for the RPWM pin had come off, the signal couldn't get through (probably), so I scraped off the coating on one of the copper traces leading to RPWM and soldered the wire directly to it:

![image.png](https://cdn.hackclub.com/01a245d5-74fc-78cc-ac37-1f222b6bc40d/image.png)

But that didn't work either... I tried soldering it again and again and testing it many times, but I couldn't get it to work. The motor was only receiving signals from LPWM. That's when I realized I needed to order a new motor driver.

Throughout the entire lapse, I'm repeatedly trying to solder the connections again, testing different codes, and trying to get it to work, but I just couldn't do it :c

# 2026-12-04: Encoder Bracket Fix & Motor Driver Wiring

**Total time spent: 1h 15m**

I realized that I had made the screw holes of the encoder bracket in the wrong positions. The encoder coupler needs to fit in the space between the KP000 and the encoder, but when I quickly assembled everything just to get an idea of how it would fit, I noticed that the encoder coupler wouldn't fit in that gap. So, I made new holes a little further back from the existing ones, shortened the encoder coupler, and printed it again:

![image.png](https://cdn.hackclub.com/01a24248-4a21-7a9c-82dd-6e8a48d6a747/image.png)

After that, remember how I mentioned in the previous journal that I wasn't confident about the wire connections I had soldered to the motor driver? Well, I removed the male headers (I always struggle so much when removing these headers) and soldered the wires directly to the pads. However, a few of the pads came off. The wires are still attached, but I'm not sure if they will work...

![image.png](https://cdn.hackclub.com/01a2424c-efa3-7f22-9667-75eaf6ecbd19/image.png)

![image.png](https://cdn.hackclub.com/01a2424d-af93-7c49-b408-04c8436f8e2f/image.png)

Finally, I tested it to see if it was working, but it didn't seem to work very well. I think the problem is related to the software, so I'll test it directly using an Arduino IDE sketch.

# 2026-12-04: MDF Preparation & Wiring

**Total time spent: 2h 50m**

First, I peeled off the coating from a specific surface of one of the MDF pieces I had cut, using a hobby knife:

![image.png](https://cdn.hackclub.com/01a24223-7479-7888-a3ca-1d0389b0495b/image.png)

Because the brackets in my fullbuild model are going to be positioned on those areas of the piece:

![image.png](https://cdn.hackclub.com/01a24223-3e9f-7093-b501-3eb0c6a72f6d/image.png)

Since I'm going to glue a part to both the back and front sides (the fan and the bracket), both surfaces need to be uncoated.

After that, I soldered the wires to the motor and adjusted their lengths. I also tinned the wire ends that will go into the screw terminals of the motor driver so that the wire strands don't break apart.

![image.png](https://cdn.hackclub.com/01a24228-0af0-7901-90fe-b2bed27989fd/image.png)

After this, I tried to make one of the belt tensioner's support parts taller, or rather, reinforce it. I had a specific shape in mind to reinforce the support part, and I tried quite a lot to make it in Autodesk Fusion, but I couldn't manage it. I guess it wasn't really a practical shape in the real world, so I left it as it was.

Then, I placed the Arduino where it was supposed to stay and roughly measured the distance between the motor driver pins and the Arduino pins by eye. I cut the wires accordingly, stripped their ends, and soldered them. The soldering didn't turn out very reliable, though, because I soldered them without removing the male pin headers, and it looks like there might be a short circuit since the wires are very close to each other.

Finally, I made two holes, one for each wire, to connect the external power supply cables to the motor driver:

![image.png](https://cdn.hackclub.com/01a2422e-8714-72ca-9ce8-532d8d527776/image.png)

# 2026-12-04: The Motor/Airflow Part is Done

**Total time spent: 4h 19m**

First, I secured the KP000s with the elevation parts and bolts to adjust the shaft to the middle of the drawer. You know, for that, I first need to secure the KP000s, pass the shaft through them, and then readjust their positions. I do this until 30 seconds in the video.

After 30 seconds, I start taking measurements from my model for the airflow part and cutting the MDF pieces I have. I cut the MDF pieces until 1:30 (it was difficult because I was cutting them with a hobby knife...)

After 1:30, I start trying to make hexagons in the airflow cover part, where the air will come out. Actually, the previous version already had hexagons:

![image.png](https://cdn.hackclub.com/01a22237-ca7b-732a-9cb5-459f6a024395/image.png)

However, since I made some changes to the part, and I had created the hexagons in the previous version using OrcaSlicer, I had to make them again. I first tried doing it in OrcaSlicer, but when it didn't turn out the way I wanted, I installed an add-in for Autodesk Fusion and designed them as a removable part with the help of that add-in:

![image.png](https://cdn.hackclub.com/01a2222f-4729-7a0c-8e98-55327c1b9162/image.png)

This is how it looks. However, I don't need this part for now. I'll probably add it in the final version of the project, and I think I should also make it a little shorter so that the air doesn't escape too far back. I spend time making these hexagons until 2:25.

After 2:25, I start placing the MDF pieces I cut into the 3D-printed airflow cover. Having slots in the airflow cover for the MDF pieces to fit into made my job much easier.

Meanwhile, for the MDF piece where the motor will go, I make a hole the size of the motor and the screw holes. After securing the motor, I manually check if this piece can withstand the motor's power. I think it can :D

And finally, I also glue the 3D-printed brackets with silicone, and the airflow + motor holder part is ready, yippie!

![image.png](https://cdn.hackclub.com/01a2675b-7858-7d96-a885-43260c2a417e/image.png)

# 2026-10-12: MDF Marking, Steering Wheel, and Bracket Improvements

**Total time spent: 52 minute**

First, I marked where I needed to cut the MDF to check whether the actual pieces would match the model once cut. And yep, they do!

![image.png](https://cdn.hackclub.com/01a1319d-1233-723e-99a8-35501a8b8aea/image.png)

After that, I put the screws back into the steering wheel, which I'd previously left sticking out, and looked for a long enough bolt to secure the shaft to the steering wheel using the shaft coupler.

Normally, I was planning to secure the shaft with a set screw after filing a flat D-shaped section into it. However, since that part of the steering wheel is made of plastic, the set screw could wear down the plastic over time.

Instead, I came up with another idea: use the two opposite holes in the shaft coupler to drill a hole all the way through and then insert a bolt through it to secure everything. The problem is that I don't have a bolt long enough for this, so I'll have to look for one at a local hardware store or somewhere.

Finally, I made a few more adjustments to the brackets I'll be using to secure the MDF panels. I widened the bases of the bottom brackets so they'd make better and more stable contact with the floor.




# 2026-10-12: Reattaching the Part

**Total time spent: 25 minute**

In my previous journal entry, I mentioned that I had removed the piece. This time, I glued it in place with hot glue the right way around and checked whether it fit properly. Everything seems to be fine so far.

![image.png](https://cdn.hackclub.com/01a13184-a0f1-78ed-8ddb-4f4a1a1b48ab/image.png)



# 2026-10-11: MDFs, a few improvements and a few issues

**Total time spent: 2 hours 45 minutes**

First, I did some research on how to join the MDF panels that I'm going to cut separately (yep, I asked ChatGPT...).

While I was at it, I also realized that cutting the MDF at an angle, as I'd originally designed it, would be pretty difficult. So I decided to make that part straight instead.

![image.png](https://cdn.hackclub.com/01a12c62-ee2a-7e76-9713-7929c24bee64/image.png)

After that, I ran into a problem with the fan shroud. Remember that screw hole I misaligned earlier? Well, because of that mistake, I couldn't get the fan shroud to fit properly. The second piece that attaches to the fan was sticking out at the bottom because the screw hole wasn't aligned correctly.

So, I deliberately broke off part of that second piece. This allowed me to widen the circular opening, which fixed the problem with the piece sticking out at the bottom.

![image.png](https://cdn.hackclub.com/01a12c6d-0627-7da9-9ab9-3859c7b15ff4/image.png)

But... doing that also messed up the angles of the beveled edges that were designed to grip the wall. To fix this, I used a soldering iron to widen the screw holes in the piece attached to the fan, making them wider towards the bottom. And it worked!

After that, remember how I mentioned at the beginning that I was trying to figure out how to join the MDF panels? Well, besides straightening out that part of the design, I decided to design 3D-printable brackets for each joint.

And I didn't stop at the brackets! I also added slots to the airflow cover (the part where the air from the fan shroud comes out) so that the MDF panels could slide into them. This should make aligning the MDF panels much easier.

![image.png](https://cdn.hackclub.com/01a12c76-3899-7fc3-b630-82def8d9b119/image.png)

Finally, I fitted the second piece onto the fan and sealed the edges with hot glue. But... I later realized that I'd installed it the wrong way around, so I had to remove it.

# 2026-10-02: Soldering and Connecting the Encoder to the Arduino.

**Total time spent: 1 hour**

I recorded the soldering and some of the thinking process at the start, but not the connection and testing.

I soldered some extension cables onto the encoder and connected it to the Arduino:
![image.png](https://cdn.hackclub.com/01a0fe53-a239-7970-a474-0b0d9ec82881/image.png)

While making the connections, I realised that my schematic was incorrect. 
![image.png](https://cdn.hackclub.com/01a0fe56-06da-7373-a624-95d7ff3a8e36/image.png)
In my schematic, phase A was connected to D1 and phase B to D3, so I made the connections accordingly. However, when I plugged the Arduino into the PC, it didn't work. As I moved the encoder, the value only varied between -0.60 and 0°. Then I looked at the original schematic of the firmware/software and found this:
![image.png](https://cdn.hackclub.com/01a0fe59-6937-738b-a198-3a1228912a58/image.png)

Yes, the connections need to be D1 and D2. When I found this out, I fixed the connections. Then it started to work!!

But it's not plug-and-play, so you need to upload the hex file to the Arduino via XLoader(It's very easy). After that, though, it worked perfectly.

test video of the encoder:
https://user-cdn.hackclub-assets.com/01a0fe62-c08c-730c-832a-c9c6fa4be672/2026-09-30-23-22-54-345.mp4

# 2026-10-01: Soldering Resistors and Tinning Wires

**Total time spent: 1 hours**

HEEELloo

I did these things in this one hour:

I soldered the resistors to the optical encoder because it is an NPN open collector type, so they had to be soldered according to the schematic

Schematic:
![image.png](https://cdn.hackclub.com/01a0f83f-200f-7a55-b075-2297bf171d78/image.png)
(In this schematic, the encoder is different because I changed it. I will also change the encoder in the schematic.)

Solder:
![image.png](https://cdn.hackclub.com/01a0f83c-bece-7ad7-bb01-59825effa0cf/image.png)
I've been soldering for years, but I'm still terrible at it..


Another thing I did was tinning the ends of the power cord:
![image.png](https://cdn.hackclub.com/01a0f844-dff2-7264-8e54-22587cde56b9/image.png)

I tinned the wire ends because I am going to connect them to the 12 V, 30 A power supply via screw terminals. Without tinning, tightening and loosening the screws repeatedly would cause the wire strands to break over time, so it needs to be a solid connection.

Aaannd the other things that I made: looking at schematics, looking for resistors and trying to figure out how to solder them blah blah blah.

# 2026-09-22: Drilling Template and Drilling Holes

**Total time spent: 2 hours**

First of all, it’s me again.

I’ve now moved on to the physical build, and as one of the most important first steps, I drilled holes for the screws that will secure the parts.

![image.png](https://cdn.hackclub.com/01a0ca80-ab14-79a0-9e89-86cb495db503/image.png)
![image.png](https://cdn.hackclub.com/01a0ca81-7d18-7c3a-a282-c40f822a1b3a/image.png)

The holes aren't drilled very well, but with the tools I have and my lack of experience, this is the best I can do :d

Since I drilled large circles to countersink the bolt heads, I couldn’t center the small hole where the long parts of the bolts would go, because the drill bit I was using wouldn’t align properly due to the large hole left in the center by the spade bit, so the holes ended up crooked.

But that wasn't actually the first step; the first step was the reinforcement piece I was going to screw under the drawer, and I managed to do that somehow, but I did it wrong...

The problem is:

![image.png](https://cdn.hackclub.com/01a0caa2-64aa-76f2-bbbe-ee4ea8ab1d28/image.png)
![image.png](https://cdn.hackclub.com/01a0caa2-fc31-7254-bd63-116880fcc8dc/image.png)

As you can see, the screw on one side is very close to the end, while on the other side it’s far away, that’s the mistake I made here.

I used the old drilling template on one side and the new one on the other, I have no idea how I did that, but at least this mistake didn’t cause any problems.

This one is new one:
![image.png](https://cdn.hackclub.com/01a0ca95-c1ae-769d-a7ae-1b6090687bd7/image.png)

This one is old one:
![image.png](https://cdn.hackclub.com/01a0ca94-883f-76d2-857e-ddad7272e9a6/image.png)

In short, both drilling template printouts were sitting on my desk, and I used the new one for one part and the old one for the other.

I'm sure it took more than 2 hours (It actually took much longer than two hours because designing the templates took up a lot of my time.), but since there's no lapse, I'm logging it as 2 hours.

There is no lapse because I made it in the garden, but I'll include lapse in future journal entries (probably).

