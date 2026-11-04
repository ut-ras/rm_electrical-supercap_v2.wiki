Added per request by Heath Luebson. 

Adding custom parts to KiCAD is a somewhat tedious process, but the overall idea is quite simple. "Components" in KiCAD project are really a combination of 2 (or 3) separate files:
1. A symbol,
2. A footprint, and
3. (optionally) a 3D model. 

These three files can then be linked together to form a cohesive "component" for use in KiCAD. Note that since these files are separate, the same symbol, footprint, or 3D model can be linked in many different ways to other files, allowing re-use of existing assets. For example, multiple different resistors with different footprints may all use the same generic resistor symbol, and multiple SOIC-8 packaged ICs can reuse the same 3D model. We thus strive to re-use pre-made assets in our projects - we can especially trust manufacturer-provided assets to provide accurate representations of our parts, especially for footprints and 3D models. 

 