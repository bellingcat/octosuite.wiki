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

# Windows

* Download the latest (recommended) Windows executable available in [release](https://github.com/rly0nheart/octosuite/releases)

* Then, double click it to launch

![octosuite_exe](https://user-images.githubusercontent.com/74001397/185751795-a07d3311-ff71-4b4e-96b2-1c8c7b688a83.png)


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

