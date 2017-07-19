## Instruction Guide
### Preparations

Prepare your environment on the server.

The server is equipped with an anaconda3 install. Other kernels than Python 3
that can be accessed are R, python 2.7 (py27), Octave, bash and Julia. You
can create your own environment with your own packages, as required. These
environments will be automatically available when opening a notebook from
Jupyterhub. This manual explains the steps to do all these things.

__Step 1:__ Login to your bash shell.

First make sure your computer has access to the server. Access is limited to select ip addresses, so verify your ip is known at the server.

From your own system, login to your bash shell with the following command and type in your password (use Putty on Windows).

    ssh user@xx.xx.xx.xx

where “user” should be replaced with your username.

Alternatively, open a browser, go to the server's URL, and login with your credentials.

Select [new] and then [terminal].

__Step 2:__ Setup conda environment.

To prepare your system, so you can use the anaconda environment, add the path to .bashrc. Type:

    nano ~/.bashrc

And add:

    # User specific aliases and functions
    export PATH="/opt/anaconda3/bin:$PATH"

Then exit your shell and login again, or run the command:

    source .bashrc

You should now be able to use the `conda` command to install packages.

See `https://conda.io/docs/using/index.html` for more info.

### Using conda

To install new packages using conda, you will need to create a new conda environment and install into that environment.

Before doing so, you may want to add the following "channels", to increase the number of packages that are available:

    conda config --add channels r conda-forge

You can create an environment called "my_env", or a more descriptive name, using the following command:

    # Create environment
    conda create -n my_env python=3

    # Make environment show up in notebook    
    source activate my_env
    conda install ipykernel
    python -m ipykernel install --user --name my_env
    source deactivate

This will create an environment using a python 3 kernel. Your environment will be stored in your home folder in the folder `~/.conda/envs`.

You can add python packages, but also binaries, such as R, Octave and Julia to the environment. For example:

    conda install -n my_env r-essentials

### R

Currently, you can use the R-package that is available through anaconda, and 
through yum package manager.

Any packages for R that are installed using conda will only be available within
the environment they were created in. You can also install packages from within
R. These will be installed into your home folder.

The R (yum) kernel is not installed using anaconda. To install packages
in this kernel, always use the R way (i.e. install.packages("your-package")).

If you are having issues installing R-packages, try installing it using the terminal 
first (e.g. using ssh). So, in a terminal or using Putty on Windows, login into your
account and do the following:

    # Login to your user account:
    > ssh user:passwd@mgus2.blodskimun.is
    # Run R
    > R
    # Install your package
    > install.packages("your-package")

### Jupyterhub

To Use JupyterHub, browse to the server's URL:port with https, which will be available if your ip is known to the server. Login with your user account credentials.

Here you'll find all the kernels that are already installed. If you have created a new conda environment in Python (2 or 3) these will show up her as well.

To select your environment, click the "new" button and select the relevant kernel.

### Database

The server has a MySQL database running. Ask the administrator for a username and password. Access the database using your preferred method. For example, through ??? in R, or through sqlalchemy in Python.
