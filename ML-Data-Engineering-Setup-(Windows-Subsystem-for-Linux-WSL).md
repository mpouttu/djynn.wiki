Since Apple decided to go back to their walled garden CPU hardware for Macs it seems that Microsoft WSL seems a better choice for development environment for local jupyter notebook based deep learning and data engineering. Raw WSL seems to use less memory than docker which will help larger use cases. These instructions can be used to set up a docker environment as well.


`sudo apt update`
`# download and install conda`
`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`
`bash Miniconda3-latest-Linux-x86_64.sh`
`conda update -n base conda`
`# super important to use libmamba solver later complex ML packages will take forever solving without it`
`conda install -n base conda-libmamba-solver`
`conda config --set solver libmamba`
`# create conda 3.7 env and install jupyter `
`conda create --name jupyter python=3.7 -y`
`conda activate jupyter`
`conda install -c conda-forge jupyterlab -y`
`# install pytorch and some dependent libs`
`conda install pytorch torchvision torchaudio pytorch-cuda -c pytorch -c nvidia -y`
`conda install numpy pandas tensorboard matplotlib tqdm pyyaml -y`
`conda install torch-directml -y`
`pip install torch-directml`
`# install jdk and pycharm`
`sudo apt-get install openjdk-11-jdk`
`sudo snap install pycharm-community --classic`


