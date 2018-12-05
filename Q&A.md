# Welcome to the captchas wiki!
Q:Comment changer le type de font/color et de background dans le code PHP?

A:Dans "script-captchas" modifier la ligne 4,5,6:

$image =imagecreatefrompng('Images/nomimage.png');

$color =imagecolorallocate($image,200,0,100);

$font ='Fonts/votrefont.ttf';

