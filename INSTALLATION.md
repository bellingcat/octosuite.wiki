# Linux
## Clone from Github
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
python setup.py sdist bdist_wheel
```
This will create a tarball and wheel file in the dist directory.

Now run the following command to install octosuite:
```
pip install dist/octosuite-[current.version.tag]-py3-none-any.whl
```
**Example**:
```
pip install dist/octosuite-2.2.1-py3-none-any.whl
```

The installation will take less than a minute to complete.

***
## Install from PyPI
Installing octosuite from [PyPI](https://pypi.org/project/octosuite)
is simple and straight forward.

Simply run the following command:
```
pip install octosuite
```

This will begin the installation.

If you end up accepting this PR then please update the wiki with the following instructions for Docker based setup - 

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
* Download the latest (recommended) OSX app file available in [release](https://github.com/rly0nheart/octosuite/releases)

* Move the downloaded file to the Desktop

* Since it is console based, you will have to open the terminal and enter the following command to launch it:

``Desktop/Octosuite.app/Contents/MacOS/Octosuite``

![octosuite_app](https://user-images.githubusercontent.com/74001397/185748529-82c6dfd2-4e97-4b17-b355-51b0c253b4f0.png)

![octosuite_app1](https://user-images.githubusercontent.com/74001397/185748591-faadde97-7505-4233-a374-dac9268bcc6d.png)

# Note
> The .app file has been tested only on *MacOS High Sierra 10.13.6*
>> The .exe file has been tested on *Windows 10* and *Windows 11*
>>> The .app and .exe files are still in beta, and might contain some unnoticed bugs.
Feel free to open an issue if that's the case.
