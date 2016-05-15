A catalog is a collection of image paths. Consider it a starting point for an experiment.

A catalog file ends in .cat, and has the following format:

1. First line is ignored.

2. Subsequent lines are relative image paths; they are relative to the 'Assets/Data' folder, e.g. a line with the text 'Images/hi.jpg' actually points to the file under the 'Assets/Data/Images/hi.jpg' path.

For consistency, catalog files are in the Assets/Catalogs folder and have a .cat file ending. Both the file ending and relative file location can be changed at will.

To select a catalog file for use in an experiment, in the Unity3D scene, click on the 'Singletons' object, and under the 'Experiment Util' script, set the 'Catalog Path' value to point to the relative path of the catalog file, e.g. 'Catalogs/test.cat'.