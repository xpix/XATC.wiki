## Describe
The XATC Carousel is the central component for an XATC. This part will screw and unscrew the collet nut and hold the endmill's. To screw or unscrew, we use an "magical move", this is just an arc move.

## Video
[![Full endmill change](https://img.youtube.com/vi/-IGAYd8OnOE/0.jpg)](https://www.youtube.com/watch?v=-IGAYd8OnOE)

## Pictures
![Some Prototypes](https://lh3.googleusercontent.com/1o3ptjsWJQUGR22RlypUTsi2ktSJ3byGEMolx_pXxnDRvq5ogUWD7ulUHWkvxa8qtrL7SXkMepEVHm6FAdkG-Nc4atV2e4KjoQi_63OzVnHIrBEG3auFcek6qWjRMISj2B0mC8zGKARV_CO9TWj1cgftHU3S-RYYG8eXTFCoWAibuJXKpvtrGFgDI2wiABH6ZeNlKR8gdXP0iiSJJ2S1WEN9H-P24lO7uYtcODubpMjg4pTMn2kHSBgDORnhClFat18EpGuPN1CmYPjnEeFyJQeLXF4_71D36fJEcHkoV5Z98DN8-c-bcRmzEkuGIGhiW4Nvf2BXdAl_UAednUdQInyDS0-16FGcRo1hLOaDgdUw7gpae3Cg1XGA0iqsBDpJtCpBgRKbKwYqqZ_jlbN47F2dG9JSNoJgZfVEsx1UCNtnjooV4_8wdeGnC4Z1rlDlslAlmLjEOtJfmdVt_zyX549jAqNXSt_QtGJkP_v0FSyuQ6jdl_UEBQrzuwA-pxuAi9mPJz3kfzGWTvOlsHPAw-yLx_QL6fWodn9PS0PfEKzL_435sELOwHA2TrFZ3quWN--lLO_B2Kz64QnVmxm2E-ipPH1WjLUVL6LIuR8JFwedQJMgCgxCqxsEzI5EaUlIukZlrItAyH0dtdRgKnbtep-__dQ1wsxoS9_MljLXnHE=w1171-h878-no)


## BOM (Bill of Materials)
* 1x [Arduino + ServoStepper Shield 2.0](http://www.ebay.de/itm/281353510160)
* 1x [Servo TowerPro SG90 9G Mini](http://www.ebay.de/itm/301911553534)
* 1x [linear bearing](http://picclick.de/Eine-mini-Linearf%C3%BChrung-mit-einer-L%C3%A4nge-100-mm-272479035105.html)
* 2x M10 threaded rod ~ 100mm
* 4x small 4 corners Nut M10
* some small screws M2.5 x 25 for linear bearing

## Software
* [Arduino Sketch to rotate servo to lock or unlock spindle](https://create.arduino.cc/editor/xpix/184c2dd7-aec1-40ef-8518-096d754b3f2c/preview)

## CAD Draft / Model
* Draft: http://a360.co/2hvjX1N
* Material: [HPL 6mm](https://kunststoffplattenonline.de/hpl-platten-6mm/)  

## Build instructions
1. Mill this part, you can use the cam Moves in the fusion model.
2. screw the servo on the platform
3. screw linear bearing on platform
4. screw wrench on bearing, i used a POM piece and drill holes in wrench and holder
5. use servo horn to hold wagon of linear bearing in position
6. grind 2 of the nut's close to the hole
7. use 2 threaded rods and install platform on cnc3040

