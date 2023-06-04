Since Apple decided to go back to their walled garden CPU hardware for Macs it seems that Microsoft WSL seems a better choice for development environment for local jupyter notebook based deep learning and data engineering. Raw WSL seems to use less memory than docker which will help larger use cases. These instructions can be used to set up a docker environment as well.

```shell
sudo apt update

# install conda with libmamba solver
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
bash ~/miniconda.sh -b -p ~/miniconda
eval "$(~/miniconda/bin/conda shell.bash hook)"
conda update -n base conda
conda install -n base conda-libmamba-solver
conda config --set solver libmamba

# create juypter conda env with jupyterlab
conda create --name jupyter python=3.7 -y
conda activate jupyter
conda install -c conda-forge jupyterlab -y

# install pytorch and some related dependencies inc hardware acceleration
conda install pytorch torchvision torchaudio pytorch-cuda -c pytorch -c nvidia -y
conda install numpy pandas tensorboard matplotlib tqdm pyyaml -y
conda install torch-directml -y
pip install torch-directml -y

# install jdk and pycharm (this will run an efficient unix based pycharm)
sudo apt-get install openjdk-11-jdk -y
sudo snap install pycharm-community --classic


```


