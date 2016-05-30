# Experiment setup
To run an experiment, you will need:

1. Some amount of images, somewhere under the Data/ folder (by default).

2. A .cat catalog file, which is a file that simply consists of a comment on the very first line, followed by the relative path to an image on every line after. See Catalogs/test.cat as an example. You can create as many catalogs as you want, they represent what they seem to - a collection of images.

3. An .exp file. This file specifies 3 things: The type of movement to be defaulted to, the type of camera view to be defaulted to, and the catalog file that belongs to the experiment. See Experiments/test.exp as an example.

## .exp file format
movement = mouse | rigidbody

camera = wide | topdown

catalog = Path to catalog file. Relative to Data/ folder, e.g. Catalogs/test.cat

# To build into an EXE
1. Open Unity3D project.
2. Select Build Settings
3. Make sure 'DefaultScene' is the only selected scene. Target platform Windows. Architecture, use x64 or x86 depending on which one performs best (untested).
4. Click Build.

# To run
1. Close Unity3D and anything else that may detract from performance, esp. things like Chrome.
2. Run the EXE that Unity3D generated in the build process from above.
3. Select 'Fastest' in the drop-down, and click run.
4. Resize the window so that none of it is drawn off-screen (this kills performance), and so that it is slightly smaller than the total screen real-estate available.

# Keyboard/Mouse interaction
## Experiment
* _L_ : Load a log-file, restoring the experiment state that existed at the end of the logfile.
* _S_ : Save a snapshot of the current experiment state.
* _C_ : Start a new experiment, by selecting the experiment file to use as a basis.
* _T_ : Switch between top-down and perspective view mode.
* _R_ : Switch between movement via OptiTrack Rigidbody or Mouse.
* _Arrow up_ : During top-down view, adjust the distance between camera and cursor.
* _Arrow down : During top-down view, adjust the distance between camera and cursor.

## Participant controls
* _Left click_ : Enter detail view, if you have an item selected currently (red border).
* _Left click and drag_ : Drag the currently selected item around.
* _Right click_ : Create the next item in line, in the center. Also opens detail view for it.
* _Left click during detail view_ : Exit detail view.

# Logging
The experiment will log all events to a log called Logs/current.log by default. Note that this log is saved periodically, and should always get flushed/saved if you exit the application.

**WARNING** **WARNING** Logs/current.log is **recreated** when you run the experiment again. Use the 'S' key to save log states, or copy/back up Logs/current.log after you close the application. **WARNING** **WARNING**

# OptiTrack integration
OptiTrack rigidbodies can be tracked via a Unity3D script called MotiveDirect. It requires Motive to be running and broadcasting via a specific port and IP. The MotiveDirect script is attached to the 'OptiTrack' object in the scene graph, and the settings there must exactly match those in Motive's 'Data Streaming' window. To receive data from OptiTrack, Motive must be running, but it does not have to be on the same machine as the experiment/Unity3D.

Steps to add a rigidbody to be tracked in Unity3D:

1. [Motive] Create/Open an existing Motive calibration for the room.

2. [Motive] Add a new Rigidbody (View -> Create -> etc). Call it f.ex 'Rigidbody 1'

3. [Unity3D] Check that the MotiveDirect script settings match those in 'Data Streaming' in Motive.

4. [Motive] Check that 'Broadcast Frame Data' is enabled in 'Data Streaming'.