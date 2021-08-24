* After [installing anaconda](https://github.com/GitDro/tech-tips/wiki/Anaconda-linux-install)
* [Auto-sklearn installation guide](https://automl.github.io/auto-sklearn/master/installation.html)
* note need to install compilers, and adding `conda-forge` to channels:

```
conda install gxx_linux-64 gcc_linux-64 swig

conda config --add channels conda-forge

conda config --set channel_priority strict

conda install auto-sklearn
```