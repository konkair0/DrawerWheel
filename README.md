<h1 align="center">Before You Begin</h1>
 
<p align="center">
  Models related to the steering wheel (paddle shift, wheel encoder) are designed for this steering wheel:
  <br><br>
 <img width="449" height="441" alt="621088206-c9d27bfe-b4da-4281-bfc6-63039ef5ae99-Photoroom" src="https://github.com/user-attachments/assets/16e96729-bf80-4541-9500-fc57965cf35f" />
  <img width="200" height="441" alt="image2" src="https://github.com/user-attachments/assets/a815cc70-40b7-4f56-a009-1150a662146c" style="vertical-align: middle; margin: 10px;" />
</p>
<p align="center">
  (You can buy it secondhand; that's what I did.)
   </p>

# Full Build
<img width="1920" height="722" alt="DrawerWheel1" src="https://github.com/user-attachments/assets/3779a894-36a0-4c1e-8adb-b278ba48b422" />


<img width="1920" height="722" alt="Drawer Wheel2" src="https://github.com/user-attachments/assets/54b8ae7c-7eb2-41ab-91a7-5dd91ddd29a0" />

*The orange ones are the parts that will be printed with a 3D printer*

*You can take detailed measurements yourself using the full-build model.*



# Why Im Building This?

I'm building this project because I want a steering wheel, but they're expensive and you can actually make better than the ones on the market for cheaper (I mean, I guess?). and at the same time this project will teach me a lot.
and you might be wondering why I didn't use a 3D printer or buy new materials to make a case;

this drawer is useless. Why wouldn't I use it? (and stronger than 3D printed cases)


*There is nothing special about the other parts, but you need to use the 3MF file that I uploaded to GitHub because the settings for each part are different.*

# Build Guide

You can figure out how to build this project by reviewing the fullbuild model.

The Arduino Leonardo will be sufficient for a project of this power, I'm not using the ESP32-3S or STM32 because the softwares made for these microcontrollers is usually for direct drive, but this project is not direct drive, so it does not require a lot processing power and there is a software for the Arduino Leonardo that is specifically designed for these modules and project purpose: https://github.com/ranenbg/Arduino-FFB-wheel This is the software and the original wiring diagram can be found at that link.

<div align="center">
 <p></p>
