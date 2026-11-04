Added per request by Heath Luebson. 

# Overview

Adding custom parts to KiCAD is a somewhat tedious process, but the overall idea is quite simple. "Components" in KiCAD project are really a combination of 2 (or 3) separate files:
1. A symbol,
2. A footprint, and
3. (optionally) a 3D model. 

These three files can then be linked together to form a cohesive "component" for use in KiCAD. Note that since these files are separate, the same symbol, footprint, or 3D model can be linked in many different ways to other files, allowing re-use of existing assets. For example, multiple different resistors with different footprints may all use the same generic resistor symbol, and multiple SOIC-8 packaged ICs can reuse the same 3D model. We thus strive to re-use pre-made assets in our projects - we can especially trust manufacturer-provided assets to provide accurate representations of our parts, especially for footprints and 3D models. 

Unfortunately, these three files are stored in different fashions. KiCAD symbols are stored in symbol library files (.kicad_sym), footprints are stored in special .pretty libraries, and 3D models are stored... wherever, but they usually get put in a dedicated 3D model folder for organization's sake. There's lots of differences, so here's a table to keep things tidy:

| File      | Description                                                   | File Extension (not including conversion-compatible) | Storage Method                        | Ease of Availability | Ease of Creation           |
|-----------|---------------------------------------------------------------|------------------------------------------------------|---------------------------------------|----------------------|----------------------------|
| Symbol    | The schematic's representation of an electrical component.    | .kicad_sym (not a separate file)                     | Entry in a library file               | Semi-Common          | Easy                       |
| Footprint | The physical space allocated on the PCB to place a component. | .kicad_mod                                           | File in a .pretty folder              | Common               | Easy                       |
| 3D Model  | A model displaying the 3D shape of a component.               | .step, .stp                                          | File directly pointed to by footprint | Uncommon             | Hard (unless you like CAD) |

# Symbols

First, open the Symbol Editor icon, either from the KiCAD main window or from the schematic editor.