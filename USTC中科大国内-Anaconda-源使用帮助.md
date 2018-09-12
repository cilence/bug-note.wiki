地址
https://mirrors.ustc.edu.cn/anaconda/

说明
Anaconda 仓库镜像

使用说明
Anaconda 安装包可以在 https://mirrors.ustc.edu.cn/anaconda/archive/ 下载。

Miniconda 安装包可以在 https://mirrors.ustc.edu.cn/anaconda/miniconda/ 下载。

添加USTC仓库镜像（划重点）：
%%%%运行一下三行代码即可更换为USTC镜像源%%%%%%
conda config --add channels https://mirrors.ustc.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.ustc.edu.cn/anaconda/pkgs/main/
conda config --set show_channel_urls yes
Conda 附加库:

Conda Forge

conda config --add channels https://mirrors.ustc.edu.cn/anaconda/cloud/conda-forge/
msys2

conda config --add channels https://mirrors.ustc.edu.cn/anaconda/cloud/msys2/
bioconda

conda config --add channels https://mirrors.ustc.edu.cn/anaconda/cloud/bioconda/
menpo

conda config --add channels https://mirrors.ustc.edu.cn/anaconda/cloud/menpo/