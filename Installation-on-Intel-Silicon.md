# Stable Diffusion WebUI Support (Preview)

Stable Diffusion WebUI can now be run on hardware like Intel CPUs and GPUs (both integrated and discrete Graphics) with Intel® Distribution of OpenVINO™ toolkit. This is a preview support in active development and we actively welcome feedback and contributions from the community. 

## Important Notes

To achieve the best performance in WebUI on Windows, launch webui-user.bat using the following steps:
* Launch command prompt as administrator
* cd to stable-diffusion-webui directory
* run webui-user.bat 

Some features are not supported at the moment with OpenVINO acceleration script:
* Hires Fix
* Custom scripts
* 768x768 with SD v1.5

## Instructions to run WebUI with OpenVINO:

OpenVINO support is provided through a [custom script](https://github.com/openvinotoolkit/stable-diffusion-webui/blob/master/scripts/openvino_accelerate.py). The custom script uses PyTorch's torch.compile feature and HuggingFace Diffusers library for improved performance. Below are the instructions to get started:

* If you are familiar with the Automatic1111 workflow, use this [fork](https://github.com/openvinotoolkit/stable-diffusion-webui/tree/master) from OpenVINOToolKit instead of Automatic1111 and follow the [instructions](https://github.com/AUTOMATIC1111/stable-diffusion-webui#installation-and-running). Alternatively, follow the below instructions:

### Linux

```bash
# Make sure Python version is 3.10+
python -m venv sd_env
source sd_env/bin/activate
git clone https://github.com/openvinotoolkit/stable-diffusion-webui.git
cd stable-diffusion-webui

export PYTORCH_TRACING_MODE=TORCHFX
export COMMANDLINE_ARGS="--skip-torch-cuda-test --precision full --no-half --listen --share" 

# Launch the WebUI
./webui.sh 

```
* After launching the WebUI by running `./webui.sh`, Use the OpenVINO custom script by following the instructions [here](https://github.com/openvinotoolkit/stable-diffusion-webui/wiki/Custom-Scripts#accelerate-with-openvino)

### Windows

```bash
git clone https://github.com/openvinotoolkit/stable-diffusion-webui.git
cd stable-diffusion-webui
```
* In `stable-diffusion-webui` directory, update `webui-user.bat` file so it should look like below
```bat
@echo off

set PYTHON=
set GIT=
set VENV_DIR=
set COMMANDLINE_ARGS=--skip-torch-cuda-test --precision full --no-half
set PYTORCH_TRACING_MODE=TORCHFX

call webui.bat
```
* Launch the WebUI for the first time by running `webui-user.bat`. It should install the prerequisites.
* Once it is done installing all prerequisites, terminate WebUI using `CTRL+C`.
* Add `--skip-prepare-environment` argument to the COMMANDLINE_ARGS variable in `webui-user.bat` file. To access WebUI through a public URL from a remote machine, add additional arguments to COMMANDLINE_ARGS `"--listen --share"` 
* Install the additional prerequisites by following the instructions [here](#prerequisites)
* Launch the WebUI again by running `webui-user.bat`
* Use the OpenVINO custom script by following the instructions [here](https://github.com/openvinotoolkit/stable-diffusion-webui/wiki/Custom-Scripts#accelerate-with-openvino)

## Installation Instructions

### Prerequisites

#### PyTorch 
OpenVINO is integrated as a TorchDynamo backend in PyTorch and can be leveraged using "torch.compile". TorchDynamo is available from PyTorch 2.0 onwards.

##### Linux:
Install PyTorch from PyPi using `pip install torch`

##### Windows:
PyTorch doesn't support torch.compile officially on windows yet. However, the below workaround can be used to leverage torch.compile feature on windows:

* Install the validated PyTorch nightly wheel file (2.1.0.dev20230713) from [here](https://download.pytorch.org/whl/nightly/cpu/torch-2.1.0.dev20230713%2Bcpu-cp310-cp310-win_amd64.whl)
* Update the file at venv/Lib/site-packages/torch/_dynamo/eval_frames.py
* Find the function called "check_if_dynamo_supported()" which looks like this (line 484):
```bash 
def check_if_dynamo_supported():
    if sys.platform == "win32":
        raise RuntimeError("Windows not yet supported for torch.compile")
    if sys.version_info >= (3, 11):
        raise RuntimeError("Python 3.11+ not yet supported for torch.compile")
```
* Comment out the first two lines of this function. It should look like this:
``` bash 
def check_if_dynamo_supported():
    #if sys.platform == "win32":
    #    raise RuntimeError("Windows not yet supported for torch.compile")
    if sys.version_info >= (3, 11):
        `raise RuntimeError("Python 3.11+ not yet supported for torch.compile")
```
 
### Install OpenVINO:

#### Install from Pypi:
OpenVINO with torch.compile support is now available in preview in the OpenVINO prerelease package (version: **Add Version**). Download the prerelease package from [here](https://github.com/openvinotoolkit/openvino/releases). Install from Pypi using the command `pip install --pre openvino`

#### Build and install from source:
OpenVINO can also be built from source using the instructions provided [here](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build.md)

### Known Issues

* Changing the sampling method to DPM++ or Karras methods recompiles the model due to some modifications it makes to the graph. It is recommended to exclude the time for first image generation for any performance measurements
* [Stable Diffusion 1.5](https://huggingface.co/runwayml/stable-diffusion-v1-5) has known issues on discrete GPUs with resolutions larger than 728x728.
* Regular [Stable Diffusion 2.1](https://huggingface.co/stabilityai/stable-diffusion-2-1) has known issues on discrete GPUs at this time. Please use the [Stable Diffusion 2.1-base](https://huggingface.co/stabilityai/stable-diffusion-2-1-base) version instead.

