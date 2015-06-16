This guide describes how to set up your system and GPU for neural network development using the Blocks/Theano and Caffe libraries.

### Useful Resources
[NVIDIA CUDA Documentation](http://docs.nvidia.com/cuda/index.html)  
[Blocks](http://blocks.readthedocs.org/en/latest/index.html)  
[Theano](http://deeplearning.net/software/theano/index.html)  
[Caffe](http://caffe.berkeleyvision.org/)  
[Blocks Forums](https://groups.google.com/forum/#!forum/blocks-users)  
[Theano Forums](https://groups.google.com/forum/#!forum/theano-users)  
[Caffe Forums](https://groups.google.com/forum/#!forum/caffe-users)  


# GPU Drivers
Training neural networks is hard work: you definitely want to let your GPU do the heavy lifting. This section describes how to upgrade your GPU drivers to the latest stable release which works with both of the neural network libraries described below.

### Do you have a CUDA compatible GPU?
Check whether your system has an NVIDIA GPU from the command line:  
`$ lspci | grep VGA`

This will display which GPU is installed. Make sure it is CUDA compatible by verifying that it's listed somewhere here:
[CUDA compatible NVIDIA GPUs](https://developer.nvidia.com/cuda-gpus)

### Upgrading Drivers
Warning: The following section requires sudo access, and is based on documentation provided by NVIDIA. Refer to this link for more specific info:
[CUDA Getting Started](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/index.html)

First, check which version of the drivers you currently have. The 311.* series of drivers may be installed by default, in which case you will need to upgrade to the current set of drivers.  
`$ nvidia-smi`

We upgrade the CUDA and GPU drivers using apt-get. First, download the 
[Ubuntu CUDA Network Installer](https://developer.nvidia.com/cuda-downloads) to disk, and install the cuda repository:  
`$ sudo dpkg -i cuda-repo-<distro>_<version>_<architecture>.deb`

Update your repository cache:  
`$ sudo apt-get update`

Upgrade your cuda drivers:  
`$ sudo apt-get install cuda-drivers`

Install the cuda toolkit:  
`$ sudo apt-get install cuda`

Update your $HOME/.bashrc file to contain the following environment variables:  
`export PATH=/usr/local/cuda-7.0/bin:$PATH`  
`export LD_LIBRARY_PATH=/usr/local/cuda-7.0/lib64:$LD_LIBRARY_PATH`

Verify that the Driver Version listed in the nvidia-smi output has changed to the current driver. You may need to reboot the system.

# Blocks and Theano
Fortunately, the Theano and Blocks libraries can be installed entirely within a virtual environment. This section describes how to install Blocks/Theano into an anaconda environment.

### Miniconda
Download the miniconda bash install script from [here](http://conda.pydata.org/miniconda.html), and run it. Once finished with the install, create a new environment for blocks/theano:  
`$ conda create -n myenv python=2.7`

Activate your new environment and install dependencies:  
`$ source activate myenv`  
`$ conda install hdf5 scipy h5py`  

You may want to add this variable to your $HOME/.bashrc file:  
`export HDF5_DIR=/path/to/your/new/conda/env/include/`

### Theano
From your conda shell, install the bleeding-edge Theano:  
`$ pip install --no-deps git+git://github.com/Theano/Theano.git`

### Blocks
Fork and locally clone Blocks as described in their [documentation](http://blocks.readthedocs.org/en/latest/setup.html)

From the same terminal where you activated your conda environment, install Blocks locally:  
`$ pip install -e git+git@github.com:USER/blocks.git#egg=blocks[test,docs] --src=$HOME \
  -r https://raw.githubusercontent.com/mila-udem/blocks/master/requirements.txt`

Set up an env variable for FUEL (Block's data library):  
`export FUEL_DATA_PATH=/path/to/your/data/folder/`

For real time plotting, you may want to install bokeh:  
`conda install bokeh`

# Caffe
Caffe uses several dependencies that are not available for the anaconda virtual env, so the following section describes how to set up Caffe on your system and assumes you have sudo access. The instructions are based on the [Ubuntu Installation](http://caffe.berkeleyvision.org/install_apt.html) documentation.

### Dependencies
All of the dependencies can be installed using apt-get:  
`$ sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev libatlas-base-dev python-dev libgflags-dev libgoogle-glog-dev liblmdb-dev protobuf-compiler`

Now locally clone Caffe directly from the github site:  
`$ git clone https://github.com/BVLC/caffe.git`

### Building Caffe
Create a copy of the Makefile.config.example file. Unless you have a specific virtual env set up for your python dependencies, or want to compile Caffe to use cuDNN, you should not need to edit it. See the [installation docs](http://caffe.berkeleyvision.org/installation.html) for details.

Make Caffe using, say, 8 threads for faster compilation:  
`make all -j8`  

Ensure all the tests pass:
`make test`  
`make runtest`

Add the built caffe binaries to your $PATH for ease of access:  
`export PATH=/path/to/caffe/build/tools:$PATH`



