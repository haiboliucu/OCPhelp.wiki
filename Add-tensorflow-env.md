cd ~
conda create -n tfpy3 python=3.5 tensorflow ipython
source activate tensorflowproject
pip install ipykernel
python -m ipykernel install --user --name tfpy3 --display-name "Tensorflow1.6 Python3.5"
