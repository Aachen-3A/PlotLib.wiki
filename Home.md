---+ DukePlotALot

%TOC%
---++ Introduction

To get the plotting library, you need to check out the repository from github and call the bootstracp script to set up everything:

%CODE{"bash" num="on"}%

git clone git@github.com:Aachen-3A/TAPAS.git

./bootstrap_tapas.sh
%ENDCODE%

A more detailed documentation of the different possibilities to set up your TAPAS enviroment can be found at [[https://github.com/Aachen-3A/TAPAS][TAPAS]]

For your everyday usage you need to set up CMSSW (to get a newer Matplotlib version) and set up the TAPAS enviroment by calling:

%CODE{"bash" num="on"}%

source .../TAPAS/setenv_tapas.sh

%ENDCODE%

This includes all library functions of DukePlotALot to the python path and can therefore called by every python program in this enviroment.
---++ Includes

In your python script you now want to include:

%CODE{"python" num="on"}%

from DukePlotALot import *

%ENDCODE%