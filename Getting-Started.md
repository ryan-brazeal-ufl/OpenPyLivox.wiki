# Getting Started

**1. Read this Wiki, yes...all the pages!**

_OpenPyLivox is not published as a PyPI package. However, it can still be installed using_ ```pip install``` _but the command requires a slightly different form, in order to use this GitHub repository._

2. Installing OpenPyLivox

   ```pip install git+https://github.com/ryan-brazeal-ufl/openpylivox.git```

3. Importing the OpenPyLivox library into your Python3 project code

   ```import openpylivox as opl```

4. Instantiate an OpenPyLivox sensor object

   ```sensor = opl.openpylivox([showMessages])```<br><br>
The optional *boolean* `[showMessages]` argument, states if object information messages will be printed to the screen (default = False). It is **recommended** when starting out with openpylivox, that a user sets this argument to **True**.<br>e.g., ```sensor = opl.openpylivox(True)```

**IMPORTANT NOTE: for the remainder of this documentation, the Python object name for the OpenPyLivox sensor object will be** `sensor`.** Therefore, if a user instantiates their OpenPyLivox sensor object and uses a different Python object** `name`**, that** `name` **will need to be used in replace of `sensor`**

5. Upgrading OpenPyLivox to the latest version, can be performed by the following command

   ```pip install --upgrade git+https://github.com/ryan-brazeal-ufl/openpylivox.git```
