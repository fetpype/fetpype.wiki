If you try to install fetpype at the AMU Mesocenter, you may encounter errors with the GCC compiler when installing the packages.
Below is a list of virtual environments, with specific versions of packages and Python, that will allow you to install fetpype:

* With [Miniforge3](https://github.com/conda-forge/miniforge) 26.3.2-3: ```conda create -n fetpype python=3.9 pandas=1.5```


Then, once you have activated your virtual environment, you should be able to install fetpype with the command ```pip install -e . ```

NB: The list is not exhaustive, newer versions of packages or Python may work but was not tested.