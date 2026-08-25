This is how the game engine handles color.



You can use a hexcolor or 3 values (r,g,b)

_**properties:**_

- _color.bitValue_: an std::array of integers storing RGB values
- _color.hexValue_: an std::string storing the hex value

_ChangeColor()_: used to change the RGB values and takes in the following inputs:
- int r,
- int g,
- int b

_changeHexColor()_: used to change the hex color and takes in the following inputs:
- std::string hex

_Note: Windows uses COLORREF to handle color so behind the scenes this gets converted._