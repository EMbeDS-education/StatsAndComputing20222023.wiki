This page explains how to install Python and the JupyterLab editor on your machine.
You have two options:
1. install a standalone desktop application for JupyterLab that already includes a Python environment:
2. manually install Python and Jupyterlab. 

> You don't need any installation if you only use Colab<br/>
> Used Jupyter notebooks will be made available with suitable links 
> - [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)


## Install JupyterLab Desktop (Option 1)
1. Visit the [JupyterLab Desktop](https://github.com/jupyterlab/jupyterlab-desktop)
2. Download the version for your machine
3. Install the downloaded package
4. JupyterLab Desktop can be launched from the GUI of your operating system by clicking the application's icon, or by double clicking on a .ipynb file!


## Install Python (Option 2.1)
1. Visit the [download page of Python](https://www.python.org/downloads/release/python-3910/)
2. Download the version 3.9.10 of Python for your machine
3. Install the downloaded package
    1. If requested, select 'Add Python to PATH'
    2. If requested, disable path length limit
4. Test your Python installation
   1. Open a terminal (Unix, Mac OS) or command prompt (Windows - just search for cmd)
   2. Type `python3 --version`. You should get: `Python 3.9.10`
   3. Otherwise type `python --version`. You should get: `Python 3.9.10`
      * _NOTE: In the rest of this page we will refer as `python3` to either `python` or `python3` as used in these steps_
   4. Restart your machine


## Install JupyterLab (Option 2.2)
1. Open a terminal/command prompt 
2. Install jupyter typing `python3 -m pip install jupyterlab`
   * [Optional] Update pip if a warning is provided typing `python3 -m pip install --upgrade pip`
3. [Optional] It is convenient to install ipykernel and to add a new _kernel_ for this course. This will help you maintaining a clean Python installation
   1. Open a terminal/command prompt and move to a directory where you want to store configurations for this course (__not the code__): `cd the/directory/path`
   3. Create a new virtual environment: `python3 -m venv  env_pdai_2023`
   4. Then activate it:
      -	Linux/Mac: `source env_pdai_2023/bin/activate`
      -	Windows: `env_pdai_2023\Scripts\activate`
   5. Install ipykernel: `python3 -m pip install ipykernel`
   6. Install a new kernel `python3 -m ipykernel install --user --name=env_pdai_2023`
   7. Deactivate the virtual environment:
      -	Linux/Mac: `deactivate`
      -	Windows: `env_pdai_2023\Scripts\deactivate.bat` 

4. [Optional] Install additional useful jupyter-lab extension
   1. Install a spell-checker for Markdown cells
      - `python3 -m pip install jupyter_contrib_nbextensions`
      - `pip install jupyterlab-spellchecker`
      - `jupyter contrib nbextension install --user`
      - `jupyter nbextension enable spellchecker/main`
   2. Install a debugger (only for jupyter-lab 3 or superior)
      - `python3 -m pip install xeus-python notebook`
  

At this point, you can start jupyter-lab in __any directory of your choice__, create a new notebook and select the kernel
- It might happen that the spell-checker does not get correctly installed. 
- Please click on the 'puzzle' icon shown below, enable extensions if asked, and search and the jupyter_lab_spellchecker plugin shown in the picture

> ![Install the spell-checker](https://github.com/EMbeDS-education/StatsAndComputing20212022/raw/main/PDA/jupyterlab_spell_checker.png)

## Test your system
1. Open a terminal/command prompt
2. Launch jupyter typing `jupyter-lab`
3. A web browser should open showing something like
![A screenshot of jupyter](https://github.com/EMbeDS-education/StatsAndComputing20212022/raw/main/PDA/jupyterlab.png)
4. Click on the Python logo with name env_pdai_2023 (or on the one named Python 3)
5. Next to '[ ]:' type `print('Hello, world!')`
![Hello, world!](https://github.com/EMbeDS-education/SNS-IProML2021/raw/main/HelloWorldBefore.png)
6. Click on the Run icon (the gray triangle above the editor). You should get:
![Hello, world!](https://github.com/EMbeDS-education/SNS-IProML2021/raw/main/HelloWorldAfter.png)

--- 
## Install KNIME Analytics Platform
1. Go to https://www.knime.com/downloads/download-knime
2. Select the KNIME version for your computer:
    * Mac
    * Windows – 32 or 64 bit
    * Linux
3. Download archive and extract the file, or download installer package and run it
4. Start KNIME Analytics Platform
* Use the shortcut created by the installer, or go to the installation directory and launch KNIME via the knime.exe

*Note: The workspace is the folder/directory in which workflows (and potentially data files) are stored for the current KNIME session.*

## Configuring KNIME
1. **Install the KNIME Python Integration.**
In KNIME Analytics Platform, go to File → Install KNIME Extensions. The *KNIME Python Integration* can be found under KNIME & Extensions or by entering Python Integration into the search box. Restart KNIME if necessary.

2. **Find working Python environment used for the Jupyter notebooks**
    - Launch jupyter 
    - Click on the Python logo with name env_pdai_2023 (or on the one named Python 3)
    - Next to '[ ]:' type:<br /> 
     `import sys` <br />
     `sys.executable`

![Find Python](https://github.com/EMbeDS-education/IPDPP-GSSI-20202021/blob/main/wiki/knime_find_python.png)

3. **Configure Python environment**
In KNIME go to"File→Preferences→KNIME→Python":
   - select *Python 3* by default
   - select *Manual* as Python environment configuration
   - set the path to Python 3 used for the Jupyter notebooks

![Set Python](https://github.com/EMbeDS-education/IPDPP-GSSI-20202021/blob/main/wiki/knime_set_python.png)