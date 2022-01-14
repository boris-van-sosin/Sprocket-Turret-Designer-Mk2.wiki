# Basic instructions:
The turrets are constructed from elevation contours, kind of like a terrain elevation map.
You need to construct at least 2 layers to create a turret. Each layer must contain a connected chain of curves that starts and ends at the center line (appears in red). Don't worry about symmetry. Construct only the right side of the turret (bottom half of the plane in the default view), and the app will automatically mirror it to form a complete symmetrical turret. You also don't need to worry about the bottom or top surfaces of the turret. They are automatically generated.
![Two layers with fully connected chains of curves](https://github.com/boris-van-sosin/Sprocket-Turret-Designer-Mk2/raw/main/Images%20for%20wiki/Two%20layers.png)
Hint 1: when editing segments, points can snap to other points on other segments. This should help you form connected chains.
Hint 2: after you are done with a layer, you can either create a new empty layer, or duplicate the top layer.

Tools:
You can construct the turret out of 2-point lines, 3-point curves, 4-point curves, and circular arcs. After you place the segments, you can edit them. You can also move, rotate and scale segments individually, or scale an entire layer, or the entire model, globally.

Hint 3: right click cancels the current action.

Armour:
You can set the armour values for the turret. The armour is roughly divided into sections: front, side, rear, floor and roof. You can set armour values individually for each section.

Generating the turret:
After you finish creating the turret (recall that you need at least 2 layers with fully connected chains of segments), you can generate a preview of it. If you have already uploaded the tank blueprint, you can apply the turret
to the tank, and download the modified design using the "Generate & Download" button.

Saving and loading:
The "Donwload deinition" button downloads a data file of your turret design to save your work for back up or for continuing to work on it later. You can also upload a previously saved turret design. Note that this is NOT in the Sprocket format, so
 do not try to copy these data files into Sprocket.

Hint 4: this tool is experimental, and has not been fully idiot-proofed. Save you work often.

Uploading a tank blueprint:
After you are happy with the turret design, use the "Upload blueprint" button to upload a tank blueprint from Sprocket to to which the turret will be applied. The tank must already have a turret called "Turret 1", and the app will override it.

Hull preview:
To get a sense of the size of the turret, the app can display a box-shaped dummy tank hull under the turret. You can set the dimenstions of the preview hull.
Also, you can choose to override the tank hull in the blueprint with the preview hull when you download the modified blueprint.