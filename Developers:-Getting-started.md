Here is a tutorial for getting starting with our developing environment. A few dependencies and software need to be installed before starting to collaborate on the project. However, all software proposed here have alternatives and are not mandatory.

### Python 2.7
First software to install is a proper distribution of Python (http://conda.pydata.org/miniconda.html). Miniconda is light distribution of Python which contains only a few Python libraries but allows easy installation of new ones.

For installing Miniconda, follow the instructions here: http://conda.pydata.org/docs/install/quick.html

Make sure Miniconda is correctly installed and is your default python. To check that,
 - Open a new terminal
 - type `which python`

The path to Miniconda must be displayed.

### Python IDE
PyCharm is an a wonderful Python IDE that will save you lots of time. Download it and install it from here: https://www.jetbrains.com/pycharm/

### GitHub and SourceTree
Sharing code is the key-element for open-source projects and is important for the "greater good". Developing a software within a team also requires sharing code but quickly and in a very efficient manner. One way to openly share and develop at the same time is to use GitHub and a versioning software such as SourceTree.

First thing first, create an account on GitHub (you are already on it but just in case: https://github.com/) and send your username to one of the team admins. He will add you into the organisation so that you can contribute directly to the team projects.

Download and install SourceTree from here: https://www.sourcetreeapp.com/. During installation, you will need to create an Atlassian account and feed SourceTree with your GitHub account. Do not create a new repository now, we will come back to it later.

### MuseLab
One EEG headset we have at PolyCortex is the Muse headset from InteraXon. Using and developing with Muse requires installing their research tools for developers: http://dev.choosemuse.com/research-tools/getting-started. After installation, make sure everything is correctly installed:
 - Open MuseLab application
 - Open a terminal and type `muse-io -h`.

If MuseLab opened and the documentation of muse-io appeared in the terminal, **you did a great job!** If not, start again.

### Starting with pyMuse
Open SourceTree and Clone the pyMuse repository, with the following link: https://github.com/PolyCortex/pyMuse.git