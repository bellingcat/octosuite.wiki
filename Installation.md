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

Download the latest (recommended) Windows [executable](https://github.com/rly0nheart/octosuite/releases/download) in release
![octosuite_exe](https://user-images.githubusercontent.com/74001397/185150077-5753cbce-490e-4867-a7d7-ab7ab5912741.png)
