Broken Mirror effect: Vertical: https://i.ytimg.com/vi/4OFXhNuB0cU/maxresdefault.jpg
This, and random break lines are doable with a noise texture where input picks a point in the texture and the value at that point dictates the x offset, the pixel next to it the angle of the line, the pixel next to that the length etc. 

Further input then fine-tunes control over the line direction/length so you can tweak the image a bit. Offsets of broken mirror fragments is e.g. a function of the line direction. Per pixel it's possible to calculate the distance from a break line using the input and the noise texture. 

