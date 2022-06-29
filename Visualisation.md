# Creating .gifs from plots using ffmpeg

See here: [here](https://gist.github.com/alexlee-gk/38916bf524dc75ca1b988d113aa30710)

To generate a gif from image files, first generate palette from images
    and then generate the gif from the images and the palette.

>     ffmpeg -i input_%02d.jpg -vf palettegen -y palette.png

>     ffmpeg -i input_%02d.jpg -i palette.png -lavfi paletteuse -y output.gif