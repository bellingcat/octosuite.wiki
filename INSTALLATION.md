# Linux
## Install from PyPI
Installing octosuite from [PyPI](https://pypi.org/project/octosuite)
is simple and straight forward.

Simply run the following command:
```
pip install octosuite
```

This will begin the installation.
## Build from source
Firstly, clone the repository
```
git clone https://github.com/rly0nheart/octosuite.git
```

Then change the working directory to octosuite
```
cd octosuite
```

After that is done, run the following command to build octosuite:
```
python -m build
```
This will create a tarball and wheel file in the dist directory.

Now run the following command to install octosuite:
```
pip install dist/*.whl
```

The installation will take less than a minute to complete.

***
# Docker

1. Clone the repo 

```
git@github.com:bellingcat/octosuite.git
```

2. Build the Docker container image

```
docker build --tag octosuite .
```

3. Run the Docker container

```
docker run -it octosuite
```

# Windows
* Download the latest (recommended) zip containing the Windows executable available in [release](https://github.com/rly0nheart/octosuite/releases)

> Once downloaded, extract the zip and find the *Octosuite.exe* file

![octosuite_gui_exe](https://user-images.githubusercontent.com/74001397/186887112-224b6061-233c-4ee8-8510-159006ca9dc1.png)

> Then, double click it to launch Octosuite

![octosuite_gui_exe (1)](https://user-images.githubusercontent.com/74001397/186887292-d7132525-c10c-41a8-b75a-746084b5f71a.png)

![octosuite_gui_exe (2)](https://user-images.githubusercontent.com/74001397/186888173-144e74fe-f947-409a-b612-1c4da19ebc3d.png)
![octosuite_gui_exe (4)](https://user-images.githubusercontent.com/74001397/186888180-c9ca78fb-0729-4215-a059-a2280e5ce3e5.png)



# Mac OS
**1. Download the latest (recommended) disk image (.dmg) file available in [release](https://github.com/rly0nheart/octosuite/releases)**

**2. Open a terminal window**

on your Mac, do one of the following:
* Click the Launchpad icon in the Dock, type Terminal in the search field, then click Terminal.
* In the Finder , open the /Applications/Utilities folder, then double-click Terminal.

**3. Mount the .dmg file**

Use the ``hdiutil`` command to mount the .dmg file as follows
```
hdiutil attach /path/to/file.dmg
```

**3. Install the .app file**

After mounting the .dmg file, the image will be mounted to /Volumes/<image>.
You will be able to see the OctoSuite .app file in the folder.
Now run the following command to copy the .app file to the Applications folder
```
sudo cp -rf "/Volumes/OctoSuite v*.app" /Applications
```
## Note
> The * symbol should be replaced with the current version tag

**4. Run the .app file**

In the Finder , open the /Applications folder, then look for OctoSuite.
Once found, right-click the file and select 'Show Package Contents' and navigate to Contents/MacOS, in the MacOs directory you will see a file named OctoSuite, double-click it and OctoSuite should start

## Note
> The .app file has been tested only on *MacOS High Sierra 10.13.6*
>> The .exe file has been tested on *Windows 10* and *Windows 11*
>>> The .app file is still in beta, and might contain some unnoticed bugs.
Feel free to open an issue if that's the case.
