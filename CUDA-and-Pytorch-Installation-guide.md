1. Ensure python3 is installed an pip is up to date

	```bash
	which python3
	pip3 install --upgrade pip
	```

2. Ensure right CUDA versions are installed. The output should specify CUDA-version, driver version, etc. This just tells you what the most latest version of CUDA compatible with your system is. Let's install the latest CUDA version
	``` bash
	nvidia-smi
	```

installation steps from https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html
```bash
	uname -m && cat /etc/*release    # 
	uname -r        # What kernel verison you are running
	gcc --version   # output version of C compiler
```

Depending on what your cuda version says, 
- if 10
	```bash
	wget https://developer.download.nvidia.com/compute/cuda/repos/debian10/x86_64/cuda-keyring_1.1-1_all.deb
	sudo dpkg -i cuda-keyring_1.1-1_all.deb
	sudo add-apt-repository contrib
	sudo apt-get updatesudo apt-get -y install cuda
	```

- if 11
	```bash
	wget https://developer.download.nvidia.com/compute/cuda/repos/debian11/x86_64/cuda-keyring_1.1-1_all.deb
	sudo dpkg -i cuda-keyring_1.1-1_all.deb
	sudo add-apt-repository contrib
	sudo apt-get update
	sudo apt-get -y install cuda
	```

3. Install cudnn
	1. https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html

4. Time for Pytorch: https://pytorch.org/get-started/locally/
	1. I do a pip install for the entire computer to make it easier but anaconda works just as well. 

5. ***VERIFICATION***
	```python3
	import torch
	torch.cuda.is_available()
	torch.cuda.device_count()
	torch.cuda.current_device()
	```