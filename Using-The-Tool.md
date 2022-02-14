# Using The Tool

Start the program. After it is run you will see one of two windows. One window is the normal welcome window asking what you want to do. The other is a window that warns you that your camera is not plugged in.

Check if your camera is plugged in all the way. If it is and the program is not picking it up then your camera may not be supported. (Currently, the program picks up the first camera that it can find usually the first camera plugged in. If you are using a camera with a laptop this may not work.) Once it is plugged in click restart.

![](http://skinshop.chickengames.ddnsfree.com/DigitalMusic%235892/uploads/Error.png)

If everything works fine you will see the welcome window. Here you will need to input the target angles for both the lower limit and higher limit. This number must be an integer. If you have used the tool before then you can just click \'Use Last Session\' to load in the numbers from the last session. (If this does not work you may need to [reset all data](https://github.com/A-Digital-Person/CAPTTool/wiki/Resetting-Everything!).)

![](http://skinshop.chickengames.ddnsfree.com/DigitalMusic%235892/uploads/Start.png)

## Setting the colors

The easiest way to set the dot tracking colors is to isolate the CTRL frame by disabling the mask on the other color CTRL frames.

![](http://skinshop.chickengames.ddnsfree.com/DigitalMusic%235892/uploads/trackbarsmenu.png)

The mask settings are 0 for off and 1 for on.

The colors are set with HSV colors. The H values are from 0-180 and the S and V values are from 0-255. Each color needs to be different and works best if red is avoided. This may take some time to get the correct colors for each dot.

You can [paste this into persistent.yml](https://a-digital-person.github.io/CAPTTool/persistent.yml) as example colors. Close the program before you do this!

## Other options
The other options menu is used to set things like the limits, blackout background, text color (in rgb), and scales.

![](http://skinshop.chickengames.ddnsfree.com/DigitalMusic%235892/uploads/Other.png)

The limits can be used to quickly change the lower and upper limits if you set them wrong or want to change it. The range is 0-180.

The blackout setting will enable and disable camera input for the mask frame. It will leave the lines and dots for any enabled CTRL colors. This will get disabled whenever you change the mask settings on the CTRL frames. It can be 0 for off and 1 for on.

The text sliders change the color of the on screen text. This can be used if it is hard to read on the background. the color format is in RGB and has a range of 0-255 for each slider.

The dot and line scale sliders are used to change the size of the dots and the lines connecting the dots. The dot range is 0-20 and the line range is 1-20

## Usage

When using the tool, it will play a lower tone for going under the lower limit and a higher tone for going over the higher limit. Text will also show up on screen to show if you are over or under the limit.

The timer shows how long you have run the program. The timer can be reset by pressing the \'R\' key.

## Stopping the program!

When you are done using the program you will need to press the \'Esc\' key to stop and close all windows. This will also save the angle data to the data folder and a log to the logs folder. The angle data file is saved once a second and timestamped.

The next time the program is ran it will use the data from the last session for the colors so you will not need to set all of them unless you change your colors.