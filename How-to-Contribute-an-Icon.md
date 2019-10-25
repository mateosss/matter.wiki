# How to Contribute an Icon

1. Use https://materialdesignicons.com/ if possible for getting an svg icon, if not use your own
2. Make a 72x72px empty svg file
3. Insert your icon there
4. Make the biggest border (width or height) of the icon of 36px long
5. Center the icon in the 72x72 rect
6. Export the svg file to `svg-icons` folder in the repo root
7. Run `./svg2png.sh -i <your-icon-name-without-svg-extension>` script for generating the final png file

You can look at the `svg-icons` folder for more examples.

