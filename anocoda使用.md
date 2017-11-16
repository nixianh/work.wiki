jupyter环境安装：
```
1. anocoda  下载，安装，

Python 2.7 version
bash Anaconda2-4.4.0-Linux-x86_64.sh

2. anocoda 参数配置

conda config --set ssl_verify False
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/

conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/msys2/
# 添加Anaconda的TUNA镜像
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
# TUNA的help中镜像地址加有引号，需要去掉

# 设置搜索时显示通道地址
conda config --set show_channel_urls yes
执行完上述命令后，会生成~/.condarc(Linux/Mac)或C:\Users\USER_NAME\.condarc文件，记录着我们对conda的配置，直接手动创建、编辑该文件是相同的效果。
https://mirror.tuna.tsinghua.edu.cn/help/anaconda/

3.安装python3, 以及 anocoda  配套软件

conda create -n python35 python=3.5 anaconda
source activate python34          ---进入环境
source deactivate python34            ---退出环境

4. jupyter设置环境设置
http://mindonmind.github.io/2013/02/08/ipython-notebook-interactive-computing-new-era/
#jupyter环境变量设置
export JUPYTER_CONFIG_DIR=/home/hua/jupyter_env/python35/config   
export JUPYTER_PATH=/home/hua/jupyter_env/python35/data
export JUPYTER_RUNTIME_DIR=/home/hua/jupyter_env/python35/runtime

jupyter --paths   #查看目录信息
https://jupyter.readthedocs.io/en/latest/projects/jupyter-directories.html     #官网信息

jupyter notebook --generate-config

(python35) hua@hua-virtual-machine:~/jupyter_env/python35$ cat config/jupyter_notebook_config.py
# Configuration file for jupyter-notebook.
c.IPKernerlApp.pylab = 'inline'
c.IPKernerlApp.matplotlib = 'inline'
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
c.NotebookApp.certfile = u'/home/hua/jupyter_env/python35/mycert.pem'
c.NotebookApp.password = u'sha1:053d1c445e10:b3650c97f38d21e4b9c62381c72b005d66959d6b'
c.NotebookManager.notebook_dir = u'/home/hua'
c.NotebookApp.port = 9998

5. jupyter_contrib_nbextensions使用---插件一
https://github.com/ipython-contrib/jupyter_contrib_nbextensions

conda install jupyter_contrib_nbextensions
配置：
#jupyter contrib nbextension install --sys-prefix
#jupyter nbextension enable codefolding/main
#jupyter nbextension enable vim_binding/vim_binding

6. 启动：
jupyter-notebook &


7. jupyter 插件二，多语言：
待分析
https://github.com/jupyter/jupyter/wiki/Jupyter-kernels




注：
export http_proxy=http://<proxy>:<port>
export https_proxy=http://<proxy>:<port>
sudo -E add-apt-repository ppa:linaro-maintainers/toolchain     ---sudo环境变量引入
```