The following instructions are written for a Windows environment but should be extremely similar for Linux or OS X.

1. Clone repo to PC.  If you don't have git installed, you can get it [here](https://git-scm.com/).
   ```shell script
   git clone https://github.com/daniel-fudge/DRL-Portfolio-Optimization.git
   ```

1. Install [Anaconda3](https://www.anaconda.com/distribution/).

1. Create a virtual environment.  Please see this [site](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for more conda environment information.  Also we are creating a ipython kernel named `conda_pytorch_p36` to match the AWS kernel name.  This simply eliminates the need to select the AWS kernel when opening the notebook on AWS SageMaker.
   ```shell script
   conda update conda
   conda create -n pytorch_p36 python=3.6.5 
   conda activate pytorch_p36
   conda install ipykernel
   conda install jupyter
   conda install matplotlib
   conda install pandas
   conda install pandas-datareader
   conda install pytorch
   conda install pyyaml
   conda install scikit-learn
   conda install seaborn
   pip install sagemarker
   ipython kernel install --name=conda_pytorch_p36
   ```
   
1. Activate the virtual environment if not already activated.  Note the above steps only need to be executed once.  After initial setup you can start at this step.
   ```shell script
   conda activate pytorch_p36
   ```

1. Launch Jupyter.
   ```shell script
   cd DRL-Portfolio-Optimization
   jupyter notebook
   ```

1. Open the desired notebook.

1. Read and/or run the cells at your leisure!!  :)
