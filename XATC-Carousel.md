## Describe
The XATC Carousel is the central component for an XATC. This part will screw and unscrew the collet nut and hold the endmill's. To screw or unscrew, we use an "magical move", this is just an arc move.

## Video
[![Full endmill change](https://img.youtube.com/vi/-IGAYd8OnOE/0.jpg)](https://www.youtube.com/watch?v=-IGAYd8OnOE)

## Pictures
![Some Prototypes](https://lh3.googleusercontent.com/1o3ptjsWJQUGR22RlypUTsi2ktSJ3byGEMolx_pXxnDRvq5ogUWD7ulUHWkvxa8qtrL7SXkMepEVHm6FAdkG-Nc4atV2e4KjoQi_63OzVnHIrBEG3auFcek6qWjRMISj2B0mC8zGKARV_CO9TWj1cgftHU3S-RYYG8eXTFCoWAibuJXKpvtrGFgDI2wiABH6ZeNlKR8gdXP0iiSJJ2S1WEN9H-P24lO7uYtcODubpMjg4pTMn2kHSBgDORnhClFat18EpGuPN1CmYPjnEeFyJQeLXF4_71D36fJEcHkoV5Z98DN8-c-bcRmzEkuGIGhiW4Nvf2BXdAl_UAednUdQInyDS0-16FGcRo1hLOaDgdUw7gpae3Cg1XGA0iqsBDpJtCpBgRKbKwYqqZ_jlbN47F2dG9JSNoJgZfVEsx1UCNtnjooV4_8wdeGnC4Z1rlDlslAlmLjEOtJfmdVt_zyX549jAqNXSt_QtGJkP_v0FSyuQ6jdl_UEBQrzuwA-pxuAi9mPJz3kfzGWTvOlsHPAw-yLx_QL6fWodn9PS0PfEKzL_435sELOwHA2TrFZ3quWN--lLO_B2Kz64QnVmxm2E-ipPH1WjLUVL6LIuR8JFwedQJMgCgxCqxsEzI5EaUlIukZlrItAyH0dtdRgKnbtep-__dQ1wsxoS9_MljLXnHE=w400-no)


## BOM (Bill of Materials)
* 1x Milled part of carousel 10mm HPL [Download](http://a360.co/2nmr1Sv)
* 1x 3D printed part of Catchframe [Download](http://a360.co/2nmr1Sv)
* 1x threaded rod M10
* 3x screw nuts M10 (1x self lock)
* 1x Aluminium plate 8mm thick, ~100x60mm
* 2x M5 DIN916 screws and nuts

## Software
* [Rest Service to replace all M6 commands with XATC gcode](http://xpix.eu:8080/xatc/replace/xatcv4/tinyg/M6%20T3/1)
* [Source code for REST Service](https://github.com/xpix/xatc_api)
### usage of Rest Service

to make a fast and lightweight replace of your "M6 TX" (toolchange) commands, i wrote a small perl script. This parse your gcode file local(!) and send and replace the M6 lines with my XATC gCode via server api. 

It managed automatic the tools to get or put. I.e. You used Tool number 3 for last cut and will change to T4, then parse.pl will manage this for you. This means it get the put process for tool number 3 and get process for tool number 4.

Ok, here an complete example to use this script on a linux (Raspberry o.a.):

`curl -s https://raw.githubusercontent.com/xpix/xatc_api/master/parse.pl | perl /dev/stdin t/TestXATC.gcode > xatc.gcode`

You can test this with this Test gcode file:
https://raw.githubusercontent.com/xpix/xatc_api/master/t/TestXATC.gcode

## CAD Draft / Model
* Fusion 360: http://a360.co/2nmr1Sv
* Material: [HPL 10mm](https://kunststoffplattenonline.de/hpl-platten-6mm/)  

## Build instructions
1. Drill and Tap an M10 thread in the center off base plate.

2. screw the alumium base plate to the bed of your CNC machine
3. screw the threaded rod in this base plate
4. screw wrench on bearing, i used a POM piece and drill holes in wrench and holder
5. use servo horn to hold wagon of linear bearing in position
6. grind 2 of the nut's close to the hole
7. use 2 threaded rods and install platform on cnc3040

