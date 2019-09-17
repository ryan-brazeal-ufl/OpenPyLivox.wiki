# Getting Started

**1. Read this Wiki, yes...all the pages!**

_OpenPyLivox is not published as a PyPI package. However, it can still be installed using_ ```pip install``` _but the command requires a slightly different form, in order to call this GitHub repository._

2. Installing OpenPyLivox

   ```pip install git+https://github.com/ryan-brazeal-ufl/openpylivox.git```

3. Importing the library into your Python3 project code

   ```import openpylivox as opl```

4. Instantiate an openpylivox sensor object

   ```sensor = opl.openpylivox([bool(showMessages)])```<br><br>
&nbsp;The optional showMessages argument, states if object information messages will be printed to the screen (default = False).<br>
&nbsp;It is **recommended** when starting out with openpylivox that a user sets this argument to **True**.<br> &nbsp;```e.g., sensor = opl.openpylivox(True)```
