#jupyter设置
1. env创建环境
source /home/python/juper_env/bin/activate

2. jupyter安装
    a. 基本安装
          安装：http://mindonmind.github.io/2013/02/08/ipython-notebook-interactive-computing-new-era/ 
     b. 插件安装
文档：
https://www.zybuluo.com/hanxiaoyang/note/534296

 cd /home/
jupyter contrib nbextension install --user
jupyter nbextension enable codefolding/main
jupyter nbextension enable vim_binding/vim_binding
jupyter-notebook &

vimbind插件： https://github.com/rainyear/lolita/issues/25

nbextensions安装：https://github.com/ipython-contrib/jupyter_contrib_nbextensions

3. 快捷键
http://blog.csdn.net/lawme/article/details/51034543
http://opus.konghy.cn/ipynb/jupyter-notebook-keyboard-shortcut.html

4. 基本配置：
基本配置：http://mindonmind.github.io/2013/02/08/ipython-notebook-interactive-computing-new-era/ 
ipython_notebook_config.py  配置文件
 c = get_config()
c.IPKernerlApp.pylab = 'inline'
c.IPKernerlApp.matplotlib = 'inline'
c.NotebookApp.ip = '*'
c.NotebookApp.open_browser = False
c.NotebookApp.certfile = u'/home/python/ipython/mycert.pem'
c.NotebookApp.password = u'sha1:029bee6e53c4:872e7ec3364935def6f4d30bef6558d7e84daa21'
c.NotebookManager.notebook_dir = u'/home/python/ipython'
c.NotebookApp.port = 9999

5.  kernel安装：


6. markdown的使用：
图像插入，公式


如何查找，打开

使用mkdoc的方法建立索引
http://markdown-docs-zh.readthedocs.io/zh_CN/latest/user-guide/configuration/



markdown使用方法：
https://www.zhihu.com/question/20409634
nbviewer：
http://nbviewer.jupyter.org/