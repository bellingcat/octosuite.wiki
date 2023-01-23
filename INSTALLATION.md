# Linux
## Install from PyPI
Installing octosuite from [PyPI](https://pypi.org/project/octosuite)
is simple and straight forward.

Simply run the following command:
```
pip install octosuite
```

![Screenshot 2023-01-23 032211](https://user-images.githubusercontent.com/74001397/213951760-9b3ebabc-6add-49c1-9be8-7ba83daaac13.png)


This will begin the installation.
## Build from source
Firstly, clone the repository
```
git clone https://github.com/bellingcat/octosuite.git
```

![Screenshot 2023-01-23 032722](https://user-images.githubusercontent.com/74001397/213952134-5dc62e73-bb03-4d9c-8318-c8bb7a7506b7.png)


Then change the working directory to octosuite
```
cd octosuite
```

![Screenshot 2023-01-23 032955](https://user-images.githubusercontent.com/74001397/213952232-3d31d1e7-e435-432c-80c5-2689b5ee7e7d.png)


After that is done, run the following command to build octosuite:
```
python -m build
```

![Screenshot 2023-01-23 033321](https://user-images.githubusercontent.com/74001397/213952482-e7be50ac-a1fb-41e8-a04a-6ac7b0523f62.png)

This will create a tarball and wheel file in the dist directory.

Now run the following command to install octosuite:
```
pip install octosuite-version.tag-py3-none-any.whl
```

![Screenshot 2023-01-23 033701](https://user-images.githubusercontent.com/74001397/213952676-36b3d2d7-1311-4810-b64c-bfc79f5206a9.png)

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
![2023-01-23_03-40](https://user-images.githubusercontent.com/74001397/213952975-b82d10b1-5b03-496f-9f81-2a95803fd4cf.png)



> Then, double click it to launch Octosuite
![2023-01-23_03-41](https://user-images.githubusercontent.com/74001397/213953066-8a7ac4be-4f90-41e4-8509-7912de12d74f.png)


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
