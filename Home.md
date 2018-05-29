1. copy script to home:
 scp haibo@byrd:/home/pangeo/Miniconda3-latest-Linux-x86_64.sh .
2. run the shell script to install miniconda (use defaults/yes):
 ./Miniconda3-latest-Linux-x86_64.sh
3. activate new path
 source ~/.bashrc 
4. update conda
 conda update -n base conda
5. set up your notebook environment: (see Managing Environments)
 scp haibo@byrd:/home/pangeo/pangeo_environment.yml .
 conda env create -f pangeo_environment.yml
6. set up notebook server: (see Managing Packages for more information. 
 source activate pangeo 
 jupyter lab --generate-config    # creates a file called .jupyter/jupyter_notebook_config.py                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
7. edit your .jupyter/jupyter_notebook_config.py add the following lines, just after the corresponding default line:
c.NotebookApp.ip = 'byrd.ldeo.columbia.edu'
c.NotebookApp.open_browser = False
c.NotebookApp.password = 'your_hashed_password' #from notebook.auth import passwd; passwd()
c.NotebookApp.port = xxxx

 emacs /home/haibo/.jupyter/jupyter_notebook_config.py
 
 1080  jupyter lab --no-browser --ip=blanton.ldeo.columbia.edu --port 9914
 1081  bg
 1082  disown
