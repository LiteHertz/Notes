# Raw Photo edits notes

In Davinci, change the default raw colorspace and gamma to have a lot of information to work with (equivalent to setting the first color space because a raw photo does not have one)
Set it to:

|Color Space (gamut)|Gamma|
|-|-|
|S-Gamut3.Cine|SLog3|

As for the rest, it should be included in the power grade and be in a similar order to this :  
**Color correction**: White balance, exposure, recovering highlights and matching shots &rarr; Color space transform to **Rec.709** and **Cineon Film Log** &rarr; Lut (**Rec709 Kodak 2383 D60**) &rarr; Color space transform to **sRGB** and **sRGB (Gamma 2.2)** &rarr; **Color grading**: contrast, saturation etc.
