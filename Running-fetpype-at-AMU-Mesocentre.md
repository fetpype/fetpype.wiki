If you try to install fetpype at the AMU Mesocenter, you may encounter errors with the GCC compiler when installing the packages.
Below is a list of virtual environments, with specific versions of packages and Python, that will allow you to install fetpype:

* With [Miniforge3](https://github.com/conda-forge/miniforge) 26.3.2-3: ```conda create -n fetpype python=3.9 pandas=1.5```


Then, once you have activated your virtual environment, you should be able to install fetpype with the command ```pip install -e . ```

NB: The list is not exhaustive, newer versions of packages or Python may work but was not tested.

Below, an example of a working environment for fetpype version 1.1.0. Copy paste to an _environment.yaml_ file and run: ```conda create -f environment.yaml```.

```yaml
name: fetpype
channels:
  - conda-forge
dependencies:
  - _openmp_mutex=4.5=20_gnu
  - bzip2=1.0.8=hda65f42_9
  - ca-certificates=2026.6.17=hbd8a1cb_0
  - gh=2.96.0=hfc2019e_0
  - ld_impl_linux-64=2.45.1=default_hbd61a6d_102
  - libblas=3.11.0=8_h4a7cf45_openblas
  - libcblas=3.11.0=8_h0358290_openblas
  - libexpat=2.8.1=hecca717_1
  - libffi=3.7.0=h3435931_0
  - libgcc=15.2.0=he0feb66_19
  - libgcc-ng=15.2.0=h69a702a_19
  - libgfortran=15.2.0=h69a702a_19
  - libgfortran5=15.2.0=h68bc16d_19
  - libgomp=15.2.0=he0feb66_19
  - liblapack=3.11.0=8_h47877c9_openblas
  - liblzma=5.8.3=hb03c661_0
  - libnsl=2.0.1=hb9d3cd8_1
  - libopenblas=0.3.33=pthreads_h94d23a6_0
  - libsqlite=3.53.3=h0c1763c_0
  - libstdcxx=15.2.0=h934c35e_19
  - libstdcxx-ng=15.2.0=hdf11a46_19
  - libuuid=2.42.2=h5347b49_0
  - libxcrypt=4.4.36=hd590300_1
  - libzlib=1.3.2=h25fd6f3_2
  - ncurses=6.6=hdb14827_0
  - numpy=1.26.4=py39h474f0d3_0
  - openssl=3.6.3=h35e630c_0
  - pandas=1.5.3=py39h2ad29b5_1
  - pip=25.2=pyh8b19718_0
  - python=3.9.23=hc30ae73_0_cpython
  - python-dateutil=2.9.0.post0=pyhe01879c_2
  - python_abi=3.9=8_cp39
  - pytz=2025.2=pyhd8ed1ab_0
  - readline=8.3=h853b02a_0
  - setuptools=80.9.0=pyhff2d567_0
  - six=1.17.0=pyhe01879c_1
  - tk=8.6.13=noxft_h366c992_103
  - tzdata=2025c=hc9c84f9_1
  - wheel=0.45.1=pyhd8ed1ab_1
  - zstd=1.5.7=hb78ec9c_6
  - pip:
      - acres==0.5.0
      - antlr4-python3-runtime==4.9.3
      - bids-validator==1.14.7.post0
      - bidsschematools==1.2.1
      - certifi==2026.6.17
      - charset-normalizer==3.4.9
      - ci-info==0.4.0
      - click==8.1.8
      - docopt==0.6.2
      - etelemetry==0.3.1
      - filelock==3.19.1
      - formulaic==1.2.2
      - frozendict==2.4.7
      - fsspec==2025.10.0
      - greenlet==3.2.5
      - hydra-core==1.3.4
      - idna==3.18
      - importlib-resources==6.5.2
      - interface-meta==1.3.0
      - isodate==0.7.2
      - looseversion==1.3.0
      - narwhals==2.21.0
      - networkx==2.8.7
      - nibabel==5.3.3
      - nipype==1.10.0
      - num2words==0.5.14
      - omegaconf==2.3.1
      - packaging==26.2
      - pathlib-abc==0.5.2
      - prov==2.2.0
      - puremagic==1.30
      - pybids==0.20.0
      - pydot==4.0.1
      - pyparsing==3.3.2
      - pyyaml==6.0.3
      - rdflib==7.6.0
      - requests==2.32.5
      - scipy==1.13.1
      - simplejson==4.1.1
      - sqlalchemy==2.0.51
      - traits==7.1.0
      - typing-extensions==4.16.0
      - universal-pathlib==0.3.10
      - urllib3==2.6.3
      - wrapt==2.2.2
      - zipp==3.23.1
```