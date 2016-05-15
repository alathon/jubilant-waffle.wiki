# Catalog
A catalog is a collection of image paths. Consider it a starting point for an experiment.

A catalog file ends in .cat, and has the following format:

1. First line is ignored.

2. Subsequent lines are relative image paths; they are relative to the 'Assets/Data' folder, e.g. a line with the text 'Images/hi.jpg' actually points to the file under the 'Assets/Data/Images/hi.jpg' path.

For consistency, catalog files are in the Assets/Catalogs folder and have a .cat file ending. Both the file ending and relative file location can be changed at will.

To select a catalog file for use in an experiment, in the Unity3D scene, click on the 'Singletons' object, and under the 'Experiment Util' script, set the 'Catalog Path' value to point to the relative path of the catalog file, e.g. 'Catalogs/test.cat'.

# Logging
Everything that happens in an active session is logged. By default, the currently active log is saved to Assets/Logs/current.log. To take a snapshot of the current log (and experiment progress), hit 'S'. This will save a timestamped logfile under Assets/Logs, which can be used to load an experiment to that state.

To change the default log file, change 'File path' under the Logging script of the Singletons object.

# Spawned items default location
To change where an item spawns by default, change the 'Default Location' of the Selectable Spawner script of the Singletons object.

# Mouse vs. rigidbody movement
To change between mouse and rigidbody movement, activate/deactivate the appropriate script under the Player object. Mouse = "Mouse Movement" script, rigidbody = "Rigidbody Movement" script.