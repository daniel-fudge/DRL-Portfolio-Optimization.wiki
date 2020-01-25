1. Clone repo to PC.
   ```shell script
   git clone https://github.com/daniel-fudge/dlnd-DCGAN-Face-Generation.git
   ```

1. Download [processed-celeba-small.zip](https://s3.amazonaws.com/video.udacity-data.com/topher/2018/November/5be7eb6f_processed-celeba-small/processed-celeba-small.zip) 
and unzip into dlnd-DCGAN-Face-Generation folder.

1. [OPTIONAL] Delete the zip file and any miscellaneous OS X files or folders such as `__MACOSX` or `.DS_Store`.  

1. [OPTIONAL] Install [Anaconda3](https://www.anaconda.com/distribution/).

1. [OPTIONAL] Create a virtual environment.
   ```shell script
   conda update conda
   conda create -n pytorch_p36 python=3.7 
   conda activate pytorch_p36
   conda install pytorch
   conda install -c pytorch torchvision
   conda install opencv
   conda install matplotlib
   conda install tqdm
   ```
   
1. [OPTIONAL] Activate the virtual environment.
   ```shell script
   conda activate pytorch_p36
   ```

1. Launch Jupyter.
   ```shell script
   cd dlnd-DCGAN-Face-Generation
   jupyter notebook
   ```

1. Open [dlnd_face_generation.ipynb](dlnd_face_generation.ipynb).

1. Read and/or run the cells at your leisure!!  :)
