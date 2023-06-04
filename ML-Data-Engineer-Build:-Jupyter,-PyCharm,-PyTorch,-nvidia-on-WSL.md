Since Apple decided go with M1 and M2 CPU hardware rather commodity Intel processors for Macs it seems that Microsoft WSL seems a better choice for development environment for local jupyter notebook based deep learning and data engineering than Mac. Especially when your deployment environment is most likely Intel Linux anyway. Raw WSL also seems to use less memory than docker which will help larger use cases. WSL2 also cleans up after itself automatically when you switch tasks and pulls resources only when needed which is super handy. It makes Linux more like an integral part of Windows rather than a separate VM. These instructions could be used to set up a docker environment as well, but docker seems pointless when using WSL directly. WSL even allows X11 apps to run native on Windows.

## Install WSL Ubuntu
The first step is to use a Windows Command Prompt to run the installer for Windows System for Linux (WSL) then follow the default prompts and create the Ubuntu WSL instance and create your user.

To start the install, click the Start menu then type "cmd", and run the following command on Windows Command Prompt:
```shell
wsl --install
```

## Package Installs After Linux Install
After the few minute install process, an "Ubuntu" window will popup now you can run the commands below within the WSL Ubuntu environment, I also recommend right clicking and pinning the Ubuntu icon to the start menu as you will be using it a lot:
```shell
# update packages
sudo apt update

# install conda and follow the prompts
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh
bash ~/miniconda.sh

# add libmamba to conda to make the solver run well with complex ML packages
conda update -n base conda -y
conda install -n base conda-libmamba-solver -y
conda config --set solver libmamba

# create juypter conda env with jupyterlab
conda create --name jupyter python=3.7 -y
conda activate jupyter
conda install -c conda-forge jupyterlab -y

# install pytorch and some related dependencies + hardware acceleration
conda install pytorch cpuonly torchvision torchaudio pytorch-cuda -c pytorch -c nvidia -y
conda install numpy pandas tensorboard matplotlib tqdm pyyaml -y
pip install torch-directml

# install jdk and pycharm (this will install an efficient unix based pycharm)
sudo apt-get install openjdk-11-jdk -y
sudo snap install pycharm-community --classic
```

## Testing Jupyter
If it is not already active, activate the conda jupyter environment we created earlier, then run jupyter lab:
```shell
conda activate jupyter
jupyter lab
```
When the script finishes starting the last message in the window will look like this:
```shell
    Or copy and paste one of these URLs:
        http://localhost:8888/lab?token=blablabla
```
Copy the URL into your browser window to use JupyterLab. 

## Testing PyTorch with nvidia GPU acceleration
Run python, then paste the following script:
```python
import torch
import torch_directml
dm = torch_directml.device()
tensor1 = torch.tensor([1]).to(dm)
tensor2 = torch.tensor([2]).to(dm)
dm_algebra = tensor1 + tensor2
dm_algebra.item()
```
You should see a result that displays a sum of 3 on the last line similar to the following, this indicates all is well:
```shell
>>> import torch_directml
>>> dml = torch_directml.device()
>>> tensor1 = torch.tensor([1]).to(dml) # Note that dml is a variable, not a string!
>>> tensor2 = torch.tensor([2]).to(dml)
>>> dml_algebra = tensor1 + tensor2
>>> dml_algebra.item()
3
```

## Testing PyCharm
Yes with the newest version of WSL you can run any Ubuntu GUI app natively. It is fast and memory efficient compared to docker. To run the PyCharm version you just installed, just execute:
```shell
pycharm-community
```

## Additional Resources
Please see the Microsoft [PyTorch WSL Installation Guide](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-pytorch-wsl) for more examples and also if you want the [TensorFlow Installation Guide](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-tensorflow-plugin) is also available with some instructions for WSI.
