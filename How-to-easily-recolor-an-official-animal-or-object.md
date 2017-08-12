This is only meant as a short tutorial for 99% of the original animals/objects (I vaguely remember a few exceptions).

Previously you'd have to either recolor the actual images to get a proper color palette at the very end or perform some magic similar to the method I described to create such a shared color palette - and then the biggest trick was to make sure you kept the original order of the colors.

Now, for recolors of animations, you could simply:
* open for example animals/tiger/tiger.pal  (obviously you'd take animals/ABCD1234/tiger.pal or whatever the ID/shortname of your new animal is) in ZT Studio.
* save the palette as a .PNG-file containing all the colors
* load it in your favorite graphic manipulation program (GIMP, Paint.NET, whatever)
* adjust the color balances like you'd normally do, save the .PNG
* very important step: go to Settings -> Palette tab -> make sure ZT Studio is forced to add all colors (even duplicats).
* now import the recolored palette in ZT Studio
* save/overwrite as .PAL. 

Done. Except for the icons and plaque, you wouldn't even need to mess around with the graphics - if your tiger is the same size obviously. Or maybe one last manual color change might be needed: shadows should still be black.

It's a deliberate choice to NOT include any graphic manipulation (resizing, recoloring etc) in ZT Studio, but only the core: save/view/load the file formats and adjust offsets.

-

Still using the original graphics? If so, use our guide: How to easily change name of a ZT1 folder containing graphics 

