# Get started with Jupyter 

**Windows:**    
[Установка Python на Windows](https://pythonworld.ru/osnovy/skachat-python.html)    
[Установка Anaconda на Windows](https://conda.io/docs/user-guide/install/windows.html)    
[Установка Tensorflow на Windows](https://www.tensorflow.org/install/install_windows)    
[Установка Gephi на Windows](https://gephi.org/users/install/)    

Open Anaconda -> Anaconda Prompt: 
```
conda install jupyter 
jupyter notebook 
```
Opens authomatically, but in Conda the following message appears:    
```
Copy/paste this URL into your browser when you connect for the first time, to login with a token: http://localhost:8888/?token=ffdb0a2b3fe78de561749826d9e445525f7dd8d55815c5b8&token=ffdb0a2b3fe78de561749826d9e445525f7dd8d55815c5b8[I 11:24:46.693 NotebookApp] Accepting one-time-token-authenticated connection from ::1
``` 
If not opened, you just copy the link and go to browser. Then you choose your repository. My Crome does not proceed the files fast, and that's why I open them in Mozilla Firefox.    

**If you have several Pythons on your computer:**    
Make sure you have ipykernel installed and use ipython kernel install to drop the kernelspec in the right location for python2. Then ipython3 kernel install for Python3. Now you should be able to chose between the 2 kernels regardless of whether you use jupyter notebook, ipython notebook or ipython3 notebook (the later two are deprecated). [Link](https://stackoverflow.com/questions/28831854/how-do-i-add-python3-kernel-to-jupyter-ipython?answertab=votes#tab-top)

How to check it: 
```
import sys
!{sys.executable} --version
Python 3.6.6

import sys
! python --version
Python 2.7.15 :: Anaconda, Inc.
```

[Welcome to Jupyter](https://mybinder.org/v2/gh/ipython/ipython-in-depth/master?filepath=binder/Index.ipynb)    