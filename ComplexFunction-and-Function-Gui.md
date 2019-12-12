## ComplexFunction:
The Complex Function is a string that can contain multiple oprators in every complex function.
The complex function can as well read a string from a file, and also right the comlex function as a string to a file.
The complex function implements a GUI class that draws the function on a graph with X and Y axis.

## ComplexFunction has the folloing operators:
1. Times
2. Plus
3. Divid
4. Max
5. Min
6. Comp
7. None

## Function Gui
**`initFromFile(String file)`**: This function get a string that represent a file as an argument, usually a txt file that functions, and transfers it to an object of the type Function_GUI, in form of an arraylist.

**`saveToFile(String file)`**: this functions get a string that represent a new file that the function will create. the content of the new file will be a list of functions that we choose to save to it.

**`drawFunctions`**(int width, int height, Range rx, Range ry, int resolution): given those arguments that indicate us how to draw our coordinate system, this function will draw functions from a list to the screen.

**`drawFunctions(String json_file)`**: given a json file as an argument, the function will read the parameters from it, and print a list of functions by it.
