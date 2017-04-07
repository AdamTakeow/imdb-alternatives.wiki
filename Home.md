# Virtualenv install and usage on windows
Currently I am using windows 10 but there is good chance that this tutorial will work on other windows distros.

## Python installation
First make sure that python is installed. To check that, open up a command line interface and enter the command:
```
python --version
```
If python is installed, it will print the version number.
If not then the appropriate version should be downloaded from [here](https://www.python.org/downloads/) (my version is 3.2.5).

Make sure you download the windows version.

For me the ```python --version``` outputs the following:
```
Python 3.5.2
```

At the installation make sure you check the box for adding python to the PATH.

If python is installed correctly you can check the python executable's location by entering the following command to the cli:
```
where python
```
For me it outputs this path:
```
c:\Users\takeo\AppData\Local\Programs\Python\Python35-32\python.exe
```

The installer will also install the pip and pip3 executables along with python.
The pip and pip3 executables location can be also checked with the where command:
```
where pip
where pip3
```
My outputs:
```
c:\Users\takeo\AppData\Local\Programs\Python\Python35-32\Scripts\pip.exe
c:\Users\takeo\AppData\Local\Programs\Python\Python35-32\Scripts\pip3.exe
```

## Installing virtualenv

Now you can install virtualenv by entering the following command:
```
pip install virtualenv
```
By the way packages installed by pip will take place near the python executable in a folder name **site-packages**.

In my case this location is: 
```
c:\Users\takeo\AppData\Local\Programs\Python\Python35-32\Lib\site-packages\
```
Now virtualenv is installed so create a new folder with the name *venv*. Do not enter that folder.

Create a new virtual environment in the venv folder by entering the command:
```
virtualenv -p c:\Users\takeo\AppData\Local\Programs\Python\Python35-32\python.exe venv
```
where the *c:\Users\takeo\AppData\Local\Programs\Python\Python35-32\python.exe* is the path for the python executable.
Again this location can be looked up by the **where** command.

Now the virtual environment is set, so you can activate the environment by running:
```
venv\Scripts\activate.bat
```
You can notice that the prompt changed and contains 'venv', and now you working in a separate environment and
if you install a package with pip it will only affects this separated environment.

When all work is done you can leave the environment by running
```
venv\Scripts\deactivate.bat
```

There is another more detailed tutorial for installing and using virtualenv [here](https://arato.inf.unideb.hu/szathmary.laszlo/pmwiki/index.php?n=Py3.Virtualenv) which helped me to create this tutorial. This tutorial for installing and using virtualenv is specially for ones who uses python in windows, because it is a little different to achieve than in linux environment.