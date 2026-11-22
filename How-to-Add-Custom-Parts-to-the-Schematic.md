Added per request by Heath Luebson. 

# Overview

Adding custom parts to KiCAD is a somewhat tedious process, but the overall idea is quite simple. "Components" in KiCAD project are really a combination of 2 (or 3) separate files:
1. A symbol,
2. A footprint, and
3. (optionally) a 3D model. 

These three files can then be linked together to form a cohesive "component" for use in KiCAD. Note that since these files are separate, the same symbol, footprint, or 3D model can be linked in many different ways to other files, allowing re-use of existing assets. For example, multiple different resistors with different footprints may all use the same generic resistor symbol, and multiple SOIC-8 packaged ICs can reuse the same 3D model. We thus strive to re-use pre-made assets in our projects - we can trust manufacturer-provided footprints and 3D models to provide accurate representations of our parts, although Mouser- or manufacturer-provided symbols may be less desirable. 

Unfortunately, these three files are stored in different fashions. KiCAD symbols are stored in symbol library files (.kicad_sym), footprints are stored in special .pretty libraries, and 3D models are stored... wherever, but they usually get put in a dedicated 3D model folder for organization's sake. There's lots of differences, so here's a table to keep things tidy:

| File      | Description                                                   | File Extension (not including conversion-compatible) | Storage Method                        | Ease of Availability | Ease of Creation           |
|-----------|---------------------------------------------------------------|------------------------------------------------------|---------------------------------------|----------------------|----------------------------|
| Symbol    | The schematic's representation of an electrical component.    | .kicad_sym (not a separate file)                     | Entry in a library file               | Semi-Common          | Easy                       |
| Footprint | The physical space allocated on the PCB to place a component. | .kicad_mod                                           | File in a .pretty folder              | Common               | Easy                       |
| 3D Model  | A model displaying the 3D shape of a component.               | .step, .stp                                          | File directly pointed to by footprint | Uncommon             | Hard (unless you like CAD) |

# Symbols

First, open the Symbol Editor icon, either from the KiCAD main window or from the schematic editor. You will be met with a blank window, maybe with a library browser on the sidebar: 

![If the library browser isn't immediately visible, click the "Library Tree" button shown in red.](https://github.com/user-attachments/assets/83c02994-cfc8-4085-b8ee-2a07501acdbe)

Symbols do not exist on their own; KiCAD stores them as entries in symbol library (.kicad_sym) files. To create or edit symbols, you must select a library. We will be continuing this tutorial in the `Robomaster_IC` library, but you can select a different library for your specific needs or create a new library entirely. If creating a new library, use File -> New Library, where a relatively intuitive dialog will guide you through the process. (Remember to properly choose whether you're creating a global or project-specific library!)

With a library selected, right-click it in the library browser pane to import a symbol file you downloaded, or create a new symbol (keybind Ctrl+N). If editing an existing symbol, simply double-click the entry. For this tutorial, I'll be editing the DACx3401 symbol with a minor tweak of connecting the thermal pad to ground. 

![The symbol in question. The goal will be to make pin AGND connect to both pin 5 and pin 9 instead of separating them into PAD and AGND.](https://github.com/user-attachments/assets/6de566b3-4057-4953-871b-8ef05f9e34ce)

The tools on the right sidebar of the Symbol Editor interface should be pretty intuitive. Hover over the buttons on the sides and top to see what the functions are; there should be no need for a tutorial on how to use them relatively effectively. I don't have to change anything for this symbol besides deleting Pin 9, but you may need to make significant use of the drawing tools for your application. 

Once your edits are complete and you're satisfied with the appearance of your symbol, fill out the fields in Symbol Properties (1) and the Pin Table (2). Symbol Properties should look almost identical to the window that shows up when editing symbol properties in a schematic, so I'll instead focus on the Pin Table. 

![The only change I've made so far is deleting the Pin 9 connected to PAD.](https://github.com/user-attachments/assets/854b734c-5573-4990-8c37-f25fe9865f4f)

![I edited the AGND pin to connect to pins 5 and 9, replacing the old PAD pin.](https://github.com/user-attachments/assets/6cedeeaf-5219-4798-9339-d4170dc82ee6)

Note the nomenclature used for making a single pin on the symbol connect to multiple pins on the footprint: square brackets with comma-separated values and no spaces. Not pictured is me moving the modified AGND pin to the old PAD pin's connection to make sure the pin number labels didn't overlap the other pins. 

With the symbol successfully modified, all we have to do is save (keybind Ctrl+S), and we're done! Now, our new symbol should show up when we search for it in the Insert Symbol prompt (keybind A) when in our schematic. 

![Here it is!](https://github.com/user-attachments/assets/4de59cae-d282-4c65-bc7d-08ffd68c3129)

# Footprints

Open the Footprint Editor. You can access it from the Schematic Editor, PCB Editor, or main project screens. Just like with symbols, you must navigate to the library you wish to use (or create a new one), though KiCAD does not treat symbols and footprints exactly the same: while symbols are entries in a symbol library file, footprints are stored as separate files in a symbol library folder (labelled with the .pretty prefix). For this example, we will continue using the DACx3401 component, as the symbol we edited did not have a working linked footprint.

![Same deal as before.](https://github.com/user-attachments/assets/94851768-0712-4987-aee4-d04eb6c780f6)

## Downloading Assets From Online

In this case (and 99% of all cases), we don't want to create the footprint ourselves; rather, we will look online for a copy of the footprint. Mouser will often provide symbols, footprints, and 3D models for components you can buy on their site. 

![You're going to need a componentsearchengine account to download these things.](https://github.com/user-attachments/assets/e8313f0d-e741-463a-9491-84f52fb96a9e)

Once you've downloaded and extracted the assets from their .zip, look for the `3D` and `KiCad` folders inside. For the footprint, we're going to use the `KiCad` folder. Back in the Footprint Editor window, right-click the library you wish to add your footprint to and select `Import Footprint...` before selecting your footprint in the `KiCad` folder you just downloaded. It should show up in the footprint editor like so:

![I did move the IC** silscreen reference designator to not lay on top of the rest of the footprint, but everything else is as it was imported.](https://github.com/user-attachments/assets/c5d7098f-7331-4bab-8867-76bcf31ed4e9)

## Fabricating a Footprint

If you are unlucky enough to be unable to find a footprint online or wish to modify an existing footprint (you're playing with fire if you do!), you will have to create a new footprint in your selected library (no keybind, sadly). You should use the package information on your component datasheet (usually towards the bottom) to inform yourself about the physical dimensions of the footprint as you create it. 

![Many components come in multiple packages. Make sure you have the correct package selected!](https://github.com/user-attachments/assets/8565e5f4-1cd3-4abd-b819-5159ae8a279c)

To create your footprint, use the buttons on the sidebar. Unlike the Symbol Editor, though, you have to keep track of the different layers you place your footprint's components on. Use the Add Pads button for adding electrical/mechanical connections (which have a lot of properties you can customize in the E menu), the silkscreen layer for adding things that will be drawn on the PCB, the courtyard layer to define the area around your footprint in which you don't want other footprints to intrude, and the user comments layer for any pertinent information you wish to display with the footprint and don't want to appear on the final board itself. 

That's basically it! All that's left is to edit the fields in the Footprint Properties window to your liking. Hey, there's a 3D model tab too. I wonder how we configure that...

# 3D Models

This one's the easiest to deal with. Take the `3D` folder downloaded previously and move the model file inside to your project's relevant 3D models folder. (If no such folder exists, create one - no fancy naming convention like the other ones.) Then, link it to your footprint using the Footprint Properties' `3D Models` tab.

![Luckily, this model didn't require any tweaking.](https://github.com/user-attachments/assets/6f65ee15-aeb2-4e6a-9968-e6026ad65ced)

You can edit the size and position of the 3D model in case it comes in funky using the numbers on the side panel. (You can incrementally adjust them using your scroll wheel, which I prefer.) You can also add multiple 3D models to a single footprint, each with their own size and position - useful for components you intend to connect using a header or socket instead of direct solder.

Once you save your changes, you're done!

# Conclusion

There's not much of a conclusion to write here. Just make sure that if your KiCAD assets are stored in a submodule to properly update that submodule alongside your project. (That could be its own tutorial, but I think you can probably search it up and get a million different Git tutorials.)

Happy CAD-ing! 