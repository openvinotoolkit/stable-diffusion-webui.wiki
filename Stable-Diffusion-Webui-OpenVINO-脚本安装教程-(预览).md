# Stable Diffusion Webui + Intel OpenVINO 加速脚本 (预览版）

Stable Diffusion Webui 现在可以使用Intel® Distribution of OpenVINO™ 在Intel CPU和GPU（集成和独立显卡）等硬件上运行。这是一个正在开发中的项目，我们热烈欢迎社区提供反馈与支持。


## 重要注意事项

为了能在Windows上获得最佳性能， 请按以下步骤运行 `webui-user.bat`

* 以管理员身份启动命令提示符。
* cd `stable-diffusion-webui`
* `.\webui-user.bat`

以下的一些功能在OpenVINO加速脚本中尚不支持：

* hires fix
* custom scripts
* SD v1.5 768x768 (目前已修复, 等待OpenVINO 更新)

## 安装说明

Windows:

* 下载并安装 [git](https://github.com/git-for-windows/git/releases/download/v2.39.2.windows.1/Git-2.39.2-64-bit.exe) 和 [Python 3.10.6](https://www.python.org/ftp/python/3.10.6/python-3.10.6-amd64.exe) (勾上 **Add to PATH**) 

```bat
git clone https://github.com/openvinotoolkit/stable-diffusion-webui.git
cd stable-diffusion-webui
```

* [从此处](https://download.pytorch.org/whl/nightly/cpu/torch-2.1.0.dev20230713%2Bcpu-cp310-cp310-win_amd64.whl) 下载经过验证的PyTorch预览版（2.1.0.dev20230713），并将其放入`stable-diffusion-webui`目录。
* 在`stable-diffusion-webui`目录中，运行`first-time-runner.bat`。
* 安装完成后，运行`torch-install.bat`。
* 在所有WebUI环境条件安装完成后，启动管理员命令提示符并cd到`stable-diffusion-webui`目录。
* 运行`webui-user.bat`。
* 按照[此处的说明](https://github.com/openvinotoolkit/stable-diffusion-webui/wiki/Custom-Scripts#accelerate-with-openvino)使用OpenVINO的自定义脚本。




PyTorch 目前在Windows上尚未官方支持torch.compile。然而，以下方法可以在Windows上利用该功能（或使用torch-install.bat 自动更改`eval_frames.py`文件 ）：
* [从此处](https://download.pytorch.org/whl/nightly/cpu/torch-2.1.0.dev20230713%2Bcpu-cp310-cp310-win_amd64.whl) 下载经过验证的PyTorch预览版（2.1.0.dev20230713）
* 更新文件venv/Lib/site-packages/torch/_dynamo/eval_frames.py。
* 找到名为check_if_dynamo_supported()的函数，位于该函数的前两行注释掉。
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
 


## 已知问题
将采样方法更改为DPM++或Karras方法会重新编译模型，因为它对图表进行了修改。建议在性能测量中排除首次生成图像所需的时间。
目前，Regular Stable Diffusion 2.1在独显上存在已知问题。建议使用Stable Diffusion 2.1-base版本。
