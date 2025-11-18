# Installation for IA

## Prerequisites: install the NVIDIA driver

Ubuntu 22.04, as mentionned on the [NVIDIA documentation](https://docs.nvidia.com/dgx/dgx-os-6-user-guide/introduction.html).

See https://docs.nvidia.com/dgx/dgx-os-6-user-guide/installing_on_ubuntu.html

	curl https://repo.download.nvidia.com/baseos/ubuntu/jammy/dgx-repo-files.tgz | sudo tar xzf - -C /
	sudo apt update
	sudo apt upgrade
	sudo apt install -y dgx1-system-configurations dgx1-system-tools dgx1-system-tools-extra
	sudo reboot
	sudo apt install -y linux-tools-nvidia
	sudo apt install -y nvidia-peermem-loader
	sudo apt update
	sudo apt list nvidia-driver*server
	sudo apt update
	sudo apt install -y linux-nvidia
	sudo reboot

	sudo apt install -y nvidia-driver-570-server linux-modules-nvidia-570-server-nvidia libnvidia-nscq-570 nvidia-modprobe nv-persistence-mode
	sudo dpkg --list datacenter-gpu-manager &> /dev/null && sudo apt purge --yes datacenter-gpu-manager
	sudo dpkg --list datacenter-gpu-manager-config &> /dev/null && sudo apt purge --yes datacenter-gpu-manager-config
	sudo apt-get update
	CUDA_VERSION=$(nvidia-smi | sed -E -n 's/.*CUDA Version: ([0-9]+)[.].*/\1/p')
	echo $CUDA_VERSION
	sudo apt-get install --yes --install-recommends datacenter-gpu-manager-4-cuda${CUDA_VERSION}
	sudo systemctl --now enable nvidia-dcgm
	sudo systemctl status nvidia-dcgm
	dcgmi discovery -l
	sudo systemctl enable nvidia-persistenced nvidia-dcgm
	sudo reboot
	nvidia-smi

Configuration:

```
dev@focus:~$ nvidia-smi
Tue Jun  3 19:39:27 2025
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 570.86.15              Driver Version: 570.86.15      CUDA Version: 12.8     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA RTX 2000 Ada Gene...    On  |   00000000:01:00.0 Off |                  Off |
| 30%   41C    P8              7W /   70W |       2MiB /  16380MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|  No running processes found                                                             |
+-----------------------------------------------------------------------------------------+
```

## Install "ollama"

Go to [Download Ollama](https://ollama.com/download/linux)

Install the IA:

	curl -fsSL https://ollama.com/install.sh | sh

> See [CLI commands](https://github.com/ollama/ollama)

**Pull a model**:

	ollama pull llama3.2

**Start a model** (will also pull the model):

	ollama run llama3.2

**Remove a model**:

	ollama rm llama3.2

**Pass the prompt as an argument**:

	ollama run llama3.2 "Summarize this file: $(cat README.md)"

**List models on your computer**:

	ollama list

**List which models are currently loaded**:

	ollama ps

**Stop a model**:

	ollama stop llama3.2

**Start Ollama**:

	ollama serve

**Check that the service is up**:

```
dev@focus:~$ systemctl status ollama
● ollama.service - Ollama Service
     Loaded: loaded (/etc/systemd/system/ollama.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2025-06-03 20:00:35 UTC; 8min ago
   Main PID: 4258 (ollama)
      Tasks: 13 (limit: 76505)
     Memory: 23.7M
        CPU: 200ms
     CGroup: /system.slice/ollama.service
             └─4258 /usr/local/bin/ollama serve
```

