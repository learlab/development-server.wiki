# Learlab Development Server
The server is a Dell 7920 tower located in One Magnolia Circle, Room 226

Before preceding, you might consider reading some advice for scientific computing:
* [Good Enough Practices in Scientific Computing](http://swcarpentry.github.io/good-enough-practices-in-scientific-computing/)
* [Good Research Code](https://goodresearch.dev/pipelines.html)

## Accessing the Server
[http://selnx-47ymrt3.vuds.vanderbilt.edu](http://selnx-47ymrt3.vuds.vanderbilt.edu)

This domain is only accessible on VuNet wifi or using the [Vanderbilt VPN](https://it.vanderbilt.edu/services/catalog/end-point_computing/network_access/remote-access/index.php).

## Logging in to the Server

Anyone can create an account, but an admin will need to activate the account once it has been created.

### Creating an Account
1. Go to [http://selnx-47ymrt3.vuds.vanderbilt.edu](http://selnx-47ymrt3.vuds.vanderbilt.edu)
2. Click on 'sign up to create a new user'
![image](https://user-images.githubusercontent.com/82518780/217619513-0793440e-e470-441c-b65c-fc55c882faf2.png)
3. Enter a username, email address, and password.
4. Contact an administrator so they can approve your account. (This can also be done before creating the account)
5. Go back to [http://selnx-47ymrt3.vuds.vanderbilt.edu](http://selnx-47ymrt3.vuds.vanderbilt.edu)
6. Sign in

Administrators can approve an account at the [/hub/authorize location](http://selnx-47ymrt3.vuds.vanderbilt.edu/hub/authorize)

## Server Options (choosing an instance)
* Standard - use this for JupyterLab.
* RStudio - use this for RStudio.
    * The RStudio interface does not provide a button to get back to JupyterHub.
    * You can always use this URL if you need to switch to a different instance: [http://selnx-47ymrt3.vuds.vanderbilt.edu/hub/home](http://selnx-47ymrt3.vuds.vanderbilt.edu/hub/home)
* GPU - use this if you need a GPU.
    * There are three GPUs
    * Please remember to stop your server when you are done using CUDA:
        * “File” → “Hub Control Panel” → “Stop My Server”
    * If you try to use the GPU while all three are already in use, you will hit a resource allocation error. Get on [Slack](https://aloeinstitute.slack.com/archives/C04NT6BJDN0) to see if someone can free up a GPU for you.

## Packages
By default, packages will not persist across sessions. If you manually restart the server or it stops for some other reason, your installed packages will be lost. See the environments section for details on creating a custom, persistent Conda environment.

The default environment comes preloaded with spaCy, PyTorch, Spark, NLTK, and some other useful stuff. See the Appendix for details on reproducing the default environment.

You also have passwordless sudo for installing packages with apt. Only use sudo when necessary, you won’t need this often.

## Virtual Environments

While it is fine to use the default environment, any packages you install will be lost across sessions. It is good practice to use virtual environments to have more control over your packages. As a bonus, your virtual environments will persist across sessions!

You can create an environment named MY_ENV_NAME by cloning the base environment. 

If you would prefer to start an environment from scratch, please note that all Python environments should include the package ipykernel. Additional packages are separated by a space:

`conda create -n MY_ENV_NAME --clone base`

`conda create -n MY_ENV_NAME ipykernel scipy`

If you included ipykernel in your environment specification, the environment should now be available in the list of kernels in the JupyterLab interface. It will also persist across sessions, because it is stored under /home/jovyan/conda_envs (persistent), whereas the default environment is stored in /opt/conda (ephemeral).

Rather than the usual (conda activate MY_ENV_NAME), you will need to run source activate:

`source activate MY_ENV_NAME`	

While possible, it is not simple to persist system installations across sessions (anything you install using sudo apt-get). You can check if a Conda package exists for your software. If there is a need for a package that must be installed with apt-get, please contact a server administrator. They will likely want to update the Docker image to include your required system package, which will then be available to all users.

## Virtual Environments in R

This topic is a work in progress. I (Langdon) suspect that the best approach will be to use Conda for virtual environments in RStudio, but there are some caveats. I am currently testing this out, and will update this section if the workflow seems suitable. In the meantime, some helpful suggestions can be found [here](https://community.rstudio.com/t/why-not-r-via-conda/9438/4).

## Custom Python Modules/Scripts
Some users have written Python scripts that are shared in ~/active-projects/scripts/

To use these scripts, first ensure that build-tools was installed. You can run `conda install conda-build`. 

Then, run `conda-develop ~/shared/scripts/MODULE_NAME` from within a Conda environment and you will be able to import that module from within the Conda environment where it was installed.

## File System
⚠️ **THERE IS NO BACKUP. MAKE YOUR OWN BACKUPS.** ⚠️ 

The file system is accessible through your Jupyter server.

When you login, you will have a personal, persistent filesystem. You will also have “active-projects” and “project-archive” directories.

* Use your home folder for active projects. This appears as / in the JupyterLab interface, but the full path is /home/jovyan/work/. It is limited to 50GiB.

* Use /home/jovyan/work/active-projects/ for collaborative projects and shared resources. Limited to 3,700GiB shared between everyone. Use descriptive names!
> ⚠️ **ANYONE CAN DELETE ANY SHARED FILES PERMANENTLY (EVEN BY MISTAKE)** ⚠️ 

* Use the /home/jovyan/work/project-archive/ folder for inactive/completed projects. This is 3,700GiB shared between everyone. Use descriptive names.
> ⚠️ **ANYONE CAN DELETE ANY SHARED FILES PERMANENTLY (EVEN BY MISTAKE)** ⚠️ 

### Proposed file structure when moving projects into project-archive is the following:
* ISO_8601_project_name

“Project” can be a specific set of research questions pertaining to a single manuscript, but it might also be a dataset or narrow line of inquiry that could lead to multiple manuscripts. Use descriptive filenames.
   * ISO date format should reflect the time that the folder was moved to long-term storage, expressed as YYYY_MM_DD
   * /data
      * Raw text data
      * Non-destructively pre-processed data (.spacy files)
   * /bin
      * Canonically used for compiled code
      * In-house scripts and downloaded models can go here
   * /results
      * intermediate data as a result of cleaning or processing steps
      * publication-ready figures, tables
   * /src
      * all code written for the project including .ipynb files
   * /doc
      * documentation of source code
      * files related to manuscripts

⚠️ **THERE IS NO BACKUP. MAKE YOUR OWN BACKUPS.** ⚠️ 

Please be sure to backup all your important files to the cloud and/or your personal computer on a regular basis.

## Version Control
Your JupyterLab instance comes with a Git extension and Github CLI installed. But first, you will need to link the JupyterLab instance to a Github account.

From within Jupyter, open a terminal and run `gh auth login`.
	
Follow the prompts, as shown below.
1. What account do you want to log into? --> Github.com
2. What is your preferred protocol for Git operations? --> HTTPS
3. Authenticate Git with your GitHub credentials? --> Yes
4. How would you like to authenticate GitHub CLI? --> Login with a web browser
    1. Copy your one-time password (OTP).
    2. GitHub CLI will fail to open a browser for you, so you will need to navigate to [https://github.com/login/device](https://github.com/login/device) on your own.
    3. Paste your one-time password (OTP).

In addition to authorizing your Github account, you will want to specify your identity with git:

`git config --global user.name "Your Name"`

`git config --global user.email "youremail@yourdomain.com"`

You can use the graphic interface for Git that has been pre-installed to JupyterHub, or you can continue to use the CLI. I find that the GUI is a nice reminder to make frequent commits.

### Additional Tips:
* Set the default branch to “main” instead of “master”:
   * git config --global init.defaultBranch main
* You should probably change the “simplestaging” value to “true” in the Git extension settings.

# Appendix
## Example Environment
These are the commands I would use to create a basic, GPU-powered NLP environment called “spacy-cuda”. This is more-or-less equivalent to the base environment that is available without any configuration. Tested 07-10-2022.

`conda create -n spacy-cuda ipykernel spacy`

`conda activate spacy-cuda`

`conda install pytorch cudatoolkit=11.6 -c pytorch -c conda-forge`

`conda install cupy`

`python -m spacy download en_core_web_trf`

The logic here is basically to let PyTorch, through its pytorch conda channel, handle the extremely error-prone cudatoolkit installation. Only once cuda has been installed do we install cupy, which is a dependency of spacy-transformers. Then, we download a transformer-based spaCy model. spaCy will quietly use pip to install remaining dependencies, such as Huggingface Transformers.

## Running a Webapp from Jupyterhub
Thanks to jupyter-server-proxy, you can run webapps from within JupyterHub. These webapps will be made available at `/user/USER_NAME/proxy/PORT_NUMBER/`

For example, Streamlit will by default listen on port 8501. A user (USER_NAME) can access a running Streamlit app at

`http://selnx-47ymrt3.vuds.vanderbilt.edu/user/USER_NAME/proxy/8501/`