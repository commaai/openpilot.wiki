# System Requirements

openpilot is developed and tested on **Ubuntu 24.04** with [modern hardware](#Hardware), which is the primary development target aside from the [supported embedded hardware](https://comma.ai/shop/comma-3x).

Most of openpilot should work natively on macOS. On Windows you can use WSL2 for a nearly native Ubuntu experience [with some exceptions](WSL). Running natively on any other system is not currently recommended and will likely require modifications.

If you want to run the actual model during development you will also need a GPU with openCL support. Nvidia is used for development and is known to work provided the [CUDA](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=WSL-Ubuntu&target_version=2.0&target_type=deb_network) and [CUDNN](https://developer.nvidia.com/cudnn-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=24.04&target_type=deb_local) drivers are installed prior to [setup](https://github.com/commaai/openpilot/tree/master/tools#native-setup-on-ubuntu-2404-and-macos).

## Hardware

Processors manufactured prior to 2018 are [unable to run the driving model](https://github.com/commaai/openpilot/issues/34313) without modification of the [Acados](https://docs.acados.org/) dependency.
