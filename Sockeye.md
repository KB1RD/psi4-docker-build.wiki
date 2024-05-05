**Note: I began my testing with Sockeye on EL7, so this will likely be different in EL9**

# Conda
Conda is a pain to use on Sockeye. UBC has some [docs on this](https://confluence.it.ubc.ca/display/UARC/Using+Virtual+Environments+on+Sockeye), but I found a few other steps are necessary.

* First, take note of your conda-less Python version (`python3 --version`). It should be `3.6.8`.
* Load miniconda (`module load miniconda3`) and source bashrc (`. ~/.bashrc`)
* You **CANNOT** use the base conda env. You don't have root access, which is required. Instructions must be modified to work in a local env. This is problematic if you want to follow the Psi4 build instructions, which require you to install `pyyaml` first. A workaround is to create your env first, then install `pyyaml`, then *update* the env with `conda env update <ENVNAME> -f <YOURFILE>`.
* Create your env with `conda create -n <env_name>` and activate it with `conda activate <env_name>`
* Try installing something like `pyyaml` and import it (i.e, `python3`, then `import yaml`). **This doesn't work!!!**
    * You'll notice that pyyaml can't be found. The reason for this is that the module load doesn't really work right. Somehow, the python path gets messed up, and you're using Python 3.9 (or something like that), while Conda installs yaml for Python 3.12. Try `python --version` and `ls ~/.conda/envs/<YOURENV>/lib/` to confirm the version mismatch.
    * The fix is to run `conda deactivate`, then `module unload miniconda3`, then `module load miniconda3`, then `. ~/.bashrc`, then `conda activate <MYENV>`. Now `python3 --version` should reflect the version of packages installed in `~/.conda/envs/<YOURENV>/lib/`.
    * Note that this didn't work for me the first try; It's fiddly and annoying, try signing out and back in perhaps. Even though you're sourcing bashrc.
* You can't install the `libmamba` solver because you can't upgrade conda as far as I know. In short, expect your dependency to take several hours if it succeeds at all, which it probably won't.

# Psi4 Building
I still can't install the dependencies; I'm still stuck on `conda env update psi4 -f env_p4env.yaml` since it can't resolve dependencies. 
```
Found conflicts! Looking for incompatible packages.
This can take several minutes.  Press CTRL-C to abort.
Examining conflict for einsums blas-devel python openfermionpsi4 pydantic networkx pyddx pip sphinx-psi-theme sphinx-tabs openfermion pygdma python-graphviz qcengine i-pi qcelemental cmake ipykernel optking f\ ^Examining conflict for sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx sphinx-tabs openfermion sphinx-automodapi basis_set_exchange pytest qcfractal pytest-xdist autodoc-pydantic: : 74it [51:Examining conflict for sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx sphinx-tabs openfermion sphinx-automodapi basis_set_exchange pytest qcfractal pytest-xdist autodoc-pydantic: : 75it [51:Examining conflict for geometric sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx basis_set_exchange openfermion sphinx-automodapi pytest qcfractal ambit pytest-xdist qcportal adcc: : 75it [51Examining conflict for geometric sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx basis_set_exchange openfermion sphinx-automodapi pytest qcfractal ambit pytest-xdist qcportal adcc: : 76it [51Examining conflict for sphinx-autodoc-typehints nbsphinx sphinx-psi-theme sphinx sphinx-automodapi qcportal: : 76it [52:37, 16.24s/it]                                                                             failed                                                                                                                                                                        
Solving environment: | 
Found conflicts! Looking for incompatible packages.
This can take several minutes.  Press CTRL-C to abort.
Examining conflict for sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx sphinx-tabs openfermion sphinx-automodapi basis_set_exchange pytest qcfractal pytest-xdist autodoc-pydantic: : 74it [47:Examining conflict for sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx sphinx-tabs openfermion sphinx-automodapi basis_set_exchange pytest qcfractal pytest-xdist autodoc-pydantic: : 75it [47:Examining conflict for geometric sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx basis_set_exchange openfermion sphinx-automodapi pytest qcfractal ambit pytest-xdist qcportal adcc: : 75it [47Examining conflict for geometric sphinx-autodoc-typehints nbsphinx ipykernel sphinx-psi-theme sphinx basis_set_exchange openfermion sphinx-automodapi pytest qcfractal ambit pytest-xdist qcportal adcc: : 76it [47Examining conflict for sphinx-autodoc-typehints nbsphinx sphinx-psi-theme sphinx sphinx-automodapi qcportal: : 76it [49:04, 15.81s/it]                                                                             failed                                                                                                                                                                        

UnsatisfiableError: The following specifications were found to be incompatible with each other:

Output in format: Requested package -> Available versions

Package scipy conflicts for:
scipy
openfermion=1 -> scipy[version='>=1.1.0|>=1.1.0,<1.10.0']
networkx -> scipy[version='>=1.5,!=1.6.1|>=1.8']
pyddx -> scipy[version='>=1.8']
adcc -> scipy[version='>=1.2']
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> scipy[version='>=1.5,!=1.6.1|>=1.8']
openfermionpsi4 -> openfermion[version='>=0.5'] -> scipy[version='>=0.18.0|>=1.1.0,<1.3|>=1.1.0|>=1.1.0,<1.10.0']
geometric -> networkx -> scipy[version='>=1.5,!=1.6.1|>=1.8']

Package expat conflicts for:
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.4.1,<3.0a0|>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0|>=2.3.0,<3.0a0']
pydantic=1 -> pypy3.9[version='>=7.3.15'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0|>=2.4.7,<3.0a0|>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0']
numpy -> pypy3.9[version='>=7.3.15'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0|>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0|>=2.4.7,<3.0a0']
python-graphviz -> graphviz[version='>=2.46.1'] -> expat[version='2.2.*|>=2.2.10,<3.0.0a0|>=2.3.0,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0|>=2.4.2,<3.0a0|>=2.4.6,<3.0a0|>=2.4.7,<3.0a0|>=2.4.8,<3.0a0|>=2.5.0,<3.0a0|>=2.2.9,<3.0.0a0|>=2.2.5,<3.0.0a0']
ipykernel -> pypy3.7[version='>=7.3.7'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.4.1,<3.0a0|>=2.3.0,<3.0a0']
ninja -> pypy3.6[version='>=7.3.1'] -> expat[version='>=2.2.9,<3.0.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> expat[version='>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> expat[version='>=2.5.0,<3.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.4.1,<3.0a0|>=2.4.7,<3.0a0|>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0|>=2.3.0,<3.0a0']
dftd4-python -> pypy3.7[version='>=7.3.7'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0']
scipy -> pypy3.9[version='>=7.3.13'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0|>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0']
pytest[version='<8'] -> pypy3.9[version='>=7.3.9'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0|>=2.4.7,<3.0a0|>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0']
pygdma -> pypy3.9[version='>=7.3.12'] -> expat[version='>=2.5.0,<3.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> expat[version='>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0']
pymdi -> pypy3.9[version='>=7.3.15'] -> expat[version='>=2.2.9,<3.0.0a0|>=2.4.1,<3.0a0|>=2.3.0,<3.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> expat[version='>=2.5.0,<3.0a0']
libecpint -> pypy3.8[version='>=7.3.9'] -> expat[version='>=2.4.8,<3.0a0|>=2.4.9,<3.0a0|>=2.5.0,<3.0a0']
cmake -> expat[version='2.2.*|>=2.2.10,<3.0.0a0|>=2.3.0,<3.0a0|>=2.4.1,<3.0a0|>=2.4.4,<3.0a0|>=2.4.6,<3.0a0|>=2.4.7,<3.0a0|>=2.4.8,<3.0a0|>=2.5.0,<3.0a0|>=2.2.9,<3.0.0a0|>=2.2.5,<3.0.0a0']

Package _openmp_mutex conflicts for:
dftd3-python[version='>=1.0'] -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
llvm-openmp -> libgcc-ng[version='>=7.3.0'] -> _openmp_mutex[version='>=4.5']
zlib -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
numpy -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='*|>=4.5',build=*_llvm]
pydantic=1 -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
doxygen -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
pylibefp -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
libblas[build=*mkl] -> mkl[version='>=2024.1.0,<2025.0a0'] -> _openmp_mutex[version='*|>=4.5',build=*_llvm]
libint -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
adcc -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
einsums[build=mkl*] -> _openmp_mutex[version='*|>=4.5',build=*_llvm]
cxx-compiler -> libgcc-ng[version='>=9.3.0'] -> _openmp_mutex[version='>=4.5']
ambit -> mkl[version='>=2021.4.0,<2022.0a0'] -> _openmp_mutex=[build=*_llvm]
dkh -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
postgresql -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
cppe==0.3.1 -> _openmp_mutex[version='>=4.5']
gau2grid -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
libecpint -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
gcp-correction -> _openmp_mutex[version='>=4.5']
libxc-c -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
c-compiler -> libgcc-ng[version='>=9.3.0'] -> _openmp_mutex[version='>=4.5']
pymdi -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
eigen -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
dftd4-python -> _openmp_mutex[version='>=4.5']
ambit -> _openmp_mutex[version='>=4.5']
python=3.12 -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
fortran-compiler -> libgcc-ng[version='>=9.3.0'] -> _openmp_mutex[version='>=4.5']
cmake -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
pygdma -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
blas-devel -> openblas=0.3.27 -> _openmp_mutex[version='*|>=4.5',build=*_llvm]
scipy -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
msgpack-python -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
ninja -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
pcmsolver -> libgcc-ng[version='>=7.5.0'] -> _openmp_mutex[version='>=4.5']
range-v3 -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
pybind11[version='>=2.10.*,<2.12.0'] -> libgcc-ng[version='>=12'] -> _openmp_mutex[version='>=4.5']
pyddx -> _openmp_mutex[version='>=4.5']

Package liblapack conflicts for:
dftd4-python -> numpy -> liblapack[version='>=3.8.0,<4.0.0a0']
ambit -> numpy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0']
pylibefp -> libefp==1.5.0=h771fd35_4 -> liblapack[version='>=3.9.0,<4.0a0']
dftd3-python[version='>=1.0'] -> numpy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
geometric -> numpy[version='>=1.18,<2.0a0'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
qcfractal -> numpy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
pyddx -> scipy[version='>=1.8'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0']
numpy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
scipy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
networkx -> numpy[version='>=1.19'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
qcelemental -> numpy[version='>=1.12.0'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
qcportal -> numpy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
ambit -> liblapack[version='>=3.9.0,<4.0a0']
adcc -> numpy[version='>=1.14'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
blas-devel -> liblapack[version='3.8.0|3.9.0',build='0_h86c2bf4_netlib|5_h92ddd45_netlib|8_openblas|9_mkl|10_mkl|11_linux64_openblas|11_linux64_mkl|12_linux64_mkl|13_linux64_openblas|14_linux64_openblas|14_linux64_mkl|15_linux64_mkl|16_linux64_mkl|18_linux64_openblas|19_linux64_mkl|20_linux64_mkl|20_linux64_openblas|21_linux64_mkl|*netlib|22_linux64_openblas|22_linux64_mkl|21_linux64_openblas|19_linux64_openblas|17_linux64_openblas|16_linux64_openblas|15_linux64_openblas|13_linux64_mkl|12_linux64_openblas|10_openblas|9_openblas|8_mkl|7_mkl|7_openblas|7_h6e990d7_netlib']
pyddx -> liblapack[version='>=3.9.0,<4.0a0']
openfermion=1 -> numpy[version='>=1.11.0'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
optking -> numpy[version='>=1.21'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
blas-devel -> liblapacke==3.9.0[build=*netlib] -> liblapack[version='3.8.0.*|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.9.0|3.9.0|3.9.0.*|3.9.0|3.9.0|3.9.0|3.9.0',build='14_openblas|14_mkl|15_mkl|15_openblas|16_openblas|17_openblas|20_mkl|0_h6e990d7_netlib|2_openblas|4_mkl|*netlib|5_openblas|6_openblas|6_mkl|5_mkl|4_openblas|3_openblas|0_openblas|21_mkl|19_mkl|18_mkl|16_mkl']
i-pi -> numpy -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
dftd4-python -> liblapack[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> liblapack[version='>=3.8.0,<4.0.0a0|>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']

Package numpy conflicts for:
scipy -> numpy[version='1.10.*|1.11.*|1.12.*|1.13.*|>=1.11|>=1.11.3,<2.0a0|>=1.14.6,<2.0a0|>=1.16.5,<2.0a0|>=1.16.6,<2.0a0|>=1.17.5,<2.0a0|>=1.18.5,<2.0a0|>=1.19.5,<2.0a0|>=1.20.3,<1.26|>=1.20.3,<1.27|>=1.21.6,<1.27|>=1.21.6,<1.28|>=1.22.4,<1.28|>=1.23.5,<1.28|>=1.23.5,<2.0a0|>=1.22.4,<2.0a0|>=1.26.4,<1.28|>=1.26.4,<2.0a0|>=1.26.3,<1.28|>=1.26.3,<2.0a0|>=1.26.0,<1.28|>=1.26.0,<2.0a0|>=1.21.6,<2.0a0|>=1.23.5,<1.27|>=1.20.3,<2.0a0|>=1.21.6,<1.26|>=1.23.4,<1.26|>=1.23.4,<2.0a0|>=1.20.3,<1.25|>=1.21.6,<1.25|>=1.21.5,<2.0a0|>=1.20.3,<1.23|>=1.21.6,<1.23|>=1.21.4,<2.0a0|>=1.19.4,<2.0a0|>=1.19.2,<2.0a0|>=1.18.1,<2.0a0|>=1.9.3,<2.0a0|>=1.9']
pylibefp -> qcelemental[version='>=0.26.0,<1.0a0'] -> numpy[version='>=1.12.0']
i-pi -> numpy
qcelemental -> numpy[version='>=1.12.0']
openfermionpsi4 -> openfermion[version='>=0.5'] -> numpy[version='>=1.11.0']
dftd4-python -> numpy
networkx -> numpy[version='>=1.19']
geometric -> networkx -> numpy[version='>=1.19']
qcportal -> pandas -> numpy[version='1.10.*|1.11.*|1.12.*|1.13.*|>=1.11|>=1.11.*|>=1.12.1,<2.0a0|>=1.14.6,<2.0a0|>=1.15.4,<2.0a0|>=1.16.5,<2.0a0|>=1.16.6,<2.0a0|>=1.17.5,<2.0a0|>=1.18.5,<2.0a0|>=1.19.5,<2.0a0|>=1.20.3,<2.0a0|>=1.21.6,<2.0a0|>=1.22.4,<2.0a0|>=1.23.5,<2.0a0|>=1.26.4,<2.0a0|>=1.26.3,<2.0a0|>=1.26.2,<2.0a0|>=1.26.0,<2.0a0|>=1.23.4,<2.0a0|>=1.21.5,<2.0a0|>=1.21.4,<2.0a0|>=1.19.4,<2.0a0|>=1.19.2,<2.0a0|>=1.18.4,<2.0a0|>=1.18.1,<2.0a0|>=1.9.3,<2.0a0|>=1.9.*|>=1.9|>=1.8|>=1.12.0|>=1.8,<1.14|>=1.16,<2.0a0|>=1.16,<1.20.0a0|>=1.14,<1.20.0a0']
optking -> numpy[version='>=1.12|>=1.21']
qcengine -> qcelemental[version='>=0.26.0,<0.28.0'] -> numpy[version='>=1.12.0']
pyddx -> scipy[version='>=1.8'] -> numpy[version='>=1.18.5,<2.0a0|>=1.19.5,<2.0a0|>=1.20.3,<1.26|>=1.20.3,<1.27|>=1.21.6,<1.27|>=1.21.6,<1.28|>=1.22.4,<1.28|>=1.23.5,<1.28|>=1.22.4,<2.0a0|>=1.26.4,<1.28|>=1.26.4,<2.0a0|>=1.26.3,<1.28|>=1.26.3,<2.0a0|>=1.26.0,<1.28|>=1.21.6,<2.0a0|>=1.23.5,<1.27|>=1.20.3,<2.0a0|>=1.21.6,<1.26|>=1.23.4,<1.26|>=1.20.3,<1.25|>=1.21.6,<1.25|>=1.21.5,<2.0a0']
geometric -> numpy[version='>=1.11,<2.0a0|>=1.18,<2.0a0']
pyddx -> numpy[version='>=1.14|>=1.23.4,<2.0a0|>=1.23.5,<2.0a0|>=1.24.2,<2.0a0|>=1.24.3,<2.0a0|>=1.24.4,<2.0a0|>=1.26.0,<2.0a0|>=1.25.2,<2.0a0|>=1.25.1,<2.0a0|>=1.25.0,<2.0a0|>=1.16.6,<2.0a0']
adcc -> numpy[version='>=1.14']
qcportal -> numpy[version='>=1.7']
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> numpy[version='>=1.11.3,<2.0a0|>=1.14.6,<2.0a0|>=1.16,<1.24|>=1.16,=1|>=1.22.4,<2.0a0|>=1.26.4,<2.0a0|>=1.23.5,<2.0a0|>=1.26.2,<2.0a0|>=1.26.0,<2.0a0|>=1.21.6,<2.0a0|>=1.20.3,<2.0a0|>=1.23.4,<2.0a0|>=1.19.5,<2.0a0|>=1.21.4,<2.0a0|>=1.18.5,<2.0a0|>=1.17.5,<2.0a0|>=1.19.4,<2.0a0|>=1.16.5,<2.0a0|>=1.16.6,<2.0a0|>=1.19.2,<2.0a0|>=1.9.3,<2.0a0|>=1.8|>=1.19|>=1.21.6,<1.26|>=1.23.4,<1.26|>=1.20.3,<1.26|>=1.20.3,<1.25|>=1.21.6,<1.25|>=1.21.5,<2.0a0|>=1.20.3,<1.23|>=1.21.6,<1.23|>=1.18.1,<2.0a0|>=1.9|>=1.23.5,<1.28|>=1.22.4,<1.28|>=1.26.4,<1.28|>=1.26.3,<1.28|>=1.26.3,<2.0a0|>=1.26.0,<1.28|>=1.21.6,<1.28|>=1.21.6,<1.27|>=1.23.5,<1.27|>=1.20.3,<1.27|~=1.16|>=1.16.0']
ambit -> mkl-service[version='>=2,<3.0a0'] -> numpy[version='>=1.11.3,<2.0a0']
openfermion=1 -> numpy[version='>=1.11.0|>=1.12.0']
numpy
openfermionpsi4 -> numpy[version='>=1.12.0']
qcfractal -> numpy
networkx -> matplotlib-base[version='>=3.4'] -> numpy[version='>=1.14.6,<2.0a0|>=1.15.4,<2.0a0|>=1.16.5,<2.0a0|>=1.16.6,<2.0a0|>=1.17.5,<2.0a0|>=1.17|>=1.20.3,<2.0a0|>=1.20|>=1.21,<2|>=1.22.4,<2.0a0|>=1.23.5,<2.0a0|>=1.26.4,<2.0a0|>=1.26.0,<2.0a0|>=1.21.6,<2.0a0|>=1.23.4,<2.0a0|>=1.19.5,<2.0a0|>=1.21.4,<2.0a0|>=1.18.5,<2.0a0|>=1.26.3,<2.0a0|>=1.26.2,<2.0a0|>=1.21.5,<2.0a0|>=1.23.5,<1.28|>=1.22.4,<1.28|>=1.26.4,<1.28|>=1.26.3,<1.28|>=1.26.0,<1.28|>=1.21.6,<1.28|>=1.21.6,<1.27|>=1.23.5,<1.27|>=1.20.3,<1.27|>=1.21.6,<1.26|>=1.23.4,<1.26|>=1.20.3,<1.26|>=1.20.3,<1.25|>=1.21.6,<1.25|>=1.19.4,<2.0a0|>=1.19.2,<2.0a0|>=1.20.3,<1.23|>=1.21.6,<1.23']
optking -> qcelemental[version='>=0.21.0'] -> numpy[version='>=1.12.0']
adcc -> h5py[version='>=2.9'] -> numpy[version='>=1.14.6,<2.0a0|>=1.16.5,<2.0a0|>=1.17.5,<2.0a0|>=1.18.5,<2.0a0|>=1.19.5,<2.0a0|>=1.20.3,<2.0a0|>=1.21.6,<2.0a0|>=1.22.4,<2.0a0|>=1.26.4,<2.0a0|>=1.23.5,<2.0a0|>=1.26.2,<2.0a0|>=1.26.0,<2.0a0|>=1.23.4,<2.0a0|>=1.21.4,<2.0a0|>=1.19.4,<2.0a0|>=1.16.6,<2.0a0|>=1.19.2,<2.0a0|>=1.9.3,<2.0a0|>=1.23.5,<1.28|>=1.22.4,<1.28|>=1.26.4,<1.28|>=1.26.3,<1.28|>=1.26.3,<2.0a0|>=1.26.0,<1.28|>=1.21.6,<1.28|>=1.21.6,<1.27|>=1.23.5,<1.27|>=1.20.3,<1.27|>=1.21.6,<1.26|>=1.23.4,<1.26|>=1.20.3,<1.26|>=1.20.3,<1.25|>=1.21.6,<1.25|>=1.21.5,<2.0a0|>=1.20.3,<1.23|>=1.21.6,<1.23|>=1.18.1,<2.0a0|>=1.15.4,<2.0a0|>=1.18.4,<2.0a0']
dftd3-python[version='>=1.0'] -> numpy
qcfractal -> torsiondrive -> numpy[version='1.10.*|1.11.*|1.12.*|1.13.*|>=1.11.*|>=1.11|>=1.11,<2.0a0|>=1.17|>=1.22.4,<2.0a0|>=1.23.5,<2.0a0|>=1.26.4,<2.0a0|>=1.26.3,<2.0a0|>=1.26.2,<2.0a0|>=1.26.0,<2.0a0|>=1.21.6,<2.0a0|>=1.20.3,<2.0a0|>=1.23.4,<2.0a0|>=1.19.5,<2.0a0|>=1.21.5,<2.0a0|>=1.18.5,<2.0a0|>=1.21.4,<2.0a0|>=1.17.5,<2.0a0|>=1.16.6,<2.0a0|>=1.19.4,<2.0a0|>=1.16.5,<2.0a0|>=1.19.2,<2.0a0|>=1.15.4,<2.0a0|>=1.14.6,<2.0a0|>=1.18.4,<2.0a0|>=1.18.1,<2.0a0|>=1.12.1,<2.0a0|>=1.9.3,<2.0a0|>=1.9.*|>=1.9|>=1.8|>=1.7|>=1.12.0']
ambit -> numpy

Package pip conflicts for:
pyddx -> python[version='>=3.9,<3.10.0a0'] -> pip
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> pip
python=3.12 -> pip
pip
optking -> python[version='>=3.7'] -> pip
ipykernel -> python[version='>=3.8'] -> pip
qcelemental -> python[version='>=3.6.0'] -> pip
libecpint -> python[version='>=3.11,<3.12.0a0'] -> pip
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.9,<3.10.0a0'] -> pip
nbsphinx -> python[version='>=3.6'] -> pip
sphinx-automodapi -> python[version='>=3.8'] -> pip
msgpack-python -> python[version='>=3.9,<3.10.0a0'] -> pip
numpy -> python[version='>=3.9,<3.10.0a0'] -> pip
adcc -> python[version='>=3.10,<3.11.0a0'] -> pip
memory_profiler -> python[version='>=3.5'] -> pip
postgresql -> python[version='>=3.5,<3.6.0a0'] -> pip
python-graphviz -> python[version='>=3'] -> pip
i-pi -> python[version='>=3.6'] -> pip
pylibefp -> python[version='>=3.9,<3.10.0a0'] -> pip
sphinx-tabs -> python[version='>=3.6'] -> pip
cppe==0.3.1 -> python[version='>=3.8,<3.9.0a0'] -> pip
qcfractal -> bcrypt -> pip
geometric -> python[version='>=3.7'] -> pip
openfermion=1 -> python[version='>=3.6'] -> pip
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> pip
pytest[version='<8'] -> python[version='>=3.7'] -> pip
sphinx -> python[version='>=3.9'] -> pip
pymdi -> python[version='>=3.12,<3.13.0a0'] -> pip
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> pip
qcportal -> python[version='>=3.8'] -> pip
pygdma -> python[version='>=3.8,<3.9.0a0'] -> pip
qcengine -> python[version='>=3.6'] -> pip
pytest-xdist -> python[version='>=3.7'] -> pip
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> pip
networkx -> python[version='>=3.10'] -> pip
ambit -> python[version='>=3.9,<3.10.0a0'] -> pip
basis_set_exchange -> python[version='>=3.5'] -> pip
dftd3-python[version='>=1.0'] -> python[version='>=3.9,<3.10.0a0'] -> pip
openfermionpsi4 -> python[version='>=3.4'] -> pip
toml -> python[version='>=2.7'] -> pip
scipy -> python[version='>=3.11,<3.12.0a0'] -> pip
pcmsolver -> python -> pip
sphinx-autodoc-typehints -> python[version='>=3.9'] -> pip

Package openmpi conflicts for:
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> openmpi[version='>=4.1.5,<5.0a0|>=4.1.6,<5.0a0']
qcportal -> h5py -> openmpi[version='>=3.1,<3.2.0a0|>=3.1.4,<3.2.0a0|>=4.0.1,<5.0.0a0|>=4.0.2,<5.0.0a0|>=4.0.4,<5.0.0a0|>=4.0.5,<5.0.0a0|>=4.1.0,<5.0a0|>=4.1.1,<5.0a0|>=4.1.2,<5.0a0|>=4.1.4,<5.0a0|>=4.1.5,<5.0a0|>=4.1.6,<5.0a0']
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> openmpi[version='>=4.0,<5.0.0a0|>=4.1.4,<4.2.0a0|>=4.1.5,<5.0a0|>=4.1.6,<5.0a0']
openfermion=1 -> h5py[version='>=2.8'] -> openmpi[version='>=3.1,<3.2.0a0|>=3.1.4,<3.2.0a0|>=4.0.1,<5.0.0a0|>=4.0.2,<5.0.0a0|>=4.0.4,<5.0.0a0|>=4.0.5,<5.0.0a0|>=4.1.0,<5.0a0|>=4.1.1,<5.0a0|>=4.1.2,<5.0a0|>=4.1.4,<5.0a0|>=4.1.5,<5.0a0|>=4.1.6,<5.0a0|>=4.0,<5.0.0a0']
adcc -> h5py[version='>=2.9'] -> openmpi[version='>=3.1,<3.2.0a0|>=3.1.4,<3.2.0a0|>=4.0.1,<5.0.0a0|>=4.0.2,<5.0.0a0|>=4.0.4,<5.0.0a0|>=4.0.5,<5.0.0a0|>=4.1.0,<5.0a0|>=4.1.1,<5.0a0|>=4.1.2,<5.0a0|>=4.1.4,<5.0a0|>=4.1.5,<5.0a0|>=4.1.6,<5.0a0']

Package tbb conflicts for:
ambit -> mkl[version='>=2021.4.0,<2022.0a0'] -> tbb=2021
libblas[build=*mkl] -> mkl[version='>=2024.1.0,<2025.0a0'] -> tbb=2021
blas-devel -> mkl[version='>=2024.1.0,<2025.0a0'] -> tbb=2021
einsums[build=mkl*] -> mkl[version='>=2023.2.0,<2024.0a0'] -> tbb=2021

Package zlib conflicts for:
pcmsolver -> python -> zlib[version='1.2.*|1.2.11|1.2.8|1.2.11.*']
pylibefp -> pypy3.9[version='>=7.3.12'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
i-pi -> python[version='>=3.6'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> zlib[version='>=1.2.11,<1.3.0a0']
postgresql -> python[version='>=3.6,<3.7.0a0'] -> zlib[version='1.2.11.*|1.2.8']
python-graphviz -> graphviz[version='>=2.46.1'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8|1.2.11.*']
adcc -> python[version='>=3.9,<3.10.0a0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
ninja -> pypy3.6[version='>=7.3.1'] -> zlib[version='>=1.2.11,<1.3.0a0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8|1.2.11.*']
ambit -> zlib[version='>=1.2.11,<1.3.0a0']
ambit -> hdf5[version='>=1.10.2,<1.10.3.0a0'] -> zlib==1.2.11
sphinx -> python[version='>=3.9'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
cmake -> zlib[version='1.2.*|1.2.11|1.2.11.*|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
pip -> python[version='>=3.7'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> zlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0']
qcengine -> python[version='>=3.6'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
pytest-xdist -> python[version='>=3.7'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
optking -> python[version='>=3.7'] -> zlib[version='>=1.2.11,<1.3.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8|1.2.11.*']
openfermionpsi4 -> python[version='>=3.4'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
pyddx -> pypy3.9[version='>=7.3.13'] -> zlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0']
networkx -> python[version='>=3.9'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
pymdi -> pypy3.9[version='>=7.3.15'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
sphinx-automodapi -> python[version='>=3.8'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> zlib[version='>=1.2.11,<1.3.0a0']
toml -> python[version='>=2.7'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
openfermion=1 -> python[version='>=3.6'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
qcportal -> python[version='>=3.8'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8|1.2.11.*']
postgresql -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0']
zlib
memory_profiler -> python[version='>=3.5'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
qcfractal -> python[version='>=3.8'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|>=1.2.12,<1.3.0a0']
sphinx-tabs -> python[version='>=3.6'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
libecpint -> python[version='>=3.8,<3.9.0a0'] -> zlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0']
dftd4-python -> python[version='>=3.8,<3.9.0a0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
qcelemental -> python[version='>=3.6.0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
geometric -> python[version='>=3.7'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
nbsphinx -> python[version='>=3.6'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
basis_set_exchange -> python[version='>=3.5'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8']
scipy -> python[version='>=3.9,<3.10.0a0'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|1.2.8|1.2.11.*']
ipykernel -> python[version='>=3.8'] -> zlib[version='1.2.*|1.2.11|>=1.2.11,<1.3.0a0|1.2.8|1.2.11.*']
pcmsolver -> zlib[version='>=1.2.11,<1.3.0a0']

Package libsqlite conflicts for:
libecpint -> python[version='>=3.11,<3.12.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.3,<4.0a0|>=3.45.2,<4.0a0|>=3.41.2,<4.0a0|>=3.43.2,<4.0a0']
qcengine -> python[version='>=3.6'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.41.2,<4.0a0|>=3.45.3,<4.0a0|>=3.39.4,<4.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.41.2,<4.0a0']
i-pi -> python[version='>=3.6'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.41.2,<4.0a0|>=3.43.0,<4.0a0|>=3.45.2,<4.0a0|>=3.44.2,<4.0a0|>=3.42.0,<4.0a0|>=3.45.3,<4.0a0|>=3.45.1,<4.0a0|>=3.43.2,<4.0a0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.2,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.3,<4.0a0|>=3.39.4,<4.0a0']
adcc -> python[version='>=3.10,<3.11.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.41.2,<4.0a0|>=3.42.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.2,<4.0a0|>=3.43.0,<4.0a0|>=3.45.3,<4.0a0|>=3.45.1,<4.0a0|>=3.39.4,<4.0a0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
scipy -> python[version='>=3.11,<3.12.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.3,<4.0a0|>=3.45.2,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
geometric -> python[version='>=3.7'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
qcelemental -> python[version='>=3.6.0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
nbsphinx -> python[version='>=3.6'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.41.2,<4.0a0|>=3.45.3,<4.0a0|>=3.39.4,<4.0a0']
pymdi -> python[version='>=3.12,<3.13.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
openfermion=1 -> python[version='>=3.6'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pytest-xdist -> python[version='>=3.7'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
python=3.12 -> libsqlite[version='>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0']
memory_profiler -> python[version='>=3.5'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
sphinx -> python[version='>=3.9'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
qcfractal -> python[version='>=3.8'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pip -> python[version='>=3.7'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.41.2,<4.0a0|>=3.45.3,<4.0a0|>=3.39.4,<4.0a0']
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.41.2,<4.0a0|>=3.42.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.2,<4.0a0|>=3.43.0,<4.0a0|>=3.45.3,<4.0a0|>=3.45.1,<4.0a0|>=3.39.4,<4.0a0']
sphinx-tabs -> python[version='>=3.6'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
networkx -> python[version='>=3.10'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.43.2,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.41.2,<4.0a0']
basis_set_exchange -> python[version='>=3.5'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
ipykernel -> python[version='>=3.8'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
toml -> python[version='>=2.7'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
optking -> python[version='>=3.7'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.2,<4.0a0|>=3.45.1,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0|>=3.45.3,<4.0a0|>=3.39.4,<4.0a0']
pcmsolver -> python -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
qcportal -> python[version='>=3.8'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
ambit -> python[version='>=3.9,<3.10.0a0'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.2,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']
python-graphviz -> python[version='>=3'] -> libsqlite[version='>=3.39.2,<4.0a0|>=3.39.4,<4.0a0|>=3.40.0,<4.0a0|>=3.42.0,<4.0a0|>=3.43.0,<4.0a0|>=3.44.2,<4.0a0|>=3.45.1,<4.0a0|>=3.45.2,<4.0a0|>=3.45.3,<4.0a0|>=3.43.2,<4.0a0|>=3.41.2,<4.0a0']

Package blas conflicts for:
qcfractal -> numpy -> blas==1.1=openblas
blas-devel -> blas[version='2.0|2.0|2.0|2.1|2.1|2.106|2.5|2.5|2.5|2.4|2.4|2.4|2.3|2.3|2.2|2.2|2.21|2.20|2.19|2.18|2.17|2.16|2.16|2.16|2.15|2.15|2.15|2.14|2.14|2.14|2.7',build='netlib|mkl|mkl|openblas|mkl|mkl|openblas|openblas|mkl|mkl|openblas|blis|mkl|openblas|blis|openblas|blis|openblas|blis|openblas|blis|blis|blis|netlib|mkl|mkl|mkl|openblas|blis|openblas|blis|openblas|blis']
openfermion=1 -> numpy[version='>=1.11.0'] -> blas==1.1=openblas
i-pi -> numpy -> blas==1.1=openblas
ambit -> numpy -> blas==1.1=openblas
pyddx -> numpy[version='>=1.14'] -> blas==1.1=openblas
geometric -> numpy[version='>=1.11,<2.0a0'] -> blas==1.1=openblas
numpy -> blas==1.1=openblas
ambit -> blas==1.0=mkl
dftd4-python -> numpy -> blas==1.1=openblas
pylibefp -> libefp==1.5.0=h117b10a_4 -> blas==1.0=mkl
qcelemental -> numpy[version='>=1.12.0'] -> blas==1.1=openblas
dftd3-python[version='>=1.0'] -> numpy -> blas==1.1=openblas
qcportal -> numpy -> blas==1.1=openblas
adcc -> libtensorlight[version='>=3.0.1,<3.1.0a0'] -> blas[version='1.0|1.1',build='mkl|openblas']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> blas==1.1=openblas
optking -> numpy[version='>=1.12'] -> blas==1.1=openblas
scipy -> blas==1.1=openblas

Package traitlets conflicts for:
ipykernel -> traitlets[version='>=4.1|>=4.1.0|>=4.1.0,<6.0|>=5.1.0,<6.0|>=5.1.0|>=5.4.0']
ipykernel -> comm[version='>=0.1.1'] -> traitlets[version='>=4.2|>=5|>=5.13|>=5.13.0|>=5.3']

Package openblas conflicts for:
qcportal -> numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
numpy -> libblas[version='>=3.8.0,<4.0a0'] -> openblas[version='0.3.5.*|>=0.3.6,<0.3.7.0a0']
numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
qcfractal -> numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
optking -> numpy[version='>=1.12'] -> openblas[version='0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0']
dftd3-python[version='>=1.0'] -> numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
dftd4-python -> numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15|>=0.3.6,<0.3.7.0a0|0.3.5.*']
geometric -> numpy[version='>=1.11,<2.0a0'] -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
qcelemental -> numpy[version='>=1.12.0'] -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
adcc -> numpy[version='>=1.14'] -> openblas[version='0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0']
scipy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0']
i-pi -> numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> openblas[version='0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0']
pyddx -> numpy[version='>=1.14'] -> openblas[version='0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0']
openfermion=1 -> numpy[version='>=1.11.0'] -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']
scipy -> libblas[version='>=3.8.0,<4.0a0'] -> openblas[version='0.3.5.*|>=0.3.6,<0.3.7.0a0|>=0.2.15']
blas-devel -> openblas[version='0.3.18.*|0.3.20.*|0.3.21.*|0.3.23.*|0.3.24.*|0.3.25.*|0.3.26.*|0.3.27.*']
ambit -> numpy -> openblas[version='0.2.18.*|0.2.18|0.2.18.*|0.2.19|0.2.19.*|0.2.20|0.2.20.*|>=0.2.20,<0.2.21.0a0|>=0.3.3,<0.3.4.0a0|>=0.2.15']

Package libexpat conflicts for:
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
pcmsolver -> python -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
qcelemental -> python[version='>=3.6.0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
python=3.12 -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pytest-xdist -> python[version='>=3.7'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
cmake -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
nbsphinx -> python[version='>=3.6'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
dftd4-python -> python[version='>=3.11,<3.12.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.1,<3.0a0|>=2.6.2,<3.0a0']
networkx -> python[version='>=3.10'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
basis_set_exchange -> python[version='>=3.5'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.1,<3.0a0|>=2.6.2,<3.0a0']
qcfractal -> python[version='>=3.8'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
optking -> python[version='>=3.7'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
ipykernel -> python[version='>=3.8'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pygdma -> python[version='>=3.12.0rc3,<3.13.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
openfermion=1 -> python[version='>=3.6'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
i-pi -> python[version='>=3.6'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pip -> python[version='>=3.7'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.1,<3.0a0|>=2.6.2,<3.0a0']
memory_profiler -> python[version='>=3.5'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
cmake -> expat -> libexpat[version='2.5.0|2.6.1|2.6.2',build='hcb278e6_1|h59595ed_0']
qcengine -> python[version='>=3.6'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
sphinx-tabs -> python[version='>=3.6'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
libecpint -> python[version='>=3.11,<3.12.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
toml -> python[version='>=2.7'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
adcc -> python[version='>=3.11,<3.12.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.1,<3.0a0|>=2.6.2,<3.0a0']
geometric -> python[version='>=3.7'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.1,<3.0a0|>=2.6.2,<3.0a0']
pydantic=1 -> python[version='>=3.12,<3.13.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
sphinx -> python[version='>=3.9'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
scipy -> python[version='>=3.11,<3.12.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
pymdi -> python[version='>=3.12,<3.13.0a0'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0|>=2.6.1,<3.0a0']
numpy -> pypy3.9[version='>=7.3.15'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.1,<3.0a0|>=2.6.2,<3.0a0']
qcportal -> python[version='>=3.8'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']
python-graphviz -> graphviz[version='>=2.46.1'] -> libexpat[version='>=2.5.0,<3.0a0|>=2.6.2,<3.0a0']

Package _numpy_rc conflicts for:
ambit -> numpy -> _numpy_rc
pyddx -> numpy[version='>=1.14'] -> _numpy_rc
numpy -> _numpy_rc
qcelemental -> numpy[version='>=1.12.0'] -> _numpy_rc
i-pi -> numpy -> _numpy_rc
adcc -> numpy[version='>=1.14'] -> _numpy_rc
networkx -> numpy[version='>=1.19'] -> _numpy_rc
scipy -> numpy[version='>=1.9'] -> _numpy_rc
openfermionpsi4 -> numpy[version='>=1.12.0'] -> _numpy_rc
optking -> numpy[version='>=1.21'] -> _numpy_rc
openfermion=1 -> numpy[version='>=1.11.0'] -> _numpy_rc
dftd4-python -> numpy -> _numpy_rc
qcfractal -> numpy -> _numpy_rc
dftd3-python[version='>=1.0'] -> numpy -> _numpy_rc
qcportal -> numpy -> _numpy_rc

Package zipp conflicts for:
sphinx -> importlib-metadata[version='>=4.8'] -> zipp[version='>=0.5']
pytest[version='<8'] -> importlib-metadata[version='>=0.12'] -> zipp[version='>=0.5']
ipykernel -> importlib-metadata[version='<5'] -> zipp[version='>=0.5']

Package bzip2 conflicts for:
scipy -> python[version='>=3.11,<3.12.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
openfermion=1 -> python[version='>=3.6'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pip -> python[version='>=3.7'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> bzip2[version='>=1.0.8,<2.0a0']
python=3.12 -> bzip2[version='>=1.0.8,<2.0a0']
ambit -> python[version='>=3.9,<3.10.0a0'] -> bzip2[version='>=1.0.8,<2.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pymdi -> python[version='>=3.12,<3.13.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
libecpint -> python[version='>=3.11,<3.12.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> bzip2[version='>=1.0.8,<2.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
qcengine -> python[version='>=3.6'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
toml -> python[version='>=2.7'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
ipykernel -> python[version='>=3.8'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
optking -> python[version='>=3.7'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
networkx -> python[version='>=3.10'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pcmsolver -> python -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
postgresql -> python[version='>=3.5,<3.6.0a0'] -> bzip2[version='>=1.0.6,<2.0a0']
nbsphinx -> python[version='>=3.6'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
geometric -> python[version='>=3.7'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
memory_profiler -> python[version='>=3.5'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
cmake -> bzip2[version='1.0.*|>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
qcelemental -> python[version='>=3.6.0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
sphinx-tabs -> python[version='>=3.6'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
i-pi -> python[version='>=3.6'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
ninja -> pypy3.6[version='>=7.3.1'] -> bzip2[version='>=1.0.8,<2.0a0']
qcportal -> python[version='>=3.8'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
adcc -> python[version='>=3.10,<3.11.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pytest-xdist -> python[version='>=3.7'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
python-graphviz -> python[version='>=3'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
basis_set_exchange -> python[version='>=3.5'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> bzip2[version='>=1.0.8,<2.0a0']
qcfractal -> python[version='>=3.8'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']
sphinx -> python[version='>=3.9'] -> bzip2[version='>=1.0.6,<2.0a0|>=1.0.8,<2.0a0']

Package gdbm conflicts for:
scipy -> pypy3.9[version='>=7.3.13'] -> gdbm[version='>=1.18,<1.19.0a0']
numpy -> pypy3.9[version='>=7.3.15'] -> gdbm[version='>=1.18,<1.19.0a0']
ipykernel -> pypy3.7[version='>=7.3.7'] -> gdbm[version='>=1.18,<1.19.0a0']
pygdma -> pypy3.9[version='>=7.3.12'] -> gdbm[version='>=1.18,<1.19.0a0']
pytest[version='<8'] -> pypy3.9[version='>=7.3.9'] -> gdbm[version='>=1.18,<1.19.0a0']
ninja -> pypy3.6[version='>=7.3.1'] -> gdbm[version='>=1.18,<1.19.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> gdbm[version='>=1.18,<1.19.0a0']
libecpint -> pypy3.8[version='>=7.3.9'] -> gdbm[version='>=1.18,<1.19.0a0']
dftd4-python -> pypy3.7[version='>=7.3.7'] -> gdbm[version='>=1.18,<1.19.0a0']
pymdi -> pypy3.9[version='>=7.3.15'] -> gdbm[version='>=1.18,<1.19.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> gdbm[version='>=1.18,<1.19.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> gdbm[version='>=1.18,<1.19.0a0']
pydantic=1 -> pypy3.9[version='>=7.3.15'] -> gdbm[version='>=1.18,<1.19.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> gdbm[version='>=1.18,<1.19.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> gdbm[version='>=1.18,<1.19.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> gdbm[version='>=1.18,<1.19.0a0']

Package python conflicts for:
msgpack-python -> python_abi=3.11[build=*_cp311] -> python[version='3.10.*|3.11.*|3.9.*|3.8.*|3.7.*']
qcportal -> python[version='>=3.6,<3.8|>=3.6|>=3.7|>=3.8']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> python[version='2.7.*|3.5.*|3.6.*|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.12.0rc3,<3.13.0a0|>=3.8,<3.9.0a0|3.4.*']
scipy -> numpy[version='>=1.23.5,<1.28'] -> python[version='3.10.*|3.11.*|>=3.12.0rc3,<3.13.0a0|3.9.*|>=3.7|>=3.6|>=3.5|3.8.*|3.7.*']
sphinx-automodapi -> python[version='>=3.6|>=3.7|>=3.8']
sphinx -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.5|>=3.6|>=3.7|>=3.8|>=3.9|>=3.6,<3.7.0a0|>=3.7,<3.8.0a0|>=3.5,<3.6.0a0|3.4.*']
pymdi -> python_abi=3.11[build=*_cp311] -> python[version='2.7.*|3.10.*|3.11.*|3.9.*|3.8.*|3.7.*|3.6.*']
i-pi -> python[version='>=3.6']
psi4::sphinx-psi-theme -> python[version='2.7.*|3.5.*|3.6.*|>=3.6|>=3.7,<3.8.0a0']
python-graphviz -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.6,<3.7.0a0|>=3|>=3.7,<3.8.0a0|>=3.5,<3.6.0a0|3.4.*']
qcfractal -> alembic -> python[version='2.7.*|3.5.*|3.6.*|>=3.7|3.4.*|>=3.12,<3.13.0a0|>=3.11,<3.12.0a0|>=3.12.0rc3,<3.13.0a0|>=2.7,<2.8.0a0|>=3.5,<3.6.0a0|>=2.7|>=3|3.8.*|3.10.*|3.9.*|3.7.*|>=3.6.0|>=3.7,<4.0|>=3.6,<4.0']
cppe==0.3.1 -> python_abi=3.9[build=*_cp39] -> python[version='3.10.*|3.11.*|3.9.*|3.8.*|3.7.*|3.6.*']
pytest[version='<8'] -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.7|>=3.8|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*']
adcc -> python[version='>=3.10,<3.11.0a0|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.12,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0']
pytest-xdist -> python[version='2.7.*|3.5.*|3.6.*|>=3.5|>=3.6|>=3.7|3.4.*']
geometric -> python[version='>=3.7']
optking -> python[version='>=3.7']
ipykernel -> comm[version='>=0.1.1'] -> python[version='3.10.*|3.7.*|>=2.7|>=3.10|>=3.11,<3.12.0a0|>=3.6|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=3.9|>=3.6.1|>=3.5|3.8.*|3.9.*|>=3']
pygdma -> python[version='>=3.10,<3.11.0a0|>=3.8,<3.9.0a0|>=3.12.0rc3,<3.13.0a0|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0']
openfermionpsi4 -> python[version='>=2.7,<2.8.0a0|>=3.4|>=3.6|>=3.6,<3.7.0a0|>=3.7,<3.8.0a0|>=3.5,<3.6.0a0']
openfermion=1 -> python[version='>=3.6']
geometric -> networkx -> python[version='2.7.*|3.5.*|3.6.*|>=3.10|>=3.9|>=3.8|>=3.6|>=3.5|3.4.*|>=3.11,<3.12.0a0|>=3.10,<3.11.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.12.0rc3,<3.13.0a0|>=3.8,<3.9.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=2.7,<2.8.0a0|>=3.5,<3.6.0a0']
cppe==0.3.1 -> python[version='>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0']
pydantic=1 -> python_abi=3.8[build=*_cp38] -> python[version='3.10.*|3.8.*|3.9.*|3.11.*|3.7.*|>=3.7|>=3.6,<3.7|3.6.*']
qcengine -> psutil -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.8,<3.9.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*|>=3.7|>=2.7|>=3.6.0|>=3.8']
i-pi -> numpy -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.12.0rc3,<3.13.0a0|>=3.8,<3.9.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*']
sphinx-autodoc-typehints -> sphinx[version='>=4.5'] -> python[version='2.7.*|>=2.7,<2.8.0a0|>=3.6|>=3.6,<3.7.0a0|>=3.7,<3.8.0a0|>=3.5,<3.6.0a0|3.4.*']
scipy -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*']
pyddx -> python[version='>=3.10,<3.11.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.8,<3.9.0a0|>=3.11,<3.12.0a0']
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> python[version='*|2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.7|>=3.9|>=3.9,<3.10.0a0|>=3.8,<3.9.0a0|>=3.12,<3.13.0a0|>=3.11,<3.12.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|>=3.10|>=3.8|>=3.5|3.4.*|>=3.7,<4.0|>=3.6,<4.0',build=*_cpython]
dftd3-python[version='>=1.0'] -> python[version='>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0']
pyddx -> numpy[version='>=1.26.0,<2.0a0'] -> python[version='2.7.*|3.10.*|>=3.12.0rc3,<3.13.0a0|3.8.*|3.11.*|3.9.*|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=2.7,<2.8.0a0|>=3.5,<3.6.0a0|3.6.*|3.5.*|3.4.*']
dftd4-python -> python[version='>=3.10,<3.11.0a0|>=3.8,<3.9.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0']
ninja -> python_abi=3.6[build=*_cp36m] -> python[version='3.6.*|3.8.*|3.7.*']
pcmsolver -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0']
memory_profiler -> psutil -> python[version='>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.8,<3.9.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.10,<3.11.0a0|>=3.9,<3.10.0a0|>=3.12.0rc3,<3.13.0a0|>=3.8,<3.9.0a0|>=3.11,<3.12.0a0|>=3.7,<3.8.0a0']
dftd4-python -> cffi -> python[version='2.7.*|3.5.*|3.6.*|3.6.12|3.6.12|3.7.10|3.7.10|3.7.12|3.8.12|3.8.16|3.9.16|3.9.18|>=3.12.0rc3,<3.13.0a0|3.9.10|3.7.9|3.6.9|3.6.9|3.6.9|>=2.7,<2.8.0a0|3.6.9|>=3.5,<3.6.0a0|3.4.*|>=3.12,<3.13.0a0|3.10.*|3.8.*|3.11.*|3.9.*|3.7.*',build='1_73_pypy|3_73_pypy|4_73_pypy|1_73_pypy|0_73_pypy|0_73_pypy|1_73_pypy|0_73_pypy|0_73_pypy|0_73_pypy|0_73_pypy|5_73_pypy|5_73_pypy|2_73_pypy|0_73_pypy']
pytest-xdist -> execnet[version='>=1.1'] -> python[version='2.7|>=3.5|>=3.8|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.10,<3.11.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=2.7,<2.8.0a0|>=3.5,<3.6.0a0|>=2.7']
pylibefp -> python[version='>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0']
sphinx -> babel[version='>=2.9'] -> python[version='>=2.7|>=2|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=3.4|>=3.7,<4.0|>=3.6,<4.0|>=3']
adcc -> h5py[version='>=2.9'] -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.12.0rc3,<3.13.0a0|>=3.5,<3.6.0a0|3.4.*|>=3.6|>=3.5|3.10.*|>=3.8|>=3.7|>=2.7|3.9.*|3.11.*|3.8.*|3.7.*']
sphinx-tabs -> docutils[version='>=0.18.0'] -> python[version='2.7.*|3.5.*|3.6.*|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.9|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.7|>=3.5|3.4.*|>=3.8|>=3.6,<3.7.0a0|>=2.7,<2.8.0a0']
libecpint -> python[version='>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.7,<3.8.0a0']
autodoc-pydantic=1 -> python[version='>=3.6,<4.0|>=3.7.1,<4.0']
nbsphinx -> docutils -> python[version='>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.8,<3.9.0a0|>=3.9|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|>=3.7|>=3.8']
numpy -> python_abi=3.9[build=*_cp39] -> python[version='3.10.*|3.11.*|3.9.*|3.8.*|3.7.*']
sphinx-automodapi -> sphinx[version='>=4'] -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.5|>=3.9|>=3.6,<3.7.0a0|>=3.7,<3.8.0a0|>=3.5,<3.6.0a0|3.4.*']
pip -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.8,<3.9.0a0|>=3|>=3.6|>=3.7|>=3.6,<3.7.0a0|>=3.7,<3.8.0a0|>=3.5,<3.6.0a0|3.4.*']
memory_profiler -> python[version='2.7.*|3.5.*|3.6.*|>=3.4|>=3.5|3.4.*']
numpy -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.12.0rc3,<3.13.0a0|>=3.8,<3.9.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*']
ambit -> python[version='>=3.10,<3.11.0a0|>=3.9,<3.10.0a0|>=3.8,<3.9.0a0']
networkx -> matplotlib-base[version='>=3.4'] -> python[version='>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.7,<3.8.0a0|>=3.12.0rc3,<3.13.0a0|>=3.6,<3.7.0a0|>=3.7|>=3.5,<3.6.0a0']
qcelemental -> numpy[version='>=1.12.0'] -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.12.0rc3,<3.13.0a0|>=3.8,<3.9.0a0|>=3.5,<3.6.0a0|3.4.*|>=3.9|>=3.8|>=3.7']
ambit -> mkl-service[version='>=2.3.0,<3.0a0'] -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.12.0rc3,<3.13.0a0|>=3.5,<3.6.0a0|3.4.*']
pip -> setuptools -> python[version='!=3.0,!=3.1,!=3.2,!=3.3,!=3.4|>=3.10,<3.11.0a0|>=3.8|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0|2.7.*|>=3.6']
sphinx-tabs -> python[version='>=3.6']
pylibefp -> qcelemental[version='>=0.26.0,<1.0a0'] -> python[version='3.10.*|3.8.*|>=3.6.0|3.9.*|3.11.*|>=3.6']
dftd3-python[version='>=1.0'] -> cffi -> python[version='2.7.*|3.5.*|3.6.*|3.6.12|3.6.12|3.7.10|3.7.10|3.7.12|3.8.12|3.8.16|3.9.16|3.9.18|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|3.9.10|>=3.6,<3.7.0a0|3.7.9|3.6.9|3.6.9|3.6.9|>=2.7,<2.8.0a0|3.6.9|>=3.5,<3.6.0a0|3.4.*|3.11.*|3.10.*|3.9.*|3.8.*',build='1_73_pypy|3_73_pypy|4_73_pypy|1_73_pypy|0_73_pypy|0_73_pypy|1_73_pypy|0_73_pypy|0_73_pypy|0_73_pypy|0_73_pypy|5_73_pypy|5_73_pypy|2_73_pypy|0_73_pypy']
nbsphinx -> python[version='2.7.*|3.5.*|3.6.*|>=3.5|>=3.6|3.4.*']
toml -> python[version='2.7.*|3.5.*|3.6.*|>=2.7']
pytest[version='<8'] -> colorama -> python[version='2.7|>=3.4|3.10.*|3.11.*|>=2.7,!=3.0.*,!=3.1.*,!=3.2.*,!=3.3.*,!=3.4.*|>=2.7|>=3.6|>=3|>=3.5|3.8.*|3.9.*|3.7.*|>=3.4|>=3.8.0a,<3.9.0a0|>=3.12.0rc3,<3.13.0a0']
qcportal -> msgpack-python -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*|>=2.7|>=3|>=3.6.0|>=3.7,<4.0|>=3.6,<4.0|2.7.*|>=3.5|>=3.5']
qcelemental -> python[version='>=3.6,<3.7.0a0|>=3.6|>=3.6.0|>=3.7,<3.8.0a0']
basis_set_exchange -> argcomplete -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.6|>=3.7|>=3.8|>=3.5,<3.6.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.8,<3.9.0a0|3.4.*|>=3.10,<3.11.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.11,<3.12.0a0|>=3.12.0rc3,<3.13.0a0|2.7|>=3.5|>=2.7']
postgresql -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.5,<3.6.0a0|>=3.6,<3.7.0a0|3.4.*']
ipykernel -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.7,<3.8.0a0|>=3.7|>=3.8|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*']
pydantic=1 -> python[version='>=3.10,<3.11.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0']
optking -> msgpack-python[version='>=1.0'] -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.6.0|>=3.6|>=3.5,<3.6.0a0|3.4.*']
networkx -> python[version='2.7.*|3.5.*|3.6.*|>=3.10|>=3.9|>=3.8|>=3.6|>=3.5|3.4.*']
psi4::sphinx-psi-theme -> cloud_sptheme -> python[version='3.4.*|>=2.7|>=3.9|>=3.8|>=3.7|>=3.5|>=3.6,<3.7.0a0|>=2.7,<2.8.0a0|>=3.5,<3.6.0a0|>=3.8,<3.9.0a0|>=3.11,<3.12.0a0|>=3.10,<3.11.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.12.0rc3,<3.13.0a0']
autodoc-pydantic=1 -> pydantic[version='>=1.5,<2.0.0'] -> python[version='>=3.10,<3.11.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.11,<3.12.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.9|>=3.8|>=3.7|>=3.6|>=3.5']
pybind11[version='>=2.10.*,<2.12.0'] -> python_abi=3.10[build=*_cp310] -> python[version='3.10.*|3.8.*|3.11.*|3.9.*|3.7.*']
libecpint -> python_abi=3.11[build=*_cp311] -> python[version='3.10.*|3.11.*|3.8.*|3.9.*|3.7.*']
qcfractal -> python[version='>=3.10,<3.11.0a0|>=3.8|>=3.8,<3.9.0a0|>=3.9,<3.10.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.6']
qcengine -> python[version='>=3.6']
sphinx-autodoc-typehints -> python[version='3.5.*|3.6.*|>=3|>=3.5|>=3.7|>=3.8|>=3.9']
python=3.12
pymdi -> python[version='>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.12,<3.13.0a0|>=3.9,<3.10.0a0|>=3.8,<3.9.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0']
basis_set_exchange -> python[version='>=3.5']
msgpack-python -> python[version='2.7.*|3.5.*|3.6.*|>=2.7,<2.8.0a0|>=3.10,<3.11.0a0|>=3.11,<3.12.0a0|>=3.9,<3.10.0a0|>=3.12,<3.13.0a0|>=3.8,<3.9.0a0|>=3.12.0rc3,<3.13.0a0|>=3.7,<3.8.0a0|>=3.6,<3.7.0a0|>=3.5,<3.6.0a0|3.4.*']
pygdma -> python_abi=3.8[build=*_cp38] -> python[version='3.10.*|3.8.*|3.9.*|3.11.*']

Package libcurl conflicts for:
cmake -> curl[version='>=7.61.1,<9.0a0'] -> libcurl[version='7.61.1|7.61.1|7.62.0|7.62.0|7.63.0|7.63.0|7.64.0|7.64.0|7.64.0|7.64.0|7.64.1|7.64.1|7.65.2|7.65.3|7.68.0|7.68.0|7.69.1|7.71.0|7.71.1|7.71.1|7.71.1|7.71.1|7.71.1|7.71.1|7.71.1|7.71.1|7.75.0|7.76.0|7.76.1|7.76.1|7.76.1|7.77.0|7.78.0|7.79.0|7.79.1|7.79.1|7.79.1|7.80.0|7.80.0|7.80.0|7.81.0|7.81.0|7.82.0|7.82.0|7.83.0|7.83.0|7.83.1|7.83.1|7.85.0|7.85.0|7.86.0|7.86.0|7.86.0|7.86.0|7.86.0|7.86.0|7.87.0|7.87.0|7.88.0|7.88.1|7.88.1|8.0.0|8.0.1|8.1.0|8.1.1|8.1.2|8.1.2|8.2.0|8.2.1|8.3.0|8.4.0|8.5.0|8.6.0|8.7.1',build='hbdb9355_2|h01ee5af_1002|hbdb9355_0|h01ee5af_1000|hbdb9355_0|hda55be3_0|hf7181ac_1|hda55be3_0|hda55be3_0|hda55be3_0|hf7181ac_1|hf7181ac_0|hcdd3856_0|hcdd3856_0|hcdd3856_1|hcdd3856_3|hcdd3856_4|hcdd3856_6|hcdd3856_8|hc4aaa36_0|hc4aaa36_1|h2574ce0_0|h2574ce0_0|h2574ce0_0|h2574ce0_0|h494985f_0|h2574ce0_0|h494985f_1|h494985f_0|h2574ce0_0|h2283fc2_0|h2283fc2_0|h2283fc2_0|h2283fc2_0|h2283fc2_0|h7bff187_1|h6312ad2_2|hdc1c0ab_0|hdc1c0ab_0|hdc1c0ab_0|hdc1c0ab_1|hca28451_1|hca28451_0|h409715c_0|h409715c_0|h409715c_0|h588be90_0|h588be90_0|h6312ad2_0|hdc1c0ab_2|h2283fc2_1|h7bff187_0|h7bff187_0|h7bff187_0|h7bff187_0|h7bff187_0|h494985f_1|h2574ce0_1|h2574ce0_2|hc4aaa36_0|hc4aaa36_0|hcdd3856_5|hcdd3856_2|hf7181ac_5|hda55be3_4|h541490c_2|h01ee5af_0|h01ee5af_1000']
openfermion=1 -> hdf5=1.10.6 -> libcurl[version='>=7.71.1,<9.0a0']
cmake -> libcurl[version='>=7.64.1,<9.0a0|>=7.71.1,<9.0a0|>=7.75.0,<9.0a0|>=7.76.0,<9.0a0|>=7.76.1,<9.0a0|>=7.77.0,<9.0a0|>=7.78.0,<9.0a0|>=7.79.0,<9.0a0|>=7.81.0,<9.0a0|>=7.82.0,<9.0a0|>=7.83.1,<9.0a0|>=7.86.0,<9.0a0|>=7.87.0,<9.0a0|>=7.88.1,<9.0a0|>=8.1.0,<9.0a0|>=8.2.1,<9.0a0|>=8.3.0,<9.0a0|>=8.4.0,<9.0a0|>=8.5.0,<9.0a0|>=8.6.0,<9.0a0|>=8.7.1,<9.0a0']
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> libcurl[version='>=8.2.1,<9.0a0|>=8.4.0,<9.0a0|>=8.7.1,<9.0a0']
qcfractal -> mongodb -> libcurl[version='>=7.69.1,<9.0a0|>=7.71.1,<9.0a0|>=7.75.0,<9.0a0|>=7.76.0,<9.0a0|>=7.76.1,<9.0a0|>=7.77.0,<9.0a0|>=7.78.0,<9.0a0|>=7.79.0,<9.0a0|>=7.79.1,<9.0a0|>=7.80.0,<9.0a0|>=7.81.0,<9.0a0|>=7.82.0,<9.0a0|>=7.83.1,<9.0a0|>=7.85.0,<9.0a0|>=8.4.0,<9.0a0|>=8.7.1,<9.0a0']
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> libcurl[version='>=7.71.1,<9.0a0|>=7.83.1,<9.0a0|>=7.87.0,<9.0a0|>=8.2.1,<9.0a0|>=8.4.0,<9.0a0|>=8.7.1,<9.0a0']

Package qcportal conflicts for:
qcportal
qcfractal -> qcfractalcompute=0.54.1 -> qcportal[version='0.50.*|0.51.*|0.52.*|0.53.*|0.54.*|0.54.1.*']

Package libzlib conflicts for:
pcmsolver -> libpcm[version='>=1.2.3,<1.2.4.0a0'] -> libzlib[version='1.2.11|1.2.11|1.2.11|1.2.12|1.2.12|1.2.12|1.2.12|1.2.12|1.2.13|1.2.13|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0|1.3.1|1.3',build='hd590300_0|hd590300_0|h166bdaf_0|h166bdaf_1|h166bdaf_2|h166bdaf_3|hd590300_5|h166bdaf_4|h166bdaf_4|h166bdaf_1014|h36c2ea0_1013|h36c2ea0_1012']
numpy -> python[version='>=3.9,<3.10.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
qcfractal -> python[version='>=3.8'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
sphinx -> python[version='>=3.9'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
python=3.12 -> libzlib[version='>=1.2.13,<1.3.0a0']
pip -> python[version='>=3.7'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
qcengine -> python[version='>=3.6'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
pytest-xdist -> python[version='>=3.7'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
openfermion=1 -> python[version='>=3.6'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
pymdi -> python[version='>=3.12,<3.13.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
geometric -> python[version='>=3.7'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
libecpint -> python[version='>=3.11,<3.12.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
postgresql -> libxml2[version='>=2.12.6,<3.0a0'] -> libzlib[version='1.2.11|1.2.11|1.2.11|1.2.12|1.2.12|1.2.12|1.2.12|1.2.12|1.2.13|1.2.13|1.3|1.3.1|>=1.3.1,<1.4.0a0',build='h36c2ea0_1012|h166bdaf_0|h166bdaf_1|h166bdaf_2|h166bdaf_3|hd590300_0|hd590300_5|h166bdaf_4|h166bdaf_4|h166bdaf_1014|h36c2ea0_1013']
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> libzlib[version='1.2.11|1.2.11|1.2.11|1.2.12|1.2.12|1.2.12|1.2.12|1.2.12|1.2.13|1.2.13|>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0',build='h166bdaf_0|h166bdaf_1|h166bdaf_2|h166bdaf_3|hd590300_5|h166bdaf_4|h166bdaf_4|h166bdaf_1014|h36c2ea0_1013|h36c2ea0_1012']
llvm-openmp -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
cmake -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
cmake -> zlib -> libzlib[version='1.2.11|1.2.11|1.2.11|1.2.12|1.2.12|1.2.12|1.2.12|1.2.12|1.2.13|1.2.13|1.3|1.3.1',build='h36c2ea0_1012|h166bdaf_0|h166bdaf_1|h166bdaf_2|h166bdaf_3|hd590300_0|hd590300_5|h166bdaf_4|h166bdaf_4|h166bdaf_1014|h36c2ea0_1013']
zlib -> libzlib[version='1.2.11|1.2.11|1.2.11|1.2.12|1.2.12|1.2.12|1.2.12|1.2.12|1.2.13|1.2.13|1.3|1.3.1',build='h36c2ea0_1012|h166bdaf_0|h166bdaf_1|h166bdaf_2|h166bdaf_3|hd590300_0|hd590300_5|h166bdaf_4|h166bdaf_4|h166bdaf_1014|h36c2ea0_1013']
postgresql -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
qcelemental -> python[version='>=3.6.0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
ipykernel -> python[version='>=3.8'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
toml -> python[version='>=2.7'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
optking -> python[version='>=3.7'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> libzlib[version='>=1.2.13,<1.3.0a0']
nbsphinx -> python[version='>=3.6'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
scipy -> python[version='>=3.11,<3.12.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.13,<1.3.0a0|>=1.2.12,<1.3.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
basis_set_exchange -> python[version='>=3.5'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
memory_profiler -> python[version='>=3.5'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
networkx -> python[version='>=3.10'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
i-pi -> python[version='>=3.6'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
qcportal -> python[version='>=3.8'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
adcc -> python[version='>=3.10,<3.11.0a0'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
python-graphviz -> graphviz[version='>=2.46.1'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
sphinx-tabs -> python[version='>=3.6'] -> libzlib[version='>=1.2.11,<1.3.0a0|>=1.2.12,<1.3.0a0|>=1.2.13,<1.3.0a0']
llvm-openmp -> zstd[version='>=1.5.2,<1.6.0a0'] -> libzlib[version='>=1.2.12,<1.3.0a0']

Package sqlite conflicts for:
qcengine -> python[version='>=3.6'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
memory_profiler -> python[version='>=3.5'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
scipy -> python[version='>=3.9,<3.10.0a0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.35.4,<4.0a0|3.9.*']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
basis_set_exchange -> python[version='>=3.5'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
ninja -> pypy3.6[version='>=7.3.1'] -> sqlite[version='>=3.30.1,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0']
qcportal -> python[version='>=3.8'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
ipykernel -> python[version='>=3.8'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.35.4,<4.0a0|3.9.*']
adcc -> python[version='>=3.10,<3.11.0a0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> sqlite[version='>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.35.4,<4.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> sqlite[version='>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> sqlite[version='>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.35.4,<4.0a0|3.9.*']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.35.4,<4.0a0']
libecpint -> python[version='>=3.8,<3.9.0a0'] -> sqlite[version='>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.38.5,<4.0a0']
toml -> python[version='>=2.7'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
optking -> python[version='>=3.7'] -> sqlite[version='>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
postgresql -> python[version='>=3.5,<3.6.0a0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|3.9.*|>=3.37.0,<4.0a0|>=3.36.0,<4.0a0|>=3.34.0,<4.0a0|>=3.33.0,<4.0a0|>=3.32.3,<4.0a0|>=3.30.1,<4.0a0|>=3.28.0,<4.0a0|>=3.26.0,<4.0a0|>=3.25.3,<4.0a0|>=3.25.2,<4.0a0']
python-graphviz -> python[version='>=3'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
networkx -> python[version='>=3.10'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
pyddx -> pypy3.9[version='>=7.3.13'] -> sqlite[version='>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.35.4,<4.0a0|3.9.*']
qcelemental -> python[version='>=3.6.0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
i-pi -> python[version='>=3.6'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.35.4,<4.0a0|3.9.*']
geometric -> python[version='>=3.7'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
nbsphinx -> python[version='>=3.6'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
pytest-xdist -> python[version='>=3.7'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
sphinx-tabs -> python[version='>=3.6'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
pymdi -> pypy3.9[version='>=7.3.15'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.35.4,<4.0a0']
sphinx -> python[version='>=3.9'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.39.2,<4.0a0|>=3.39.1,<4.0a0|>=3.38.2,<4.0a0|>=3.35.4,<4.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
openfermion=1 -> python[version='>=3.6'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
pip -> python[version='>=3.7'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
pcmsolver -> python -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
pylibefp -> pypy3.9[version='>=7.3.12'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|3.9.*']
ambit -> python[version='>=3.9,<3.10.0a0'] -> sqlite[version='>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0']
qcfractal -> python[version='>=3.8'] -> sqlite[version='3.13.*|3.20.*|>=3.24.0,<4.0a0|>=3.25.1,<4.0a0|>=3.25.2,<4.0a0|>=3.25.3,<4.0a0|>=3.26.0,<4.0a0|>=3.28.0,<4.0a0|>=3.30.1,<4.0a0|>=3.32.3,<4.0a0|>=3.33.0,<4.0a0|>=3.34.0,<4.0a0|>=3.35.5,<4.0a0|>=3.36.0,<4.0a0|>=3.37.0,<4.0a0|>=3.37.1,<4.0a0|>=3.38.5,<4.0a0|>=3.35.4,<4.0a0']

Package requests conflicts for:
qcportal -> requests
scipy -> pooch -> requests[version='>=2.19.0']
sphinx-tabs -> sphinx[version='>=2'] -> requests[version='>=2.25.0|>=2.5.0']
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> requests[version='>=2.0.0|>=2.25.0|>=2.5.0']
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> requests[version='>=2.25.0|>=2.5.0']
openfermion=1 -> requests[version='>=2.18|~=2.18']
sphinx -> requests[version='>=2.0.0|>=2.25.0|>=2.5.0']
openfermionpsi4 -> openfermion[version='>=0.5'] -> requests[version='>=2.18|~=2.18']
nbsphinx -> sphinx -> requests[version='>=2.0.0|>=2.25.0|>=2.5.0']
qcfractal -> requests
sphinx-automodapi -> sphinx[version='>=4'] -> requests[version='>=2.0.0|>=2.25.0|>=2.5.0']
qcfractal -> geoip2 -> requests[version='>=2.24.0,<3.0.0']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> requests[version='>=2.0.0|>=2.25.0|>=2.5.0']

Package typing-extensions conflicts for:
pydantic=1 -> typing-extensions[version='>=3.7.4.3|>=4.1.0|>=4.2.0']
qcfractal -> alembic -> typing-extensions[version='>=3.7.4.3|>=4.1.0|>=4.2.0|>=4|>=4.6.0|>=4.6.1']
autodoc-pydantic=1 -> pydantic[version='>=1.5,<2.0.0'] -> typing-extensions[version='>=3.7.4.3|>=4.1.0|>=4.2.0|>=4.6.1']
qcportal -> pydantic[version='>=1.10,<3.0a0'] -> typing-extensions[version='>=3.7.4.3|>=4.1.0|>=4.2.0|>=4.6.1']
qcelemental -> pydantic[version='>=1.8.2'] -> typing-extensions[version='>=3.7.4.3|>=4.1.0|>=4.2.0|>=4.6.1']
qcengine -> pydantic[version='>=1.8.2'] -> typing-extensions[version='>=3.7.4.3|>=4.1.0|>=4.2.0|>=4.6.1']

Package pydantic conflicts for:
autodoc-pydantic=1 -> pydantic[version='>=1.5|>=1.5,<2.0.0']
pylibefp -> qcelemental[version='>=0.26.0,<1.0a0'] -> pydantic[version='>=0.30.1|>=0.32|>=0.32,<1.0|>=1.0.0|>=1.5.0,!=1.6.0|>=1.5.0,!=1.6.0,!=1.8.0|>=1.8.2|>=1.8.2,<2.0']
qcengine -> qcelemental[version='>=0.24.0,<0.26.0'] -> pydantic[version='>=0.19.*|>=0.32|>=0.32,<1.0|>=1.5.0,!=1.6.0|>=1.5.0,!=1.6.0,!=1.8.0|>=1.8.2,<2.0']
pydantic=1
qcelemental -> pydantic[version='>=0.18.*|>=0.19.*|>=0.20.*|>=0.30.1|>=0.32|>=0.32,<1.0|>=1.0.0|>=1.5.0,!=1.6.0|>=1.5.0,!=1.6.0,!=1.8.0|>=1.8.2|>=1.8.2,<2.0']
qcportal -> qcelemental -> pydantic[version='>=0.18.*|>=0.19.*|>=0.20.*|>=0.30.1|>=0.32|>=0.32,<1.0|>=1.0.0|>=1.5.0,!=1.6.0|>=1.5.0,!=1.6.0,!=1.8.0|>=1.8.2|>=1.8.2,<2.0']
qcfractal -> pydantic[version='>=0.20|>=0.30.1|>=0.32.0']
optking -> qcelemental[version='>=0.21.0'] -> pydantic[version='>=1.8.2|>=1.8.2,<2.0']
qcfractal -> qcfractal-core[version='>=0.15.8.1,<0.15.9.0a0'] -> pydantic[version='>=0.18.*|>=0.20.*|>=0.32|>=0.32,<1.0|>=1.0.0|>=1.4.0|>=1.8.2|>=1.8.2,<2.0|>=1.5.0,!=1.6.0,!=1.8.0|>=1.5.0,!=1.6.0|>=0.19.*']
qcengine -> pydantic[version='>=0.18.*|>=0.20.*|>=0.30.1|>=1.0.0|>=1.8.2']
qcportal -> pydantic[version='<2.0|>=1.10,<2.0|>=1.10,<3.0a0|>=1.4,<2|>=1.4,<2.0a0|>=1.0,<2.0a0|>=0.32,<1.0,<2.0a0|>=0.32,<2.0a0|>=0.30.1,<2.0a0|>=0.20,<2.0a0']

Package pypy3.6 conflicts for:
pcmsolver -> python -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
dftd3-python[version='>=1.0'] -> cffi -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3|>=7.3.2|>=7.3.1']
pylibefp -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
postgresql -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
openfermion=1 -> numpy[version='>=1.11.0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
dftd4-python -> pypy3.6[version='>=7.3.3']
qcfractal -> bcrypt -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
dftd4-python -> cffi -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.2|>=7.3.1']
sphinx -> docutils[version='>=0.14,<0.20'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.2|>=7.3.3|>=7.3.1']
msgpack-python -> pypy3.6[version='>=7.3.2|>=7.3.3']
ipykernel -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
scipy -> pypy3.6[version='>=7.3.1|>=7.3.2']
toml -> python[version='>=2.7'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
networkx -> numpy[version='>=1.19'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
ambit -> numpy -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
qcelemental -> numpy[version='>=1.12.0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
qcengine -> psutil -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
cppe==0.3.1 -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
sphinx-autodoc-typehints -> python[version='>=3.5'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
python-graphviz -> python[version='>=3'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
sphinx-tabs -> python[version='>=3.6'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3|>=7.3.2']
pip -> setuptools -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
numpy -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
nbsphinx -> docutils -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
adcc -> numpy[version='>=1.14'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
geometric -> numpy[version='>=1.18,<2.0a0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
ipykernel -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
cppe==0.3.1 -> pypy3.6[version='>=7.3.3']
ninja -> python_abi==3.6[build=*_pypy36_pp73] -> pypy3.6=7.3
ninja -> pypy3.6[version='>=7.3.1']
scipy -> numpy[version='>=1.19.5,<2.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3']
basis_set_exchange -> python[version='>=3.5'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3|>=7.3.2|>=7.3.1']
openfermionpsi4 -> python[version='>=3.4'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3|>=7.3.2|>=7.3.1']
msgpack-python -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
pyddx -> numpy[version='>=1.14'] -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
i-pi -> numpy -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
qcportal -> msgpack-python -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
pytest[version='<8'] -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
pytest[version='<8'] -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
optking -> msgpack-python[version='>=1.0'] -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
pydantic=1 -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
pymdi -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
memory_profiler -> psutil -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.1|>=7.3.2|>=7.3.3']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3|>=7.3.2']
pytest-xdist -> pytest[version='>=6.2.0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*|>=7.3.3|>=7.3.2|>=7.3.1']
numpy -> python[version='>=3.6,<3.7.0a0'] -> pypy3.6[version='7.3.*|7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
pymdi -> pypy3.6[version='>=7.3.1|>=7.3.2|>=7.3.3']
autodoc-pydantic=1 -> python[version='>=3.6,<4.0'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']
sphinx-automodapi -> python[version='>=3.6'] -> pypy3.6[version='7.3.0.*|7.3.1.*|7.3.2.*|7.3.3.*']

Package _libgcc_mutex conflicts for:
libint -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
dftd3-python[version='>=1.0'] -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
libxc-c -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
pyddx -> _openmp_mutex[version='>=4.5'] -> _libgcc_mutex==0.1=conda_forge
cmake -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
doxygen -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
scipy -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
zlib -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
cxx-compiler -> libgcc-ng[version='>=9.3.0'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
pcmsolver -> libgcc-ng[version='>=7.5.0'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
c-compiler -> libgcc-ng[version='>=9.3.0'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
pymdi -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
pygdma -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
einsums[build=mkl*] -> _openmp_mutex=[build=*_llvm] -> _libgcc_mutex==0.1=conda_forge
eigen -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
pydantic=1 -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
ambit -> _openmp_mutex[version='>=4.5'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
llvm-openmp -> libgcc-ng[version='>=7.3.0'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
range-v3 -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
postgresql -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
libecpint -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
numpy -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
dkh -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
cppe==0.3.1 -> _openmp_mutex[version='>=4.5'] -> _libgcc_mutex==0.1=conda_forge
dftd4-python -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
ninja -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
pylibefp -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
gcp-correction -> _openmp_mutex[version='>=4.5'] -> _libgcc_mutex==0.1=conda_forge
msgpack-python -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
gau2grid -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
python=3.12 -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge
fortran-compiler -> libgcc-ng[version='>=9.3.0'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
adcc -> libgcc-ng[version='>=12'] -> _libgcc_mutex[version='*|0.1',build='conda_forge|main']
pybind11[version='>=2.10.*,<2.12.0'] -> libgcc-ng[version='>=12'] -> _libgcc_mutex==0.1=conda_forge

Package libcblas conflicts for:
networkx -> numpy[version='>=1.19'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
qcportal -> numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
dftd4-python -> numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
dftd3-python[version='>=1.0'] -> numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
scipy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
geometric -> numpy[version='>=1.18,<2.0a0'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
qcfractal -> numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
blas-devel -> libcblas[version='3.8.0|3.9.0',build='7_h6e990d7_netlib|5_h92ddd45_netlib|7_openblas|8_openblas|9_mkl|10_blis|10_mkl|11_linux64_blis|11_linux64_openblas|11_linux64_mkl|13_linux64_openblas|14_linux64_openblas|15_linux64_blis|18_linux64_openblas|18_linux64_blis|19_linux64_mkl|19_linux64_openblas|20_linux64_blis|20_linux64_openblas|22_linux64_openblas|22_linux64_mkl|22_linux64_blis|21_linux64_mkl|21_linux64_openblas|21_linux64_blis|20_linux64_mkl|19_linux64_blis|17_linux64_openblas|17_linux64_blis|16_linux64_mkl|16_linux64_openblas|16_linux64_blis|15_linux64_mkl|15_linux64_openblas|14_linux64_mkl|14_linux64_blis|13_linux64_mkl|13_linux64_blis|12_linux64_mkl|12_linux64_openblas|12_linux64_blis|10_openblas|9_openblas|9_blis|8_mkl|8_blis|7_mkl|7_blis|0_h86c2bf4_netlib']
adcc -> numpy[version='>=1.14'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
qcelemental -> numpy[version='>=1.12.0'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
ambit -> numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
blas-devel -> liblapacke==3.9.0[build=*netlib] -> libcblas[version='3.8.0.*|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.9.0|3.9.0|3.9.0|3.9.0.*|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0',build='14_blis|14_openblas|14_mkl|15_mkl|17_openblas|0_h6e990d7_netlib|0_blis|0_openblas|2_blis|2_openblas|4_blis|5_openblas|6_openblas|6_mkl|6_blis|5_mkl|5_blis|4_mkl|4_openblas|3_openblas|3_blis|21_mkl|20_mkl|19_mkl|18_mkl|16_mkl|16_blis|16_openblas|15_openblas|15_blis']
openfermion=1 -> numpy[version='>=1.11.0'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
pyddx -> numpy[version='>=1.26.0,<2.0a0'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
optking -> numpy[version='>=1.21'] -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
i-pi -> numpy -> libcblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']

Package ipython conflicts for:
ipykernel -> matplotlib-inline[version='>=0.1'] -> ipython
ipykernel -> ipython[version='>=4.0|>=5.0|>=7.23.1|>=7.23.1,<8.0']

Package pypy3.7 conflicts for:
openfermion=1 -> numpy[version='>=1.11.0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
ipykernel -> ipython[version='>=7.23.1'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.5']
openfermionpsi4 -> python[version='>=3.4'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.7|>=7.3.5|>=7.3.4|>=7.3.3']
qcfractal -> bcrypt -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.7|>=7.3.5|>=7.3.4']
dftd3-python[version='>=1.0'] -> cffi -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.7|>=7.3.5|>=7.3.4|>=7.3.3']
scipy -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
pymdi -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
msgpack-python -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
sphinx-automodapi -> python[version='>=3.7'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
pymdi -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
dftd4-python -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.7']
cppe==0.3.1 -> pypy3.7[version='>=7.3.3|>=7.3.5|>=7.3.7']
nbsphinx -> docutils -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.7|>=7.3.4|>=7.3.5']
pip -> python[version='>=3.7'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.7|>=7.3.5|>=7.3.3']
dftd4-python -> cffi -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.5']
qcelemental -> numpy[version='>=1.12.0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
pytest[version='<8'] -> python[version='>=3.7'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
cppe==0.3.1 -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
ambit -> numpy -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
numpy -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
pyddx -> numpy[version='>=1.14'] -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
sphinx -> docutils[version='>=0.18.1,<0.22'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.5|>=7.3.7|>=7.3.4']
sphinx-autodoc-typehints -> python[version='>=3.7'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
pydantic=1 -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.7']
pytest[version='<8'] -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
scipy -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
geometric -> numpy[version='>=1.18,<2.0a0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
sphinx-tabs -> docutils[version='>=0.18.0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.7|>=7.3.3']
pytest-xdist -> pytest[version='>=6.2.0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.7|>=7.3.3|>=7.3.4']
i-pi -> numpy -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
networkx -> matplotlib-base[version='>=3.4'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
pydantic=1 -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.*|7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
msgpack-python -> pypy3.7[version='>=7.3.3|>=7.3.7']
adcc -> numpy[version='>=1.14'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
qcengine -> psutil -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.7|>=7.3.4|>=7.3.5']
toml -> python[version='>=2.7'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
libecpint -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
memory_profiler -> psutil -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.7']
pcmsolver -> python -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
basis_set_exchange -> python[version='>=3.5'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.7|>=7.3.5|>=7.3.3']
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
numpy -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.5|>=7.3.7']
ipykernel -> pypy3.7[version='>=7.3.3|>=7.3.4|>=7.3.7']
qcportal -> msgpack-python -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.7|>=7.3.5|>=7.3.4']
python-graphviz -> python[version='>=3'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']
optking -> msgpack-python[version='>=1.0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.7|>=7.3.5|>=7.3.4']
autodoc-pydantic=1 -> pydantic[version='>=1.5,<2.0.0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*|>=7.3.3|>=7.3.4|>=7.3.7']
pylibefp -> python[version='>=3.7,<3.8.0a0'] -> pypy3.7[version='7.3.3.*|7.3.4.*|7.3.5.*|7.3.7.*']

Package llvm-openmp conflicts for:
ambit -> _openmp_mutex[version='>=4.5'] -> llvm-openmp[version='>=10.0.0|>=11.0.0|>=12.0.1|>=9.0.1|>=18.1.3|>=18.1.2|>=17.0.6|>=17.0.3|>=16.0.6|>=16.0.1|>=15.0.7|>=15.0.6|>=14.0.3|>=11.1.0']
pyddx -> _openmp_mutex[version='>=4.5'] -> llvm-openmp[version='>=9.0.1']
cppe==0.3.1 -> _openmp_mutex[version='>=4.5'] -> llvm-openmp[version='>=9.0.1']
numpy -> openblas[version='>=0.2.15'] -> llvm-openmp[version='>=10.0.0|>=10.0.1|>=11.0.0|>=11.1.0|>=12.0.1|>=13.0.1|>=14.0.4|>=16.0.1|>=16.0.6|>=17.0.5|>=17.0.6|>=18.1.2|>=9.0.1']
dftd4-python -> _openmp_mutex[version='>=4.5'] -> llvm-openmp[version='>=9.0.1']
libblas[build=*mkl] -> mkl[version='>=2024.1.0,<2025.0a0'] -> llvm-openmp[version='>=10.0.0|>=11.0.0|>=11.1.0|>=12.0.1|>=14.0.3|>=15.0.6|>=16.0.6|>=17.0.3|>=17.0.6|>=18.1.2|>=18.1.3|>=9.0.1']
blas-devel -> openblas=0.3.27 -> llvm-openmp[version='>=10.0.0|>=10.0.1|>=11.0.0|>=11.1.0|>=12.0.1|>=13.0.1|>=14.0.3|>=15.0.6|>=16.0.1|>=16.0.6|>=17.0.3|>=17.0.5|>=17.0.6|>=18.1.2|>=18.1.3|>=14.0.4|>=9.0.1']
gcp-correction -> _openmp_mutex[version='>=4.5'] -> llvm-openmp[version='>=9.0.1']
llvm-openmp

Package setuptools conflicts for:
pytest-xdist -> pytest[version='>=4.4.0'] -> setuptools[version='>=40.0']
sphinx-tabs -> pygments -> setuptools
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> setuptools
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> setuptools
adcc -> pandas[version='>=0.25.0'] -> setuptools[version='<60.0.0']
qcelemental -> pint[version='>=0.10.0'] -> setuptools
networkx -> setuptools
qcportal -> pandas -> setuptools[version='<60.0.0']
ipykernel -> setuptools[version='>=60']
nbsphinx -> jinja2 -> setuptools
optking -> qcengine[version='>=0.21.0'] -> setuptools
pytest[version='<8'] -> setuptools[version='>=40.0']
sphinx-autodoc-typehints -> sphinx[version='>=3.0'] -> setuptools
qcfractal -> gunicorn -> setuptools[version='<60.0.0|>=3.0']
sphinx-automodapi -> sphinx[version='>=4'] -> setuptools
networkx -> pandas[version='>=1.3'] -> setuptools[version='<60.0.0']
ipykernel -> ipython[version='>=7.23.1'] -> setuptools[version='>=18.5']
qcengine -> setuptools
pytest-xdist -> setuptools
basis_set_exchange -> jsonschema -> setuptools
python=3.12 -> pip -> setuptools
adcc -> setuptools
openfermion=1 -> networkx -> setuptools
geometric -> setuptools
sphinx -> setuptools
pip -> setuptools

Package packaging conflicts for:
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> packaging[version='>=21.0']
ipykernel -> packaging
openfermion=1 -> deprecation -> packaging
qcfractal -> gunicorn -> packaging
pytest[version='<8'] -> packaging
sphinx-tabs -> sphinx[version='>=2'] -> packaging[version='>=21.0']
nbsphinx -> sphinx -> packaging[version='>=21.0']
qcelemental -> pint[version='>=0.10.0'] -> packaging
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> packaging[version='>=21.0']
networkx -> matplotlib-base[version='>=3.4'] -> packaging[version='>=20.0']
pip -> wheel -> packaging[version='>=20.2']
qcportal -> packaging
pytest-xdist -> pytest[version='>=6.2.0'] -> packaging
sphinx-automodapi -> sphinx[version='>=4'] -> packaging[version='>=21.0']
scipy -> pooch -> packaging[version='>=20.0']
sphinx -> packaging[version='>=21.0']
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> packaging[version='>=21.0']

Package pypy3.8 conflicts for:
adcc -> numpy[version='>=1.14'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
nbsphinx -> docutils -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
ipykernel -> debugpy[version='>=1.6.5'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
scipy -> pypy3.8[version='>=7.3.11|>=7.3.9']
scipy -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.8']
pylibefp -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
python-graphviz -> python[version='>=3'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*']
openfermionpsi4 -> python[version='>=3.4'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.11|>=7.3.9|>=7.3.8']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11|>=7.3.9']
sphinx-tabs -> docutils[version='>=0.18.0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
msgpack-python -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
pcmsolver -> python -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*']
libecpint -> pypy3.8[version='>=7.3.9']
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
pymdi -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*']
sphinx-automodapi -> python[version='>=3.8'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*']
numpy -> pypy3.8[version='>=7.3.11|>=7.3.9|>=7.3.8']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
libecpint -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
pip -> python[version='>=3.7'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.9|>=7.3.8']
dftd3-python[version='>=1.0'] -> cffi -> pypy3.8[version='7.3.*|7.3.11.*|>=7.3.9|7.3.8.*|>=7.3.8|7.3.9.*']
ambit -> mkl-service[version='>=2.3.0,<3.0a0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
networkx -> python[version='>=3.8'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.11|>=7.3.9|>=7.3.8']
i-pi -> numpy -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
cppe==0.3.1 -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
qcportal -> msgpack-python -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
dftd3-python[version='>=1.0'] -> pypy3.8[version='>=7.3.11']
geometric -> numpy[version='>=1.18,<2.0a0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
optking -> msgpack-python[version='>=1.0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
openfermion=1 -> numpy[version='>=1.11.0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
pydantic=1 -> pypy3.8[version='>=7.3.11|>=7.3.9|>=7.3.8']
qcfractal -> bcrypt -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
basis_set_exchange -> python[version='>=3.5'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.11|>=7.3.9|>=7.3.8']
sphinx -> docutils[version='>=0.18.1,<0.22'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
qcelemental -> numpy[version='>=1.12.0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
pyddx -> pypy3.8[version='>=7.3.11|>=7.3.9']
toml -> python[version='>=2.7'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*']
pytest[version='<8'] -> python[version='>=3.7'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
pylibefp -> pypy3.8[version='>=7.3.11']
pygdma -> pypy3.8[version='>=7.3.11']
memory_profiler -> psutil -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
autodoc-pydantic=1 -> pydantic[version='>=1.5,<2.0.0'] -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.11|>=7.3.9|>=7.3.8']
pytest[version='<8'] -> pypy3.8[version='>=7.3.8|>=7.3.9']
pyddx -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*|>=7.3.8']
qcengine -> psutil -> pypy3.8[version='7.3.11.*|>=7.3.11|>=7.3.9|>=7.3.8|7.3.9.*|7.3.8.*']
dftd4-python -> cffi -> pypy3.8[version='7.3.11.*|>=7.3.9|7.3.8.*|>=7.3.11|>=7.3.8|7.3.9.*']
numpy -> python[version='>=3.8,<3.9.0a0'] -> pypy3.8[version='7.3.*|7.3.11.*|7.3.9.*|7.3.8.*']
sphinx-autodoc-typehints -> python[version='>=3.8'] -> pypy3.8[version='7.3.11.*|7.3.9.*|7.3.8.*']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.8[version='>=7.3.11|>=7.3.9']
pytest-xdist -> pytest[version='>=6.2.0'] -> pypy3.8[version='7.3.11.*|>=7.3.8|>=7.3.9|7.3.9.*|7.3.8.*|>=7.3.11']
msgpack-python -> pypy3.8[version='>=7.3.11|>=7.3.9|>=7.3.8']

Package freetype conflicts for:
networkx -> matplotlib-base[version='>=3.4'] -> freetype[version='>=2.10.4,<3.0a0|>=2.12.1,<3.0a0|>=2.9.1,<3.0a0']
python-graphviz -> graphviz[version='>=2.46.1'] -> freetype[version='2.5.*|2.6.*|2.7|2.7.*|2.7|2.8.1|>=2.10.4,<3.0a0|>=2.12.1,<3.0a0|>=2.9.1,<3.0a0']

Package openssl conflicts for:
libecpint -> python[version='>=3.11,<3.12.0a0'] -> openssl[version='>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a']
geometric -> python[version='>=3.7'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
i-pi -> python[version='>=3.6'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> openssl[version='>=3.1.2,<4.0a0|>=3.2.0,<4.0a0|>=3.3.0,<4.0a0']
cmake -> libcurl[version='>=8.7.1,<9.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.8,<4.0a0|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=1.1.1i,<1.1.2a']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
optking -> python[version='>=3.7'] -> openssl[version='>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.1.4,<4.0a0|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a']
memory_profiler -> python[version='>=3.5'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
pcmsolver -> python -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
pymdi -> python[version='>=3.12,<3.13.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a|>=3.1.4,<4.0a0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
qcelemental -> python[version='>=3.6.0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
adcc -> python[version='>=3.10,<3.11.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.4,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.5,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.1.4,<4.0a0|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a']
sphinx-tabs -> python[version='>=3.6'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
nbsphinx -> python[version='>=3.6'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
python=3.12 -> openssl[version='>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0']
postgresql -> libpq==16.1=hedfdc17_5 -> openssl[version='>=3.0.0,<3.2.0a0|>=3.0.3,<3.2.0a0|>=3.0.5,<3.2.0a0|>=3.0.7,<3.2.0a0|>=3.0.8,<3.2.0a0|>=3.1.0,<3.2.0a0|>=3.1.1,<3.2.0a0|>=3.1.2,<3.2.0a0|>=3.1.3,<3.2.0a0|>=3.1.4,<3.2.0a0|>=3.2.0,<3.2.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> openssl[version='>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.1.4,<4.0a0|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.1,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.2,<4.0a0|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a|>=3.1.4,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a']
postgresql -> openssl[version='1.0.*|<3.2|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.1.4,<4.0a0|>=3.1.3,<4.0a0|>=3.1.2,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.8,<4.0a0|>=3.0.7,<4.0a0|>=1.1.1s,<1.1.2a|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a|>=3.0.0,<4.0a0|>=1.1.1l,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1a,<1.1.2a|>=1.0.2p,<1.0.3a|>=1.0.2o,<1.0.3a']
networkx -> python[version='>=3.10'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> openssl[version='>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.1.4,<4.0a0|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a']
pytest-xdist -> python[version='>=3.7'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
ipykernel -> python[version='>=3.8'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
sphinx -> python[version='>=3.9'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.3,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a|>=3.1.4,<4.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> openssl[version='>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.1.4,<4.0a0|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a']
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> openssl[version='>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.2,<4.0a0|>=3.2.0,<4.0a0|>=3.3.0,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.2.1,<4.0a0|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a|>=1.1.1n,<1.1.2a|>=3.0.2,<4.0a0|>=1.1.1l,<1.1.2a|>=3.0.0,<4.0a0|>=1.1.1k,<1.1.2a|>=1.1.1j,<1.1.2a|>=3.1.4,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=3.1.3,<4.0a0']
qcportal -> python[version='>=3.8'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
pip -> python[version='>=3.7'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.0.7,<4.0a0|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.1.1,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a|>=3.1.4,<4.0a0']
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.4,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.5,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.3,<4.0a0|>=3.1.2,<4.0a0']
qcengine -> python[version='>=3.6'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
scipy -> python[version='>=3.11,<3.12.0a0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.4,<4.0a0']
basis_set_exchange -> python[version='>=3.5'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
toml -> python[version='>=2.7'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> openssl[version='>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.1.1,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0|>=3.1.4,<4.0a0|>=3.1.0,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a|>=3.1.2,<4.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
qcfractal -> psycopg2 -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=3.2.1,<4.0a0|>=3.2.0,<4.0a0|>=3.1.3,<4.0a0|>=3.1.2,<4.0a0|>=3.1.1,<4.0a0|>=3.1.0,<4.0a0|>=1.1.1s,<1.1.2a|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=1.1.1q,<1.1.2a|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=1.1.1o,<1.1.2a|>=3.0.2,<4.0a0|>=1.1.1n,<1.1.2a|>=3.0.0,<4.0a0|>=1.1.1l,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1d,<1.1.2a|>=3.1.5,<4.0a0|>=3.0.8,<4.0a0|<3.2|>=3.0.4,<4.0a0|>=1.1.1p,<1.1.2a']
python-graphviz -> python[version='>=3'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
openfermion=1 -> python[version='>=3.6'] -> openssl[version='1.0.*|>=1.0.2o,<1.0.3a|>=1.0.2p,<1.0.3a|>=1.1.1a,<1.1.2a|>=1.1.1d,<1.1.2a|>=1.1.1e,<1.1.2a|>=1.1.1f,<1.1.2a|>=1.1.1g,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a|>=1.1.1j,<1.1.2a|>=1.1.1k,<1.1.2a|>=1.1.1l,<1.1.2a|>=1.1.1n,<1.1.2a|>=1.1.1o,<1.1.2a|>=1.1.1q,<1.1.2a|>=1.1.1s,<1.1.2a|>=3.1.0,<4.0a0|>=3.1.1,<4.0a0|>=3.1.2,<4.0a0|>=3.1.3,<4.0a0|>=3.2.0,<4.0a0|>=3.2.1,<4.0a0|>=3.0.7,<4.0a0|>=3.0.5,<4.0a0|>=3.1.4,<4.0a0|>=3.0.3,<4.0a0|>=3.0.2,<4.0a0|>=3.0.0,<4.0a0']
ninja -> pypy3.6[version='>=7.3.1'] -> openssl[version='>=1.1.1f,<1.1.2a|>=1.1.1h,<1.1.2a|>=1.1.1i,<1.1.2a']

Package libgcc-ng conflicts for:
dftd4-python -> cffi -> libgcc-ng[version='>=4.9|>=7.3.0|>=7.5.0']
ambit -> libblas[version='>=3.9.0,<4.0a0'] -> libgcc-ng[version='>=10.3.0|>=9.3.0|>=9.4.0|>=4.9']
gcp-correction -> libgfortran5[version='>=9.4.0'] -> libgcc-ng[version='>=10.3.0|>=11.4.0|>=12.3.0|>=13.2.0']
msgpack-python -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
libxc-c -> libgcc-ng[version='>=12']
blas-devel -> openblas=0.3.27 -> libgcc-ng[version='>=10.3.0|>=12|>=9.3.0|>=7.5.0|>=9.4.0|>=7.3.0|>=4.9']
range-v3 -> libgcc-ng[version='>=12']
doxygen -> libiconv[version='>=1.17,<2.0a0'] -> libgcc-ng[version='>=10.3.0|>=4.9']
pymdi -> python[version='>=3.7,<3.8.0a0'] -> libgcc-ng[version='>=4.9']
pylibefp -> libgcc-ng[version='>=12|>=7.5.0|>=7.3.0|>=7.2.0']
pymdi -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
msgpack-python -> python[version='>=3.7,<3.8.0a0'] -> libgcc-ng[version='>=4.9']
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.9,<3.10.0a0'] -> libgcc-ng[version='>=10.3.0|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
pyddx -> libblas[version='>=3.9.0,<4.0a0'] -> libgcc-ng[version='>=10.3.0|>=12.3.0|>=13.2.0|>=7.5.0|>=9.3.0|>=9.4.0|>=7.3.0|>=11.4.0|>=4.9']
postgresql -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
doxygen -> libgcc-ng[version='>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
pydantic=1 -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
dftd4-python -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> libgcc-ng[version='>=10.3.0|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
openfermionpsi4 -> python[version='>=3.4'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
libxc-c -> cudatoolkit[version='>=11.2,<12'] -> libgcc-ng[version='>=10.3.0|>=9.4.0|>=9.3.0']
i-pi -> numpy -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
fortran-compiler -> libgcc-ng[version='>=7.3.0|>=7.5.0|>=9.3.0']
ipykernel -> debugpy[version='>=1.6.5'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9|>=7.2.0']
networkx -> python[version='>=3.10'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
pcmsolver -> libpcm[version='>=1.2.3,<1.2.4.0a0'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=4.9']
optking -> msgpack-python[version='>=1.0'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
sphinx-automodapi -> python[version='>=3.8'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
qcportal -> msgpack-python -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
python-graphviz -> graphviz[version='>=2.46.1'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
pydantic=1 -> python[version='>=3.7,<3.8.0a0'] -> libgcc-ng[version='>=4.9']
cxx-compiler -> libgcc-ng[version='>=7.3.0|>=7.5.0|>=9.3.0']
pybind11[version='>=2.10.*,<2.12.0'] -> libgcc-ng[version='>=12']
dftd3-python[version='>=1.0'] -> cffi -> libgcc-ng[version='>=10.3.0|>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
autodoc-pydantic=1 -> pydantic[version='>=1.5,<2.0.0'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
sphinx-tabs -> python[version='>=3.6'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
c-compiler -> libgcc-ng[version='>=7.3.0|>=7.5.0|>=9.3.0']
dkh -> libblas[version='>=3.9.0,<4.0a0'] -> libgcc-ng[version='>=12.3.0|>=13.2.0|>=7.5.0|>=9.3.0']
adcc -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
dftd3-python[version='>=1.0'] -> libgcc-ng[version='>=12']
scipy -> libgfortran5[version='>=12.3.0'] -> libgcc-ng[version='>=11.4.0|>=12.3.0|>=13.2.0|>=7.2.0']
scipy -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
geometric -> numpy[version='>=1.18,<2.0a0'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
pyddx -> libgcc-ng[version='>=12']
pygdma -> libgcc-ng[version='>=12']
adcc -> h5py[version='>=2.9'] -> libgcc-ng[version='>=4.9|>=7.5.0|>=9.3.0']
libecpint -> pugixml[version='>=1.11.4,<1.12.0a0'] -> libgcc-ng[version='>=4.9|>=7.3.0|>=9.3.0']
nbsphinx -> python[version='>=3.6'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
ninja -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
memory_profiler -> psutil -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
zlib -> libgcc-ng[version='>=10.3.0|>=12|>=7.5.0|>=7.3.0|>=4.9']
fortran-compiler -> libgfortran5[version='>=9.3.0'] -> libgcc-ng[version='>=11.4.0|>=12.3.0|>=13.2.0']
libecpint -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.5.0']
ambit -> libgcc-ng[version='>=12|>=7.5.0|>=7.3.0|>=7.2.0']
pylibefp -> python[version='>=3.9,<3.10.0a0'] -> libgcc-ng[version='>=10.3.0|>=9.4.0|>=9.3.0|>=4.9']
basis_set_exchange -> python[version='>=3.5'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
dkh -> libgcc-ng[version='>=12']
pytest[version='<8'] -> python[version='>=3.7'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
sphinx -> python[version='>=3.9'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
toml -> python[version='>=2.7'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
gau2grid -> libgcc-ng[version='>=12|>=9.3.0|>=7.3.0|>=7.2.0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
pip -> python[version='>=3.7'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
qcfractal -> bcrypt -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9|>=7.2.0']
cppe==0.3.1 -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0']
libint -> gmp[version='>=6.1.2,<7.0a0'] -> libgcc-ng[version='>=4.9']
numpy -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
qcelemental -> numpy[version='>=1.12.0'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
llvm-openmp -> libgcc-ng[version='>=7.3.0']
qcengine -> psutil -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
llvm-openmp -> libzlib[version='>=1.2.13,<1.3.0a0'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.5.0']
pytest-xdist -> python[version='>=3.7'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
python=3.12 -> bzip2[version='>=1.0.8,<2.0a0'] -> libgcc-ng[version='>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
pcmsolver -> libgcc-ng[version='>=7.2.0|>=7.3.0|>=7.5.0']
cmake -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
libint -> libgcc-ng[version='>=12|>=7.5.0|>=7.3.0']
gcp-correction -> libgcc-ng[version='>=9.3.0|>=9.4.0']
openfermion=1 -> h5py[version='>=2.8'] -> libgcc-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
cppe==0.3.1 -> python[version='>=3.8,<3.9.0a0'] -> libgcc-ng[version='>=4.9|>=7.3.0|>=7.5.0']
python=3.12 -> libgcc-ng[version='>=12']
eigen -> libgcc-ng[version='>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
einsums[build=mkl*] -> libgcc-ng[version='>=12']

Package sphinxcontrib-websupport conflicts for:
sphinx-autodoc-typehints -> sphinx[version='>=1.4'] -> sphinxcontrib-websupport
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> sphinxcontrib-websupport
sphinx -> sphinxcontrib-websupport
sphinx-automodapi -> sphinx[version='>=1.7'] -> sphinxcontrib-websupport
nbsphinx -> sphinx -> sphinxcontrib-websupport

Package ipykernel conflicts for:
qcportal -> nglview -> ipykernel[version='<4.7']
ipykernel

Package decorator conflicts for:
networkx -> decorator[version='>=3.4.0|>=4.3.0|>=4.3.0,<5']
openfermion=1 -> networkx -> decorator[version='>=3.4.0|>=4.3.0|>=4.3.0,<5']
qcportal -> plotly -> decorator[version='>=4.0.6']
nbsphinx -> traitlets -> decorator
ipykernel -> ipython[version='>=7.23.1'] -> decorator
geometric -> networkx -> decorator[version='>=3.4.0|>=4.3.0|>=4.3.0,<5']
qcfractal -> plotly[version='>=4.0.0'] -> decorator[version='>=4.0.6']

Package xz conflicts for:
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> xz[version='>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0.0a0']
ipykernel -> python[version='>=3.8'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
i-pi -> python[version='>=3.6'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0.0a0']
qcportal -> python[version='>=3.8'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
ninja -> pypy3.6[version='>=7.3.1'] -> xz[version='>=5.2.5,<6.0.0a0']
qcelemental -> python[version='>=3.6.0'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0.0a0']
geometric -> python[version='>=3.7'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
libecpint -> python[version='>=3.11,<3.12.0a0'] -> xz[version='>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
python-graphviz -> python[version='>=3'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
networkx -> python[version='>=3.10'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<5.3.0a0']
openfermionpsi4 -> python[version='>=3.4'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
sphinx-automodapi -> python[version='>=3.8'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
python=3.12 -> xz[version='>=5.2.6,<6.0a0']
pcmsolver -> python -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
nbsphinx -> python[version='>=3.6'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
pymdi -> python[version='>=3.12,<3.13.0a0'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0.0a0']
memory_profiler -> python[version='>=3.5'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> xz[version='>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<5.3.0a0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> xz[version='>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<5.3.0a0']
pip -> python[version='>=3.7'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
llvm-openmp -> zstd[version='>=1.5.2,<1.6.0a0'] -> xz[version='>=5.2.5,<6.0.0a0']
postgresql -> libxml2[version='>=2.12.6,<3.0a0'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.5,<6.0a0']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<5.3.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> xz[version='>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<5.3.0a0']
cmake -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<6.0a0']
ambit -> python[version='>=3.9,<3.10.0a0'] -> xz[version='>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
qcengine -> python[version='>=3.6'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
pytest-xdist -> python[version='>=3.7'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0.0a0']
qcfractal -> python[version='>=3.8'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
basis_set_exchange -> python[version='>=3.5'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
sphinx-tabs -> python[version='>=3.6'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
pytest[version='<8'] -> python[version='>=3.7'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
sphinx -> python[version='>=3.9'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
toml -> python[version='>=2.7'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
scipy -> python[version='>=3.11,<3.12.0a0'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
optking -> python[version='>=3.7'] -> xz[version='>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> xz[version='5.0.*|5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
dftd4-python -> python[version='>=3.10,<3.11.0a0'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0']
openfermion=1 -> python[version='>=3.6'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<5.3.0a0|>=5.2.6,<6.0a0|>=5.2.6,<6.0.0a0']
adcc -> python[version='>=3.10,<3.11.0a0'] -> xz[version='5.2.*|>=5.2.3,<6.0.0a0|>=5.2.4,<6.0.0a0|>=5.2.5,<6.0.0a0|>=5.2.6,<6.0.0a0|>=5.2.6,<6.0a0|>=5.2.6,<5.3.0a0']

Package certifi conflicts for:
qcportal -> requests -> certifi[version='>=2017.4.17']
qcfractal -> requests -> certifi[version='>=2017.4.17']
pip -> setuptools -> certifi[version='>=2016.09|>=2016.9.26']
geometric -> setuptools -> certifi[version='>=2016.09|>=2016.9.26']
qcengine -> setuptools -> certifi[version='>=2016.09|>=2016.9.26']
pytest-xdist -> setuptools -> certifi[version='>=2016.09|>=2016.9.26']
ipykernel -> setuptools -> certifi[version='>=2016.09|>=2016.9.26']
networkx -> matplotlib-base[version='>=3.4'] -> certifi[version='>=2016.09|>=2016.9.26|>=2020.06.20']
openfermion=1 -> requests[version='>=2.18'] -> certifi[version='>=2017.4.17']
pytest[version='<8'] -> setuptools[version='>=40.0'] -> certifi[version='>=2016.09|>=2016.9.26']
sphinx -> requests[version='>=2.25.0'] -> certifi[version='>=2016.09|>=2016.9.26|>=2017.4.17']
adcc -> setuptools -> certifi[version='>=2016.09|>=2016.9.26']

Package libstdcxx-ng conflicts for:
sphinx -> python[version='>=3.9'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
qcengine -> python[version='>=3.6'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
networkx -> python[version='>=3.9'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0|>=4.9']
cppe==0.3.1 -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0']
openfermionpsi4 -> python[version='>=3.4'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
einsums[build=mkl*] -> libstdcxx-ng[version='>=12']
dftd4-python -> numpy -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0|>=4.9|>=9.3.0|>=7.5.0']
dftd3-python[version='>=1.0'] -> numpy -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0|>=4.9|>=9.3.0|>=7.5.0']
postgresql -> libstdcxx-ng[version='>=4.9']
adcc -> libtensorlight[version='>=3.0.1,<3.1.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.5.0|>=9.3.0']
libxc-c -> libstdcxx-ng[version='>=12']
pylibefp -> libstdcxx-ng[version='>=12']
pygdma -> libstdcxx-ng[version='>=12']
libecpint -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.5.0']
doxygen -> libstdcxx-ng[version='>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
ambit -> libstdcxx-ng[version='>=12|>=7.5.0|>=7.3.0|>=7.2.0']
pylibefp -> python[version='>=3.9,<3.10.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
i-pi -> numpy -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0|>=4.9|>=9.3.0|>=7.5.0']
pytest[version='<8'] -> python[version='>=3.7'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
adcc -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0']
sphinx-autodoc-typehints -> python[version='>=3.9'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
openfermion=1 -> numpy[version='>=1.11.0'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0|>=4.9|>=9.3.0|>=7.5.0']
pcmsolver -> libstdcxx-ng[version='>=7.2.0|>=7.3.0|>=7.5.0']
qcportal -> msgpack-python -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
ambit -> hdf5[version='>=1.10.6,<1.10.7.0a0'] -> libstdcxx-ng[version='>=10.3.0|>=9.3.0|>=9.4.0|>=4.9']
python-graphviz -> graphviz[version='>=2.46.1'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
optking -> msgpack-python[version='>=1.0'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
cxx-compiler -> libstdcxx-ng[version='>=7.3.0|>=7.5.0|>=9.3.0']
eigen -> libstdcxx-ng[version='>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
cmake -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
cppe==0.3.1 -> python[version='>=3.8,<3.9.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0']
postgresql -> krb5[version='>=1.21.2,<1.22.0a0'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0']
pybind11[version='>=2.10.*,<2.12.0'] -> libstdcxx-ng[version='>=12']
pip -> python[version='>=3.7'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
memory_profiler -> python[version='>=3.5'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
libxc-c -> cudatoolkit[version='>=11.2,<12'] -> libstdcxx-ng[version='>=10.3.0|>=9.4.0|>=9.3.0']
python=3.12 -> libffi[version='>=3.4,<4.0a0'] -> libstdcxx-ng[version='>=9.4.0']
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
ipykernel -> debugpy[version='>=1.6.5'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.3.0|>=7.5.0|>=9.4.0|>=7.3.0|>=4.9']
fortran-compiler -> binutils -> libstdcxx-ng[version='>=7.3.0']
pygdma -> python[version='>=3.8,<3.9.0a0'] -> libstdcxx-ng[version='>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
pymdi -> python[version='>=3.9,<3.10.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
sphinx-tabs -> python[version='>=3.6'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.9,<3.10.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
nbsphinx -> python[version='>=3.6'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
scipy -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
geometric -> numpy[version='>=1.18,<2.0a0'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
pydantic=1 -> python[version='>=3.8,<3.9.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
libint -> gmp[version='>=6.1.2,<7.0a0'] -> libstdcxx-ng[version='>=4.9']
pytest-xdist -> python[version='>=3.7'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
pyddx -> python[version='>=3.9,<3.10.0a0'] -> libstdcxx-ng[version='>=10.3.0|>=7.5.0|>=9.3.0|>=9.4.0|>=7.3.0|>=4.9']
basis_set_exchange -> python[version='>=3.5'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
toml -> python[version='>=2.7'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
llvm-openmp -> zstd[version='>=1.5.5,<1.6.0a0'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0']
libint -> libstdcxx-ng[version='>=12|>=7.5.0|>=7.3.0']
scipy -> libgcc -> libstdcxx-ng[version='>=7.2.0']
numpy -> python[version='>=3.9,<3.10.0a0'] -> libstdcxx-ng[version='>=7.5.0|>=9.3.0']
sphinx-automodapi -> python[version='>=3.8'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
llvm-openmp -> libstdcxx-ng[version='>=7.3.0']
libecpint -> pugixml[version='>=1.11.4,<1.12.0a0'] -> libstdcxx-ng[version='>=4.9|>=7.3.0|>=9.3.0']
pyddx -> libstdcxx-ng[version='>=12']
msgpack-python -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']
range-v3 -> libstdcxx-ng[version='>=12']
qcfractal -> python[version='>=3.8'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=4.9|>=7.3.0|>=7.5.0|>=9.3.0|>=9.4.0']
numpy -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0|>=4.9']
qcelemental -> numpy[version='>=1.12.0'] -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=7.3.0|>=4.9|>=9.3.0|>=7.5.0']
c-compiler -> binutils -> libstdcxx-ng[version='>=7.3.0']
pcmsolver -> libpcm[version='>=1.2.3,<1.2.4.0a0'] -> libstdcxx-ng[version='>=12|>=9.3.0|>=9.4.0|>=4.9']
ninja -> libstdcxx-ng[version='>=10.3.0|>=12|>=9.4.0|>=9.3.0|>=7.5.0|>=7.3.0|>=4.9']

Package pydantic-core conflicts for:
qcengine -> pydantic[version='>=1.8.2'] -> pydantic-core[version='2.0.1|2.0.2|2.1.2|2.10.0|2.10.1|2.14.1|2.14.3|2.14.5|2.14.6|2.16.1|2.16.2|2.16.3|2.18.1|2.18.2|2.6.3|2.6.1|2.6.0|2.4.0|2.3.0']
qcelemental -> pydantic[version='>=1.8.2'] -> pydantic-core[version='2.0.1|2.0.2|2.1.2|2.10.0|2.10.1|2.14.1|2.14.3|2.14.5|2.14.6|2.16.1|2.16.2|2.16.3|2.18.1|2.18.2|2.6.3|2.6.1|2.6.0|2.4.0|2.3.0']
autodoc-pydantic=1 -> pydantic[version='>=1.5'] -> pydantic-core[version='2.0.1|2.0.2|2.1.2|2.10.0|2.10.1|2.14.1|2.14.3|2.14.5|2.14.6|2.16.1|2.16.2|2.16.3|2.18.1|2.18.2|2.6.3|2.6.1|2.6.0|2.4.0|2.3.0']
qcportal -> pydantic[version='>=1.10,<3.0a0'] -> pydantic-core[version='2.0.1|2.0.2|2.1.2|2.10.0|2.10.1|2.14.1|2.14.3|2.14.5|2.14.6|2.16.1|2.16.2|2.16.3|2.18.1|2.18.2|2.6.3|2.6.1|2.6.0|2.4.0|2.3.0']
qcfractal -> pydantic[version='>=0.32.0'] -> pydantic-core[version='2.0.1|2.0.2|2.1.2|2.10.0|2.10.1|2.14.1|2.14.3|2.14.5|2.14.6|2.16.1|2.16.2|2.16.3|2.18.1|2.18.2|2.6.3|2.6.1|2.6.0|2.4.0|2.3.0']

Package qcengine conflicts for:
optking -> qcengine[version='>=0.21.0']
qcfractal -> qcfractal-core[version='>=0.15.8.1,<0.15.9.0a0'] -> qcengine[version='>=0.17.0|>=0.20.0,<0.21.0|>=0.22']
qcfractal -> qcengine[version='>=0.11.0|>=0.9.0,<0.11|>=0.9.0|>=0.8.2|>=0.6.2|>=0.6.0|>=0.5.1']
qcengine

Package xorg-libx11 conflicts for:
pymdi -> pypy3.9[version='>=7.3.15'] -> xorg-libx11[version='>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
cppe==0.3.1 -> pypy3.8[version='>=7.3.11'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
pylibefp -> pypy3.9[version='>=7.3.12'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
pygdma -> pypy3.9[version='>=7.3.12'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
pytest[version='<8'] -> pypy3.9[version='>=7.3.9'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
libecpint -> pypy3.8[version='>=7.3.9'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
pyddx -> pypy3.9[version='>=7.3.13'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
pydantic=1 -> pypy3.9[version='>=7.3.15'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
scipy -> pypy3.9[version='>=7.3.13'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
msgpack-python -> pypy3.9[version='>=7.3.13'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
dftd3-python[version='>=1.0'] -> pypy3.9[version='>=7.3.13'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
numpy -> pypy3.9[version='>=7.3.15'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']
pybind11[version='>=2.10.*,<2.12.0'] -> pypy3.9[version='>=7.3.12'] -> xorg-libx11[version='>=1.8.4,<2.0a0|>=1.8.6,<2.0a0|>=1.8.7,<2.0a0']

Package mpi4py conflicts for:
adcc -> h5py[version='>=2.9'] -> mpi4py[version='>=3.0']
qcportal -> h5py -> mpi4py[version='>=3.0']
openfermion=1 -> h5py[version='>=2.8'] -> mpi4py[version='>=3.0']

Package funcsigs conflicts for:
pytest-xdist -> pytest[version='>=4.4.0'] -> funcsigs[version='>=1.0']
pytest[version='<8'] -> funcsigs[version='>=1.0']
qcelemental -> pint -> funcsigs

Package six conflicts for:
ambit -> mkl-service[version='>=2.3.0,<3.0a0'] -> six
sphinx -> six[version='>=1.5']
ipykernel -> packaging -> six
basis_set_exchange -> jsonschema -> six[version='>=1.11.0']
pytest-xdist -> pytest[version='>=4.4.0'] -> six[version='>=1.10.0']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> six[version='>=1.5']
qcfractal -> bcrypt -> six[version='1.15.0|>=1.4.1']
geometric -> six
pytest[version='<8'] -> six[version='>=1.10.0']
openfermion=1 -> h5py[version='>=2.8'] -> six
adcc -> h5py[version='>=2.9'] -> six
pytest[version='<8'] -> packaging -> six[version='>=1.0.0,<2.0.0|>=1.13.0']
qcportal -> packaging -> six[version='1.15.0|>=1.5']
sphinx-automodapi -> sphinx[version='>=1.7'] -> six[version='>=1.5']
sphinx-autodoc-typehints -> sphinx[version='>=1.4'] -> six[version='>=1.5']
pytest-xdist -> six
nbsphinx -> sphinx -> six[version='>=1.5']

Package importlib-metadata conflicts for:
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> importlib-metadata[version='>=4.4|>=4.8']
qcfractal -> alembic -> importlib-metadata[version='>=3.6.0']
basis_set_exchange -> jsonschema -> importlib-metadata
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> importlib-metadata[version='>=4.4|>=4.8']
sphinx-tabs -> sphinx[version='>=2'] -> importlib-metadata[version='>=4.4|>=4.8']
openfermion=1 -> nbformat -> importlib-metadata[version='>=3.6']
pytest[version='<8'] -> importlib-metadata[version='>=0.12']
pytest-xdist -> pytest[version='>=6.2.0'] -> importlib-metadata[version='>=0.12']
sphinx-automodapi -> sphinx[version='>=4'] -> importlib-metadata[version='>=4.4|>=4.8']
nbsphinx -> nbformat -> importlib-metadata[version='>=3.6|>=4.8|>=4.4']
sphinx -> importlib-metadata[version='>=4.4|>=4.8']
ipykernel -> importlib-metadata[version='<4|<5']
pytest[version='<8'] -> importlib_metadata[version='>=0.12'] -> importlib-metadata[version='>=1.1.3,<1.1.4.0a0|>=1.5.0,<1.5.1.0a0|>=1.5.2,<1.5.3.0a0|>=1.6.0,<1.6.1.0a0|>=1.6.1,<1.6.2.0a0|>=1.7.0,<1.7.1.0a0|>=2.0.0,<2.0.1.0a0|>=3.0.0,<3.0.1.0a0|>=3.1.0,<3.1.1.0a0|>=3.1.1,<3.1.2.0a0|>=3.10.0,<3.10.1.0a0|>=3.10.1,<3.10.2.0a0|>=4.0.1,<4.0.2.0a0|>=4.10.0,<4.10.1.0a0|>=4.10.1,<4.10.2.0a0|>=4.11.0,<4.11.1.0a0|>=4.11.1,<4.11.2.0a0|>=4.11.2,<4.11.3.0a0|>=4.11.3,<4.11.4.0a0|>=4.11.4,<4.11.5.0a0|>=4.13.0,<4.13.1.0a0|>=5.0.0,<5.0.1.0a0|>=5.1.0,<5.1.1.0a0|>=5.2.0,<5.2.1.0a0|>=6.0.0,<6.0.1.0a0|>=6.1.0,<6.1.1.0a0|>=6.10.0,<6.10.1.0a0|>=7.0.0,<7.0.1.0a0|>=7.0.1,<7.0.2.0a0|>=7.0.2,<7.0.3.0a0|>=7.1.0,<7.1.1.0a0|>=6.9.0,<6.9.1.0a0|>=6.8.0,<6.8.1.0a0|>=6.7.0,<6.7.1.0a0|>=6.6.0,<6.6.1.0a0|>=6.5.1,<6.5.2.0a0|>=6.5.0,<6.5.1.0a0|>=6.4.1,<6.4.2.0a0|>=6.4.0,<6.4.1.0a0|>=6.3.0,<6.3.1.0a0|>=6.2.1,<6.2.2.0a0|>=6.2.0,<6.2.1.0a0|>=4.9.0,<4.9.1.0a0|>=4.8.3,<4.8.4.0a0|>=4.8.2,<4.8.3.0a0|>=4.8.1,<4.8.2.0a0|>=4.8.0,<4.8.1.0a0|>=4.7.1,<4.7.2.0a0|>=4.7.0,<4.7.1.0a0|>=4.6.4,<4.6.5.0a0|>=4.6.3,<4.6.4.0a0|>=4.6.2,<4.6.3.0a0|>=4.6.1,<4.6.2.0a0|>=4.6.0,<4.6.1.0a0|>=4.5.0,<4.5.1.0a0|>=4.4.0,<4.4.1.0a0|>=4.3.1,<4.3.2.0a0|>=4.3.0,<4.3.1.0a0|>=4.2.0,<4.2.1.0a0|>=3.9.1,<3.9.2.0a0|>=3.9.0,<3.9.1.0a0|>=3.8.1,<3.8.2.0a0|>=3.8.0,<3.8.1.0a0|>=3.7.3,<3.7.4.0a0|>=3.7.2,<3.7.3.0a0|>=3.7.0,<3.7.1.0a0|>=3.6.0,<3.6.1.0a0|>=3.4.0,<3.4.1.0a0|>=3.3.0,<3.3.1.0a0']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> importlib-metadata[version='>=4.4|>=4.8']

Package typing_extensions conflicts for:
pydantic=1 -> typing-extensions[version='>=4.2.0'] -> typing_extensions[version='3.10.0.0|3.10.0.1|3.10.0.2|4.0.0|4.0.1|4.1.1|4.10.0|4.11.0|4.9.0|4.8.0|4.7.1|4.7.0|4.6.3|4.6.2|4.6.1|4.6.0|4.5.0|4.4.0|4.3.0|4.2.0|4.2.0|3.7.4.3',build='py_0|pyha770c72_0|pyha770c72_0|pyha770c72_0|pyha770c72_0|pyha770c72_0|pyha770c72_1|pyha770c72_0|pyha770c72_0|pyha770c72_0']
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> typing_extensions[version='>=4.2']
pytest[version='<8'] -> importlib-metadata[version='>=0.12'] -> typing_extensions[version='>=3.6.4']
ipykernel -> ipython[version='>=7.23.1'] -> typing_extensions[version='>=3.6.4']
qcportal -> typing_extensions
basis_set_exchange -> jsonschema -> typing_extensions
sphinx -> importlib-metadata[version='>=4.8'] -> typing_extensions[version='>=3.6.4']
qcfractal -> flask-jwt-extended -> typing_extensions[version='>=3.7.4']
qcelemental -> pint[version='>=0.10.0'] -> typing_extensions

Package libgfortran4 conflicts for:
networkx -> scipy[version='>=1.5,!=1.6.1'] -> libgfortran4[version='>=7.5.0']
pcmsolver -> libgfortran4[version='>=7.5.0']
adcc -> scipy[version='>=1.2'] -> libgfortran4[version='>=7.5.0']
fortran-compiler -> libgfortran4[version='>=7.5.0']
gcp-correction -> libgfortran-ng -> libgfortran4=7.5.0
postgresql -> libgfortran-ng[version='>=4.9'] -> libgfortran4=7.5.0
dftd4-python -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran4[version='>=7.5.0']
pcmsolver -> libgfortran-ng -> libgfortran4=7.5.0
numpy -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran4[version='7.5.0.*|>=7.5.0']
scipy -> libgfortran-ng -> libgfortran4=7.5.0
dftd3-python[version='>=1.0'] -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran4[version='>=7.5.0']
ambit -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran4[version='>=7.5.0']
pyddx -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran4[version='7.5.0.*|>=7.5.0']
openfermion=1 -> scipy[version='>=1.1.0,<1.10.0'] -> libgfortran4[version='>=7.5.0']
blas-devel -> liblapack==3.9.0[build=*netlib] -> libgfortran4[version='>=7.5.0']
scipy -> libgfortran4[version='>=7.5.0']
dkh -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran4[version='7.5.0.*|>=7.5.0']
fortran-compiler -> libgfortran-ng -> libgfortran4=7.5.0

Package colorama conflicts for:
qcfractal -> tqdm -> colorama
qcportal -> tqdm -> colorama
sphinx -> colorama[version='>=0.3.5|>=0.4.5']
ipykernel -> ipython[version='>=7.23.1'] -> colorama
sphinx-automodapi -> sphinx[version='>=4'] -> colorama[version='>=0.3.5|>=0.4.5']
nbsphinx -> sphinx -> colorama[version='>=0.3.5|>=0.4.5']
adcc -> tqdm[version='>=4.30'] -> colorama
pytest[version='<8'] -> colorama
sphinx-tabs -> sphinx[version='>=2'] -> colorama[version='>=0.3.5|>=0.4.5']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> colorama[version='>=0.3.5|>=0.4.5']
pytest-xdist -> pytest[version='>=6.2.0'] -> colorama
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> colorama[version='>=0.3.5|>=0.4.5']
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> colorama[version='>=0.3.5|>=0.4.5']

Package dataclasses conflicts for:
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> dataclasses
qcengine -> pydantic[version='>=1.8.2'] -> dataclasses[version='>=0.6']
qcfractal -> pydantic[version='>=0.32.0'] -> dataclasses[version='>=0.6']
pydantic=1 -> dataclasses[version='>=0.6']
autodoc-pydantic=1 -> pydantic[version='>=1.5,<2.0.0'] -> dataclasses[version='>=0.6']
qcportal -> pydantic[version='<2.0'] -> dataclasses[version='>=0.6']
qcelemental -> pydantic[version='>=1.8.2'] -> dataclasses[version='>=0.6']

Package libgfortran-ng conflicts for:
scipy -> libgfortran-ng[version='>=7,<8.0a0']
qcelemental -> numpy[version='>=1.12.0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> libgfortran-ng
openfermion=1 -> numpy[version='>=1.11.0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
adcc -> numpy[version='>=1.14'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
pyddx -> numpy[version='>=1.14'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
qcfractal -> numpy -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
fortran-compiler -> libgfortran-ng[version='>=7,<8.0a0']
pygdma -> gdma==2.3.3=hd8f1df9_3 -> libgfortran-ng
gcp-correction -> libgfortran-ng
blas-devel -> openblas=0.3.27 -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
postgresql -> libgfortran-ng[version='>=4.9']
dkh -> libgfortran-ng
dftd3-python[version='>=1.0'] -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
numpy -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
geometric -> numpy[version='>=1.11,<2.0a0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
scipy -> numpy[version='>=1.9.3,<2.0a0'] -> libgfortran-ng[version='>=4.9']
pyddx -> libgfortran-ng
optking -> numpy[version='>=1.12'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
dftd4-python -> dftd4[version='>=3.6.0,<3.7.0a0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
pcmsolver -> libgfortran-ng
i-pi -> numpy -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
numpy -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran-ng
networkx -> scipy[version='>=1.8'] -> libgfortran-ng[version='>=7,<8.0a0']
qcportal -> numpy -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> libgfortran-ng[version='>=4.9|>=7,<8.0a0']

Package typing conflicts for:
qcportal -> typing_extensions -> typing[version='>=3.6.2|>=3.7.4']
nbsphinx -> sphinx -> typing
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> typing
sphinx-autodoc-typehints -> sphinx[version='>=1.4'] -> typing
sphinx-automodapi -> sphinx[version='>=1.7'] -> typing
sphinx -> typing

Package libblas conflicts for:
optking -> numpy[version='>=1.21'] -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
ambit -> liblapack[version='>=3.9.0,<4.0a0'] -> libblas[version='3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0.*|>=3.8.0,<4.0a0',build='0_openblas|1_openblas|2_openblas|5_openblas|6_openblas|6_mkl|7_openblas|8_openblas|8_mkl|9_mkl|11_linux64_openblas|11_linux64_mkl|13_linux64_openblas|15_linux64_mkl|16_linux64_mkl|18_linux64_openblas|19_linux64_mkl|19_linux64_openblas|20_linux64_openblas|21_linux64_openblas|22_linux64_openblas|22_linux64_mkl|21_linux64_mkl|20_linux64_mkl|17_linux64_openblas|16_linux64_openblas|15_linux64_openblas|14_linux64_mkl|14_linux64_openblas|13_linux64_mkl|12_linux64_mkl|12_linux64_openblas|10_mkl|10_openblas|9_openblas|7_mkl|5_mkl|4_mkl|4_openblas|3_openblas']
pyddx -> libblas[version='>=3.9.0,<4.0a0']
qcelemental -> numpy[version='>=1.12.0'] -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
numpy -> libcblas[version='>=3.9.0,<4.0a0'] -> libblas[version='3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0.*|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0.*',build='4_mkl|5_openblas|6_openblas|6_mkl|7_openblas|8_blis|8_openblas|9_openblas|10_blis|10_openblas|11_openblas|11_mkl|12_blis|12_openblas|13_mkl|13_openblas|13_blis|14_blis|15_mkl|15_openblas|16_blis|17_openblas|20_mkl|21_mkl|0_openblas|1_blis|1_openblas|2_openblas|2_blis|4_mkl|5_openblas|6_blis|6_openblas|6_mkl|7_blis|7_openblas|8_blis|8_openblas|8_mkl|9_blis|9_mkl|10_blis|10_mkl|11_linux64_blis|11_linux64_openblas|11_linux64_mkl|12_linux64_mkl|13_linux64_openblas|14_linux64_blis|14_linux64_openblas|15_linux64_blis|15_linux64_mkl|16_linux64_mkl|17_linux64_blis|18_linux64_openblas|18_linux64_blis|19_linux64_mkl|20_linux64_openblas|20_linux64_blis|22_linux64_openblas|22_linux64_mkl|22_linux64_blis|21_linux64_mkl|21_linux64_openblas|21_linux64_blis|20_linux64_mkl|19_linux64_openblas|19_linux64_blis|17_linux64_openblas|16_linux64_openblas|16_linux64_blis|15_linux64_openblas|14_linux64_mkl|13_linux64_mkl|13_linux64_blis|12_linux64_blis|12_linux64_openblas|10_openblas|9_openblas|7_mkl|5_mkl|5_blis|4_openblas|4_blis|3_openblas|3_blis|0_blis|19_mkl|18_mkl|16_mkl|16_openblas|15_blis|14_mkl|14_openblas|12_mkl|11_blis|10_mkl|9_mkl|9_blis|8_mkl|7_mkl|7_blis|6_blis|5_mkl|5_blis|4_openblas|4_blis']
qcfractal -> numpy -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
openfermion=1 -> numpy[version='>=1.11.0'] -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
numpy -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
i-pi -> numpy -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
pyddx -> liblapack[version='>=3.9.0,<4.0a0'] -> libblas[version='3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0.*|>=3.8.0,<4.0a0',build='0_openblas|1_openblas|2_openblas|5_openblas|6_openblas|6_mkl|7_openblas|8_openblas|8_mkl|9_mkl|11_linux64_openblas|11_linux64_mkl|13_linux64_openblas|15_linux64_mkl|16_linux64_mkl|18_linux64_openblas|19_linux64_mkl|19_linux64_openblas|20_linux64_openblas|21_linux64_openblas|22_linux64_openblas|22_linux64_mkl|21_linux64_mkl|20_linux64_mkl|17_linux64_openblas|16_linux64_openblas|15_linux64_openblas|14_linux64_mkl|14_linux64_openblas|13_linux64_mkl|12_linux64_mkl|12_linux64_openblas|10_mkl|10_openblas|9_openblas|7_mkl|5_mkl|4_mkl|4_openblas|3_openblas']
blas-devel -> libblas[version='3.8.0|3.9.0',build='7_h6e990d7_netlib|5_h92ddd45_netlib|7_openblas|8_openblas|9_mkl|10_blis|10_mkl|11_linux64_blis|11_linux64_openblas|11_linux64_mkl|13_linux64_openblas|14_linux64_openblas|15_linux64_blis|18_linux64_openblas|18_linux64_blis|19_linux64_mkl|19_linux64_openblas|20_linux64_blis|20_linux64_openblas|22_linux64_openblas|22_linux64_mkl|22_linux64_blis|21_linux64_mkl|21_linux64_openblas|21_linux64_blis|20_linux64_mkl|19_linux64_blis|17_linux64_openblas|17_linux64_blis|16_linux64_mkl|16_linux64_openblas|16_linux64_blis|15_linux64_mkl|15_linux64_openblas|14_linux64_mkl|14_linux64_blis|13_linux64_mkl|13_linux64_blis|12_linux64_mkl|12_linux64_openblas|12_linux64_blis|10_openblas|9_openblas|9_blis|8_mkl|8_blis|7_mkl|7_blis|0_h86c2bf4_netlib']
dkh -> libblas[version='>=3.9.0,<4.0a0']
libblas[build=*mkl]
pylibefp -> libefp==1.5.0=h771fd35_4 -> libblas[version='>=3.9.0,<4.0a0']
dftd3-python[version='>=1.0'] -> libblas[version='>=3.9.0,<4.0a0']
adcc -> libtensorlight[version='>=3.0.1,<3.1.0a0'] -> libblas[version='*|>=3.9.0,<4.0a0|>=3.8.0,<4.0a0',build=*mkl]
ambit -> libblas[version='>=3.9.0,<4.0a0']
scipy -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
geometric -> numpy[version='>=1.18,<2.0a0'] -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
blas-devel -> liblapack==3.9.0[build=*netlib] -> libblas[version='3.8.0.*|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.9.0|3.9.0|3.9.0|3.9.0.*|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0',build='14_blis|14_openblas|14_mkl|15_mkl|17_openblas|0_h6e990d7_netlib|0_blis|0_openblas|2_blis|2_openblas|4_blis|5_openblas|6_openblas|6_mkl|6_blis|5_mkl|5_blis|4_mkl|4_openblas|3_openblas|3_blis|21_mkl|20_mkl|19_mkl|18_mkl|16_mkl|16_blis|16_openblas|15_openblas|15_blis']
qcportal -> numpy -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
openfermionpsi4 -> numpy[version='>=1.12.0'] -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
dftd4-python -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
dftd4-python -> liblapack[version='>=3.9.0,<4.0a0'] -> libblas[version='3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0.*|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0.*',build='4_mkl|5_openblas|6_openblas|6_mkl|7_openblas|8_openblas|9_openblas|9_mkl|10_mkl|11_openblas|11_mkl|12_openblas|13_mkl|13_openblas|14_openblas|15_mkl|15_openblas|17_openblas|21_mkl|0_openblas|1_openblas|2_openblas|5_openblas|6_openblas|6_mkl|7_openblas|8_openblas|8_mkl|9_mkl|11_linux64_openblas|11_linux64_mkl|13_linux64_openblas|15_linux64_mkl|16_linux64_mkl|18_linux64_openblas|19_linux64_mkl|19_linux64_openblas|20_linux64_openblas|21_linux64_openblas|22_linux64_openblas|22_linux64_mkl|21_linux64_mkl|20_linux64_mkl|17_linux64_openblas|16_linux64_openblas|15_linux64_openblas|14_linux64_mkl|14_linux64_openblas|13_linux64_mkl|12_linux64_mkl|12_linux64_openblas|10_mkl|10_openblas|9_openblas|7_mkl|5_mkl|4_mkl|4_openblas|3_openblas|20_mkl|19_mkl|18_mkl|16_mkl|16_openblas|14_mkl|12_mkl|10_openblas|8_mkl|7_mkl|5_mkl|4_openblas']
scipy -> libcblas[version='>=3.9.0,<4.0a0'] -> libblas[version='3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0.*|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.8.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0|3.9.0.*',build='4_mkl|5_openblas|6_openblas|6_mkl|7_openblas|8_blis|8_openblas|9_openblas|10_blis|10_openblas|11_openblas|11_mkl|12_blis|12_openblas|13_mkl|13_openblas|13_blis|14_blis|15_mkl|15_openblas|16_blis|17_openblas|20_mkl|21_mkl|0_openblas|1_blis|1_openblas|2_openblas|2_blis|4_mkl|5_openblas|6_blis|6_openblas|6_mkl|7_blis|7_openblas|8_blis|8_openblas|8_mkl|9_blis|9_mkl|10_blis|10_mkl|11_linux64_blis|11_linux64_openblas|11_linux64_mkl|12_linux64_mkl|13_linux64_openblas|14_linux64_blis|14_linux64_openblas|15_linux64_blis|15_linux64_mkl|16_linux64_mkl|17_linux64_blis|18_linux64_openblas|18_linux64_blis|19_linux64_mkl|20_linux64_openblas|20_linux64_blis|22_linux64_openblas|22_linux64_mkl|22_linux64_blis|21_linux64_mkl|21_linux64_openblas|21_linux64_blis|20_linux64_mkl|19_linux64_openblas|19_linux64_blis|17_linux64_openblas|16_linux64_openblas|16_linux64_blis|15_linux64_openblas|14_linux64_mkl|13_linux64_mkl|13_linux64_blis|12_linux64_blis|12_linux64_openblas|10_openblas|9_openblas|7_mkl|5_mkl|5_blis|4_openblas|4_blis|3_openblas|3_blis|0_blis|19_mkl|18_mkl|16_mkl|16_openblas|15_blis|14_mkl|14_openblas|12_mkl|11_blis|10_mkl|9_mkl|9_blis|8_mkl|7_mkl|7_blis|6_blis|5_mkl|5_blis|4_openblas|4_blis']
networkx -> numpy[version='>=1.19'] -> libblas[version='>=3.8.0,<4.0a0|>=3.9.0,<4.0a0']
dftd3-python[version='>=1.0'] -> numpy -> libblas[version='>=3.8.0,<4.0a0']

Package pytz conflicts for:
networkx -> pandas[version='>=1.3'] -> pytz[version='>=2017.2|>=2020.1']
sphinx -> babel[version='>=2.9'] -> pytz
qcfractal -> plotly[version='>=4.0.0'] -> pytz[version='>=2017.2|>=2020.1']
qcportal -> pandas -> pytz[version='>=2017.2|>=2020.1']
qcportal -> pytz
adcc -> pandas[version='>=0.25.0'] -> pytz[version='>=2017.2|>=2020.1']

Package pooch conflicts for:
networkx -> scipy[version='>=1.8'] -> pooch
openfermion=1 -> scipy[version='>=1.1.0'] -> pooch
pyddx -> scipy[version='>=1.8'] -> pooch
scipy -> pooch
adcc -> scipy[version='>=1.2'] -> pooch

Package jinja2 conflicts for:
nbsphinx -> nbconvert -> jinja2[version='<3a0|>=2.4|>=2.4,<3a0|>=3.0|>=2.3|>=2.3,<3.0']
sphinx-automodapi -> sphinx[version='>=4'] -> jinja2[version='>=2.3,<3.0|>=2.3|>=3.0']
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> jinja2[version='>=2.3,<3.0|>=2.3|>=3.0']
sphinx -> jinja2[version='>=2.3,<3.0|>=2.3|>=3.0']
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> jinja2[version='>=2.3,<3.0|>=2.3|>=3.0']
nbsphinx -> jinja2[version='>=2.11,<3']
sphinx-tabs -> sphinx[version='>=2'] -> jinja2[version='>=2.3,<3.0|>=2.3|>=3.0']
psi4::sphinx-psi-theme -> cloud_sptheme -> jinja2[version='>=2.3,<3.0|>=2.3|>=3.0']
qcfractal -> flask -> jinja2[version='>=2.10|>=2.10.1|>=2.10.1,<3.0|>=3.0|>=3.1.2|>=2.4']

Package _python_rc conflicts for:
pytest[version='<8'] -> python[version='>=3.7'] -> _python_rc
sphinx -> python[version='>=3.9'] -> _python_rc
qcengine -> python[version='>=3.6'] -> _python_rc
i-pi -> python[version='>=3.6'] -> _python_rc
qcportal -> python[version='>=3.8'] -> _python_rc
pip -> python[version='>=3.7'] -> _python_rc
pylibefp -> python[version='>=3.12.0rc3,<3.13.0a0'] -> _python_rc
numpy -> python[version='>=3.12.0rc3,<3.13.0a0'] -> _python_rc
pybind11[version='>=2.10.*,<2.12.0'] -> python[version='>=3.12.0rc3,<3.13.0a0'] -> _python_rc
python-graphviz -> python[version='>=3'] -> _python_rc
autodoc-pydantic=1 -> python[version='>=3.7.1,<4.0'] -> _python_rc
psi4::sphinx-psi-theme -> python[version='>=3.6'] -> _python_rc
ipykernel -> python[version='>=3.8'] -> _python_rc
nbsphinx -> python[version='>=3.6'] -> _python_rc
geometric -> python[version='>=3.7'] -> _python_rc
qcelemental -> python[version='>=3.6.0'] -> _python_rc
networkx -> python[version='>=3.10'] -> _python_rc
pytest-xdist -> python[version='>=3.7'] -> _python_rc
basis_set_exchange -> python[version='>=3.5'] -> _python_rc
pymdi -> python[version='>=3.12.0rc3,<3.13.0a0'] -> _python_rc
openfermionpsi4 -> python[version='>=3.4'] -> _python_rc
toml -> python[version='>=2.7'] -> _python_rc
sphinx-autodoc-typehints -> python[version='>=3.9'] -> _python_rc
msgpack-python -> python[version='>=3.12.0rc3,<3.13.0a0'] -> _python_rc
python=3.12 -> _python_rc
qcfractal -> python[version='>=3.8'] -> _python_rc
pygdma -> python[version='>=3.12.0rc3,<3.13.0a0'] -> _python_rc
sphinx-tabs -> python[version='>=3.6'] -> _python_rc
memory_profiler -> python[version='>=3.5'] -> _python_rc
pcmsolver -> python -> _python_rc
openfermion=1 -> python[version='>=3.6'] -> _python_rc
optking -> python[version='>=3.7'] -> _python_rc
sphinx-automodapi -> python[version='>=3.8'] -> _python_rc

Package jupyter_client conflicts for:
ipykernel -> jupyter_client[version='<7.0|<8.0|>=6.1.12']
nbsphinx -> nbconvert -> jupyter_client[version='>=4.2']

Package mkl conflicts for:
libblas[build=*mkl] -> mkl[version='2019.1.*|>=2019.0,<2020.0a0|>=2020.0,<2021.0a0|>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
numpy -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='2019.1.*|>=2019.0,<2020.0a0|>=2020.0,<2021.0a0|>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
pyddx -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
pylibefp -> libefp==1.5.0=h117b10a_4 -> mkl[version='>=2018.0.3|>=2019.4,<2021.0|>=2021.4.0,<2022.0a0']
ambit -> mkl[version='>=2018.0.3|>=2019.4,<2021.0|>=2021.4.0,<2022.0a0']
blas-devel -> mkl[version='>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
einsums[build=mkl*] -> mkl[version='>=2022.2.1,<2023.0a0|>=2023.2.0,<2024.0a0']
dftd3-python[version='>=1.0'] -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
dkh -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
ambit -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='>=2019.3,<2020.0a0|>=2019.4,<2020.0a0|>=2020.2,<2021.0a0|>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
dftd4-python -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='2019.1.*|>=2019.0,<2020.0a0|>=2020.0,<2021.0a0|>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
scipy -> libblas[version='>=3.9.0,<4.0a0'] -> mkl[version='2019.1.*|>=2019.0,<2020.0a0|>=2020.0,<2021.0a0|>=2020.4,<2021.0a0|>=2021.2.0,<2022.0a0|>=2021.3.0,<2022.0a0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.1.0,<2023.0a0|>=2023.2.0,<2024.0a0|>=2024.0.0,<2025.0a0|>=2024.1.0,<2025.0a0']
blas-devel -> mkl-devel=2024.1 -> mkl[version='2019.5|2020.0|2020.1|2020.1|2020.2|2020.2|2020.4|2021.1.1|2021.2.0|2021.3.0|2021.4.0|2022.0.1|2022.1.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2023.2.0|2024.0.0|2024.0.0|2024.1.0|2023.1.0|2023.1.0|2023.0.0|2023.0.0|2022.2.1|2022.2.1',build='281|166|219|256|ha770c72_256|h726a3e6_304|h726a3e6_79|h8d4b97c_729|h84fe81f_25396|h84fe81f_26648|h84fe81f_46349|h84fe81f_49502|h84fe81f_49572|h84fe81f_50495|h84fe81f_50496|ha957f24_49656|ha957f24_692|ha957f24_691|ha957f24_49657|h84fe81f_49501|h84fe81f_37|h84fe81f_36|h84fe81f_35|h84fe81f_34|h84fe81f_33|h84fe81f_915|h8d4b97c_803|h84fe81f_48680|h84fe81f_16997|h84fe81f_16996|h726a3e6_557|h726a3e6_389|217']
adcc -> libtensorlight[version='>=3.0.1,<3.1.0a0'] -> mkl[version='>=2019.4,<2021.0|>=2021.4.0,<2022.0a0|>=2022.0.1,<2023.0a0|>=2022.2.1,<2023.0a0|>=2023.2.0,<2024.0a0']

Package ipython_genutils conflicts for:
ipykernel -> ipython_genutils[version='>=0.2.0']
openfermion=1 -> nbformat -> ipython_genutils
nbsphinx -> nbformat -> ipython_genutils

Package importlib_metadata conflicts for:
qcelemental -> pint[version='>=0.10.0'] -> importlib_metadata
pytest-xdist -> pytest[version='>=4.4.0'] -> importlib_metadata[version='>=0.12']
pytest[version='<8'] -> pluggy[version='>=0.9'] -> importlib_metadata[version='>=0.9']
basis_set_exchange -> argcomplete -> importlib_metadata[version='>=0.23,<3|>=0.23,<4|>=0.23,<5']
ipykernel -> jupyter_client[version='>=6.1.12'] -> importlib_metadata[version='>=0.23,<4|>=0.23,<5|>=4.8.3']
pytest[version='<8'] -> importlib_metadata[version='>=0.12']

Package futures conflicts for:
qcfractal -> tornado -> futures
qcportal -> pyarrow[version='>=0.13.0'] -> futures
ipykernel -> tornado[version='>=5.0,<7.0'] -> futures

Package sphinx conflicts for:
sphinx-tabs -> sphinx[version='>=2,<4|>=2|>=2,<5']
sphinx
sphinx-autodoc-typehints -> sphinx[version='>=1.4|>=3.0|>=4.5|>=5.2.1|>=5.3|>=7.0.1|>=7.1.2|>=7.3.5']
sphinx-automodapi -> sphinx[version='>=1.3|>=1.7|>=2|>=4']
psi4::sphinx-psi-theme -> cloud_sptheme -> sphinx[version='>=1.2|>=1.3|>=1.4|>=1.6']
autodoc-pydantic=1 -> sphinx[version='>=3.4']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5']
nbsphinx -> sphinx

Package qcelemental conflicts for:
qcelemental
qcfractal -> qcelemental[version='>=0.2.4|>=0.2.6|>=0.3.0|>=0.3.1|>=0.3.3|>=0.4.0|>=0.5.0|>=0.6.0|>=0.7.0|>=0.9.0']
qcfractal -> qcfractal-core[version='>=0.15.8.1,<0.15.9.0a0'] -> qcelemental[version='>=0.11.0|>=0.11.0,<0.12.0|>=0.12.0|>=0.13.1|>=0.17.0|>=0.23.0,<0.24.0|>=0.24|>=0.26.0,<0.28.0|>=0.26.0,<0.27.0|>=0.24.0,<0.26.0|>=0.24.0|>=0.23.0|>=0.4.2|>=0.3.*|>=0.2.2']
qcengine -> qcelemental[version='>=0.12.0|>=0.23.0|>=0.24.0|>=0.24.0,<0.26.0|>=0.26.0,<0.27.0|>=0.26.0,<0.28.0|>=0.7.0|>=0.6.0|>=0.4.2|>=0.3.3|>=0.3.*|>=0.2.6|>=0.2.2|>=0.2.1']
qcportal -> qcelemental[version='>=0.11|>=0.11,<0.12.0|>=0.12|>=0.13.1|>=0.9|>=0.6|>=0.5.0|>=0.4.0|>=0.3.3|>=0.3.1|>=0.3.0|>=0.2.6']
optking -> qcelemental[version='>=0.21.0']
pylibefp -> qcelemental[version='>=0.14.0,<1.0a0|>=0.17.0,<1.0a0|>=0.24.0,<1.0a0|>=0.25.1,<1.0a0|>=0.26.0,<1.0a0|>=0.5.0,<1.0a0']
optking -> qcengine[version='>=0.21.0'] -> qcelemental[version='>=0.24.0|>=0.24.0,<0.26.0|>=0.26.0,<0.27.0|>=0.26.0,<0.28.0']

Package libgfortran5 conflicts for:
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> libgfortran5[version='>=10.3.0|>=10.4.0|>=12.3.0|>=9.3.0']
gcp-correction -> libgfortran5[version='>=9.3.0|>=9.4.0']
openfermion=1 -> scipy[version='>=1.1.0,<1.10.0'] -> libgfortran5[version='>=10.3.0|>=10.4.0|>=9.4.0|>=9.3.0|>=12.3.0|>=12.2.0|>=11.3.0']
postgresql -> libgfortran-ng[version='>=4.9'] -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
adcc -> scipy[version='>=1.2'] -> libgfortran5[version='>=10.3.0|>=10.4.0|>=11.3.0|>=12.2.0|>=12.3.0|>=9.4.0|>=9.3.0']
fortran-compiler -> libgfortran-ng -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
numpy -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|>=9.3.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*|>=12.3.0|>=11.3.0|>=10.4.0|>=10.3.0|>=9.4.0',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
pcmsolver -> libpcm[version='>=1.2.3,<1.2.4.0a0'] -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|>=12.2.0|>=12.3.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
dkh -> libgfortran5[version='>=12.2.0']
pyddx -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|>=9.3.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*|>=10.3.0|>=9.4.0',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
dkh -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|13.2.0|>=9.3.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
blas-devel -> openblas=0.3.27 -> libgfortran5[version='>=10.3.0|>=10.4.0|>=11.3.0|>=12.3.0|>=9.3.0|>=9.4.0']
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> libgfortran5[version='>=12.3.0']
pyddx -> libgfortran5[version='>=10.4.0|>=11.3.0|>=12.2.0|>=12.3.0']
dftd3-python[version='>=1.0'] -> libblas[version='>=3.9.0,<4.0a0'] -> libgfortran5[version='>=12.3.0|>=9.3.0']
dftd4-python -> dftd4[version='>=3.6.0,<3.7.0a0'] -> libgfortran5[version='>=10.3.0|>=11.3.0|>=12.3.0|>=9.3.0|>=9.4.0']
networkx -> scipy[version='>=1.8'] -> libgfortran5[version='>=10.3.0|>=10.4.0|>=11.3.0|>=12.2.0|>=12.3.0|>=9.4.0|>=9.3.0']
gcp-correction -> libgfortran-ng -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*|>=10.3.0',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']
pygdma -> gdma==2.3.3=hd8f1df9_3 -> libgfortran5[version='>=12.3.0']
fortran-compiler -> libgfortran5[version='>=9.3.0']
scipy -> libgfortran5[version='>=10.3.0|>=10.4.0|>=11.3.0|>=12.2.0|>=12.3.0|>=9.4.0|>=9.3.0']
scipy -> libgfortran-ng -> libgfortran5[version='10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.3.0|10.4.0|10.4.0|10.4.0|10.4.0|11.1.0|11.1.0|11.1.0|11.1.0|11.1.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.2.0|11.3.0|11.3.0|11.3.0|11.3.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|11.4.0|12.1.0|12.1.0|12.2.0|12.2.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|12.3.0|13.1.0|13.2.0|9.5.0|9.5.0|9.5.0|9.5.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.4.0|9.3.0.*|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.5.0|8.4.0.*',build='h0ffbd86_9|h0ffbd86_10|h0ffbd86_11|h0ffbd86_14|h0ffbd86_15|h0ffbd86_16|h42c683c_18|h42c683c_19|h62347ff_6|h62347ff_7|h62347ff_11|h62347ff_14|h62347ff_15|h62347ff_16|h6e911d1_16|hab08dfb_19|hb56cab1_5|hb56cab1_6|hb56cab1_7|hb56cab1_8|hb56cab1_10|hb56cab1_11|hb56cab1_13|hb56cab1_14|hb56cab1_15|hb56cab1_16|he3294f5_16|he3294f5_17|hfbd5096_18|hfbd5096_19|h6c583b3_4|h6c583b3_7|h6c583b3_8|h5c6108e_10|h5c6108e_11|h5c6108e_15|h5c6108e_16|h6a973e8_16|h6a973e8_17|h2c0dd1a_0|h2c0dd1a_1|he3eab7a_6|h337968e_18|hc57166a_0|hc57166a_5|hd3a28f2_6|h15d22d2_0|ha4646dd_1|ha4646dd_3|h43f5ff8_6|ha4646dd_5|ha4646dd_4|ha4646dd_2|ha4646dd_0|hc57166a_4|hc57166a_3|hc57166a_2|hc57166a_1|h337968e_19|hdcd56e2_17|hdcd56e2_16|h2c0dd1a_5|h2c0dd1a_4|h2c0dd1a_3|h2c0dd1a_2|h39d6296_19|h39d6296_18|h5c6108e_14|h5c6108e_13|h5c6108e_12|h5c6108e_9|h5c6108e_8|h6c583b3_6|h6c583b3_5|hb56cab1_12|hb56cab1_9|hb56cab1_4|hab08dfb_18|h6e911d1_17|h62347ff_13|h62347ff_12|h62347ff_10|h62347ff_9|h62347ff_8|h62347ff_5|h62347ff_4|h0ffbd86_17|h0ffbd86_13|h0ffbd86_12|h0ffbd86_8']

Package python-tzdata conflicts for:
qcportal -> pandas -> python-tzdata[version='>=2022a']
networkx -> pandas[version='>=1.3'] -> python-tzdata[version='>=2022a']
qcfractal -> pandas -> python-tzdata[version='>=2022a']
adcc -> pandas[version='>=0.25.0'] -> python-tzdata[version='>=2022a']

Package icu conflicts for:
networkx -> matplotlib-base[version='>=3.3'] -> icu[version='>=64.2,<65.0a0']
postgresql -> libxml2[version='>=2.12.6,<3.0a0'] -> icu[version='56.*|58.*|69.*|>=70.1,<71.0a0|>=72.1,<73.0a0|>=73.2,<74.0a0|>=69.1,<70.0a0|>=68.1,<69.0a0|>=67.1,<68.0a0|>=64.2,<65.0a0|>=58.2,<59.0a0']
qcfractal -> mongodb -> icu[version='>=64.2,<65.0a0|>=67.1,<68.0a0|>=68.1,<69.0a0|>=69.1,<70.0a0|>=70.1,<71.0a0|>=73.2,<74.0a0']

Package geometric conflicts for:
qcfractal -> torsiondrive -> geometric[version='>=0.9.7']
geometric

Package h5py conflicts for:
openfermion=1 -> h5py[version='>=2.8']
openfermionpsi4 -> openfermion[version='>=0.5'] -> h5py[version='>=2.8']
qcportal -> h5py
qcfractal -> qcfractal-core[version='>=0.15.8.1,<0.15.9.0a0'] -> h5py
adcc -> h5py[version='>=2.9']

Package pygments conflicts for:
sphinx-tabs -> pygments
sphinx-automodapi -> sphinx[version='>=4'] -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14']
ipykernel -> ipython[version='>=7.23.1'] -> pygments[version='>=2.4.0']
nbsphinx -> nbconvert -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14|>=2.4.1']
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14']
sphinx-tabs -> sphinx[version='>=2'] -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14']
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14']
sphinx -> pygments[version='>=2.0|>=2.12|>=2.13|>=2.14']

Package idna conflicts for:
qcfractal -> cryptography -> idna[version='>=2.1|>=2.5,<4|>=2.5,<3|>=2.5,<2.9|>=2.5,<2.8|>=2.5,<2.7|>=2.5,<2.6']
sphinx -> requests[version='>=2.25.0'] -> idna[version='>=2.5,<2.6|>=2.5,<2.7|>=2.5,<2.8|>=2.5,<2.9|>=2.5,<3|>=2.5,<4']
openfermion=1 -> requests[version='>=2.18'] -> idna[version='>=2.5,<2.6|>=2.5,<2.7|>=2.5,<2.8|>=2.5,<2.9|>=2.5,<3|>=2.5,<4']
qcportal -> requests -> idna[version='>=2.5,<2.6|>=2.5,<2.7|>=2.5,<2.8|>=2.5,<2.9|>=2.5,<3|>=2.5,<4']

Package libiconv conflicts for:
cmake -> libarchive -> libiconv[version='>=1.15,<2.0.0a0|>=1.16,<2.0.0a0']
doxygen -> libiconv[version='>=1.15,<2.0.0a0|>=1.16,<2.0.0a0|>=1.17,<2.0a0']
postgresql -> libxml2[version='>=2.12.6,<3.0a0'] -> libiconv[version='1.15|>=1.15,<2.0.0a0|>=1.16,<2.0.0a0|>=1.17,<2.0.0a0|>=1.17,<2.0a0|>=1.16,<2.0a0']

Package nbformat conflicts for:
qcfractal -> plotly[version='>=4.0.0'] -> nbformat[version='>=4.2']
openfermion=1 -> nbformat
qcportal -> plotly -> nbformat[version='>=4.2']
nbsphinx -> nbconvert -> nbformat[version='>=4.4']
openfermionpsi4 -> openfermion[version='>=0.5'] -> nbformat
nbsphinx -> nbformat

Package c-compiler conflicts for:
cxx-compiler -> c-compiler[version='1.1.0|1.1.1|1.1.1|1.1.1|1.1.2|1.1.2|1.1.3|1.2.0|1.3.0|1.4.0|1.4.1|1.4.2|1.5.0|1.5.1|1.5.2|1.6.0|1.7.0',build='h516909a_0|hc970988_1|h7f98852_0|h36c2ea0_0|h7f98852_0|h7f98852_0|h7f98852_0|h166bdaf_0|h166bdaf_0|h166bdaf_0|h166bdaf_0|h166bdaf_0|hd590300_0|hd590300_0|hd590300_1|h0b41bf4_0|h516909a_1|h516909a_0']
fortran-compiler -> c-compiler[version='1.2.0|1.3.0|1.4.0|1.4.1|1.4.2|1.5.0|1.5.1|1.5.2|1.6.0|1.7.0',build='h7f98852_0|h7f98852_0|h166bdaf_0|h166bdaf_0|h166bdaf_0|h166bdaf_0|h166bdaf_0|hd590300_0|hd590300_0|hd590300_1|h0b41bf4_0']
c-compiler

Package configparser conflicts for:
ipykernel -> importlib-metadata[version='<5'] -> configparser[version='>=3.5']
pytest[version='<8'] -> importlib-metadata[version='>=0.12'] -> configparser[version='>=3.5']

Package python-dateutil conflicts for:
qcportal -> python-dateutil
networkx -> matplotlib-base[version='>=3.4'] -> python-dateutil[version='>=2.1|>=2.7|>=2.8.1|>=2.7.3']
ipykernel -> jupyter_client[version='>=6.1.12'] -> python-dateutil[version='>=2.1|>=2.8.2']
adcc -> pandas[version='>=0.25.0'] -> python-dateutil[version='>=2.6.1|>=2.7.3|>=2.8.1']
qcportal -> pandas -> python-dateutil[version='>=2.5.*|>=2.6.1|>=2.7.3|>=2.8.1']
qcfractal -> alembic -> python-dateutil[version='>=2.5.*|>=2.6.1|>=2.7.3|>=2.8.1']

Package tornado conflicts for:
ipykernel -> jupyter_client[version='>=6.1.12'] -> tornado[version='>=4.1,<6|>=4.1|>=6.0|>=6.2']
adcc -> matplotlib[version='>=3.0'] -> tornado[version='>=5']
qcfractal -> tornado
networkx -> matplotlib-base[version='>=3.4'] -> tornado[version='>=5']
ipykernel -> tornado[version='>=4.0|>=4.2|>=4.2,<7.0|>=5.0,<7.0|>=6.1']

Package libopenblas conflicts for:
dftd4-python -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='>=0.3.10,<0.3.11.0a0|>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0|>=0.3.10,<1.0a0|>=0.3.9,<0.3.10.0a0|>=0.3.9,<1.0a0|>=0.3.8,<0.3.9.0a0|>=0.3.8,<1.0a0|>=0.3.7,<0.3.8.0a0|>=0.3.7,<1.0a0|>=0.3.6,<0.3.7.0a0|>=0.3.6,<1.0a0']
pyddx -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0']
scipy -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='>=0.3.10,<0.3.11.0a0|>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0|>=0.3.10,<1.0a0|>=0.3.9,<0.3.10.0a0|>=0.3.9,<1.0a0|>=0.3.8,<0.3.9.0a0|>=0.3.8,<1.0a0|>=0.3.7,<0.3.8.0a0|>=0.3.7,<1.0a0|>=0.3.6,<0.3.7.0a0|>=0.3.6,<1.0a0']
dftd3-python[version='>=1.0'] -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0']
blas-devel -> libblas==3.9.0=22_linux64_openblas -> libopenblas[version='0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.13|0.3.13|0.3.15|0.3.15|0.3.15|0.3.15|0.3.16|0.3.16|0.3.17|0.3.17|0.3.17|0.3.17|0.3.18|0.3.18|0.3.20|0.3.20|0.3.20|0.3.20|0.3.21|0.3.21|0.3.21|0.3.21|0.3.21|0.3.21|0.3.21|0.3.23|0.3.23|0.3.24|0.3.24|0.3.25|0.3.25|0.3.26|0.3.26|0.3.27|0.3.27|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.26,<1.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.25,<1.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.24,<1.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.23,<1.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.21,<1.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.20,<1.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.18,<1.0a0|0.3.9|0.3.8|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.6|0.3.6|0.3.6|0.3.6|>=0.3.17,<0.3.18.0a0|>=0.3.17,<1.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.15,<1.0a0|>=0.3.12,<0.3.13.0a0|>=0.3.12,<1.0a0',build='h6e990d7_0|h6e990d7_2|pthreads_hb3c22a3_3|openmp_h709eae2_3|pthreads_hb3c22a3_4|openmp_h709eae2_4|pthreads_h4812303_5|pthreads_hb3c22a3_5|openmp_h59f9010_0|pthreads_h4812303_0|openmp_h709eae2_1|pthreads_hb3c22a3_1|openmp_h59f9010_1|pthreads_h8fe5266_0|openmp_h3d5035f_1|pthreads_h8fe5266_1|pthreads_h8fe5266_0|pthreads_h8fe5266_0|pthreads_h8fe5266_1|openmp_h3d5035f_1|pthreads_h8fe5266_0|openmp_h74cd887_0|openmp_h74cd887_2|openmp_h74cd887_3|openmp_h2e9423c_0|openmp_h2e9423c_0|openmp_h2e9423c_0|openmp_h2e9423c_0|pthreads_h413a1c8_0|pthreads_h413a1c8_0|pthreads_h413a1c8_0|pthreads_h413a1c8_0|pthreads_h80387f5_0|openmp_h2a4e791_0|pthreads_h78a6416_3|pthreads_h78a6416_2|pthreads_h78a6416_1|pthreads_h78a6416_0|openmp_h74cd887_1|pthreads_h78a6416_1|openmp_h74cd887_0|pthreads_h78a6416_0|openmp_h3d5035f_0|openmp_h3d5035f_0|openmp_h3d5035f_0|openmp_h3d5035f_0|openmp_h3d5035f_0|pthreads_h8fe5266_0|pthreads_h4812303_1|openmp_h709eae2_0|pthreads_hb3c22a3_0|openmp_h709eae2_5|openmp_h59f9010_5|pthreads_hb3c22a3_2|openmp_h709eae2_2|pthreads_hb3c22a3_1|openmp_h709eae2_1|h5ec1e0e_0|h5ec1e0e_0|h5ec1e0e_0|h5ec1e0e_7|h5ec1e0e_6|h5ec1e0e_5|h5ec1e0e_4|h6e990d7_3|h6e990d7_1|h6e990d7_6|h6e990d7_5|h6e990d7_4|h6e990d7_3']
ambit -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0']
numpy -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.10|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.12|0.3.13|0.3.13|0.3.15|0.3.15|0.3.15|0.3.15|0.3.16|0.3.16|0.3.17|0.3.17|0.3.17|0.3.17|0.3.18|0.3.18|0.3.20|0.3.20|0.3.20|0.3.20|0.3.21|0.3.21|0.3.21|0.3.21|0.3.21|0.3.21|0.3.21|0.3.23|0.3.23|0.3.24|0.3.24|0.3.25|0.3.25|0.3.26|0.3.26|0.3.27|0.3.27|>=0.3.10,<0.3.11.0a0|>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0|>=0.3.10,<1.0a0|>=0.3.9,<0.3.10.0a0|>=0.3.9,<1.0a0|>=0.3.8,<0.3.9.0a0|>=0.3.8,<1.0a0|>=0.3.7,<0.3.8.0a0|>=0.3.7,<1.0a0|>=0.3.6,<0.3.7.0a0|>=0.3.6,<1.0a0|0.3.9|0.3.8|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.7|0.3.6|0.3.6|0.3.6|0.3.6',build='h6e990d7_0|h6e990d7_2|pthreads_hb3c22a3_3|openmp_h709eae2_3|pthreads_hb3c22a3_4|openmp_h709eae2_4|pthreads_h4812303_5|pthreads_hb3c22a3_5|openmp_h59f9010_0|pthreads_h4812303_0|openmp_h709eae2_1|pthreads_hb3c22a3_1|openmp_h59f9010_1|pthreads_h8fe5266_0|openmp_h3d5035f_1|pthreads_h8fe5266_1|pthreads_h8fe5266_0|pthreads_h8fe5266_0|pthreads_h8fe5266_1|openmp_h3d5035f_1|pthreads_h8fe5266_0|openmp_h74cd887_0|openmp_h74cd887_2|openmp_h74cd887_3|openmp_h2e9423c_0|openmp_h2e9423c_0|openmp_h2e9423c_0|openmp_h2e9423c_0|pthreads_h413a1c8_0|pthreads_h413a1c8_0|pthreads_h413a1c8_0|pthreads_h413a1c8_0|pthreads_h80387f5_0|openmp_h2a4e791_0|pthreads_h78a6416_3|pthreads_h78a6416_2|pthreads_h78a6416_1|pthreads_h78a6416_0|openmp_h74cd887_1|pthreads_h78a6416_1|openmp_h74cd887_0|pthreads_h78a6416_0|openmp_h3d5035f_0|openmp_h3d5035f_0|openmp_h3d5035f_0|openmp_h3d5035f_0|openmp_h3d5035f_0|pthreads_h8fe5266_0|pthreads_h4812303_1|openmp_h709eae2_0|pthreads_hb3c22a3_0|openmp_h709eae2_5|openmp_h59f9010_5|pthreads_hb3c22a3_2|openmp_h709eae2_2|pthreads_hb3c22a3_1|openmp_h709eae2_1|h5ec1e0e_0|h5ec1e0e_0|h5ec1e0e_0|h5ec1e0e_7|h5ec1e0e_6|h5ec1e0e_5|h5ec1e0e_4|h6e990d7_3|h6e990d7_1|h6e990d7_6|h6e990d7_5|h6e990d7_4|h6e990d7_3']
dkh -> libblas[version='>=3.9.0,<4.0a0'] -> libopenblas[version='>=0.3.12,<0.3.13.0a0|>=0.3.15,<0.3.16.0a0|>=0.3.17,<0.3.18.0a0|>=0.3.18,<0.3.19.0a0|>=0.3.20,<0.3.21.0a0|>=0.3.21,<0.3.22.0a0|>=0.3.23,<0.3.24.0a0|>=0.3.24,<0.3.25.0a0|>=0.3.25,<0.3.26.0a0|>=0.3.26,<0.3.27.0a0|>=0.3.27,<0.3.28.0a0|>=0.3.27,<1.0a0|>=0.3.26,<1.0a0|>=0.3.25,<1.0a0|>=0.3.24,<1.0a0|>=0.3.23,<1.0a0|>=0.3.21,<1.0a0|>=0.3.20,<1.0a0|>=0.3.18,<1.0a0|>=0.3.17,<1.0a0|>=0.3.15,<1.0a0|>=0.3.12,<1.0a0']

Package tqdm conflicts for:
qcfractal -> tqdm
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> tqdm
qcportal -> tqdm
adcc -> tqdm[version='>=4.30']

Package mkl-service conflicts for:
adcc -> libtensorlight[version='>=3.0.1,<3.1.0a0'] -> mkl-service[version='>=2,<3.0a0|>=2.3.0,<3.0a0']
pylibefp -> libefp==1.5.0=h117b10a_4 -> mkl-service[version='>=2,<3.0a0|>=2.3.0,<3.0a0']
ambit -> mkl-service[version='>=2,<3.0a0|>=2.3.0,<3.0a0']

Package tomli conflicts for:
sphinx -> tomli[version='>=2.0']
autodoc-pydantic=1 -> sphinx[version='>=3.4'] -> tomli[version='>=2.0']
pytest-xdist -> pytest[version='>=6.2.0'] -> tomli[version='>=1|>=1.0.0']
psi4::sphinx-psi-theme -> sphinx[version='>=1.5'] -> tomli[version='>=2.0']
pytest[version='<8'] -> tomli[version='>=1.0.0']
sphinx-tabs -> sphinx[version='>=2'] -> tomli[version='>=2.0']
sphinx-autodoc-typehints -> sphinx[version='>=7.3.5'] -> tomli[version='>=2.0']
sphinx-automodapi -> sphinx[version='>=4'] -> tomli[version='>=2.0']
nbsphinx -> sphinx -> tomli[version='>=2.0']

Package msgpack-python conflicts for:
qcfractal -> msgpack-python[version='>=0.6.1']
qcportal -> msgpack-python[version='>=0.6.1']
msgpack-python
optking -> msgpack-python[version='>=1.0']

Package pycparser conflicts for:
dftd3-python[version='>=1.0'] -> cffi -> pycparser
dftd4-python -> cffi -> pycparser

Package krb5 conflicts for:
cmake -> libcurl[version='>=8.7.1,<9.0a0'] -> krb5[version='1.14.*|>=1.14.6,<1.15.0a0|>=1.16.1,<1.17.0a0|>=1.16.2,<1.17.0a0|>=1.16.3,<1.17.0a0|>=1.16.4,<1.17.0a0|>=1.17.1,<1.18.0a0|>=1.19.1,<1.20.0a0|>=1.19.2,<1.20.0a0|>=1.19.3,<1.20.0a0|>=1.20.1,<1.21.0a0|>=1.21.1,<1.22.0a0|>=1.21.2,<1.22.0a0']
qcfractal -> postgresql -> krb5[version='>=1.14.6,<1.15.0a0|>=1.16.2,<1.17.0a0|>=1.16.3,<1.17.0a0|>=1.16.4,<1.17.0a0|>=1.17.1,<1.18.0a0|>=1.19.1,<1.20.0a0|>=1.19.2,<1.20.0a0|>=1.19.3,<1.20.0a0|>=1.20.1,<1.21.0a0|>=1.21.1,<1.22.0a0|>=1.21.2,<1.22.0a0']
postgresql -> krb5[version='>=1.14.6,<1.15.0a0|>=1.16.2,<1.17.0a0|>=1.16.3,<1.17.0a0|>=1.16.4,<1.17.0a0|>=1.17.1,<1.18.0a0|>=1.19.1,<1.20.0a0|>=1.19.2,<1.20.0a0|>=1.19.3,<1.20.0a0|>=1.20.1,<1.21.0a0|>=1.21.1,<1.22.0a0|>=1.21.2,<1.22.0a0']

Package zstd conflicts for:
cmake -> libarchive -> zstd[version='>=1.3.3,<1.3.4.0a0|>=1.4.0,<1.5.0.0a0|>=1.4.4,<1.5.0.0a0|>=1.4.5,<1.5.0a0']
qcportal -> zstandard -> zstd[version='1.5.2|>=1.5.2,<1.5.3.0a0|>=1.5.5,<1.5.6.0a0|>=1.5.5,<1.6.0a0|>=1.5.2,<1.6.0a0']
llvm-openmp -> zstd[version='>=1.5.2,<1.6.0a0|>=1.5.5,<1.6.0a0']
einsums[build=mkl*] -> llvm-openmp[version='>=18.1.4'] -> zstd[version='>=1.5.5,<1.6.0a0']
cmake -> zstd[version='>=1.4.8,<1.5.0a0|>=1.4.9,<1.5.0a0|>=1.5.0,<1.6.0a0|>=1.5.2,<1.6.0a0|>=1.5.5,<1.6.0a0']
qcfractal -> mongodb -> zstd[version='>=1.4.4,<1.5.0.0a0|>=1.4.5,<1.5.0a0|>=1.4.8,<1.5.0a0|>=1.4.9,<1.5.0a0|>=1.5.0,<1.6.0a0|>=1.5.2,<1.6.0a0|>=1.5.5,<1.6.0a0']

Package ca-certificates conflicts for:
python=3.12 -> openssl[version='>=3.2.1,<4.0a0'] -> ca-certificates
postgresql -> openssl[version='>=3.2.1,<4.0a0'] -> ca-certificates

Package openfermion conflicts for:
openfermionpsi4 -> openfermion[version='>=0.5|>=1.0|>=0.9']
openfermion=1

Package cudatoolkit conflicts for:
qcportal -> pyarrow[version='>=0.13.0'] -> cudatoolkit[version='9.2|9.2.*']
libxc-c -> cudatoolkit[version='11.0|11.0.*|11.1|11.1.*|>=11.2,<12']

Package argcomplete conflicts for:
basis_set_exchange -> argcomplete
ipykernel -> argcomplete[version='>=1.12.3']

Package hdf5 conflicts for:
qcportal -> h5py -> hdf5[version='1.10.1|1.10.1.*|1.10.2.*|>=1.10.3,<1.10.4.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.6,<1.10.7.0a0|>=1.10.6,<1.10.7.0a0|>=1.10.6,<1.10.7.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.2,<1.12.3.0a0|>=1.12.2,<1.12.3.0a0|>=1.12.2,<1.12.3.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.1,<1.14.2.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.3,<1.14.4.0a0|>=1.14.1,<1.14.2.0a0|>=1.14.1,<1.14.2.0a0|>=1.10.2,<1.10.3.0a0|1.8.18|1.8.18.*|1.8.17|1.8.17.*|1.8.17.*|1.8.15.*',build='mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*']
openfermion=1 -> h5py[version='>=2.8'] -> hdf5[version='1.10.1.*|1.10.2.*|>=1.10.3,<1.10.4.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.6,<1.10.7.0a0|>=1.10.6,<1.10.7.0a0|>=1.10.6,<1.10.7.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.2,<1.12.3.0a0|>=1.12.2,<1.12.3.0a0|>=1.12.2,<1.12.3.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.1,<1.14.2.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.3,<1.14.4.0a0|>=1.14.1,<1.14.2.0a0|>=1.14.1,<1.14.2.0a0|>=1.10.2,<1.10.3.0a0',build='mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*']
adcc -> h5py[version='>=2.9'] -> hdf5[version='>=1.10.4,<1.10.5.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.4,<1.10.5.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.5,<1.10.6.0a0|>=1.10.6,<1.10.7.0a0|>=1.10.6,<1.10.7.0a0|>=1.10.6,<1.10.7.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.1,<1.12.2.0a0|>=1.12.2,<1.12.3.0a0|>=1.12.2,<1.12.3.0a0|>=1.12.2,<1.12.3.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.0,<1.14.1.0a0|>=1.14.1,<1.14.2.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.2,<1.14.4.0a0|>=1.14.3,<1.14.4.0a0|>=1.14.1,<1.14.2.0a0|>=1.14.1,<1.14.2.0a0',build='mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*|mpi_mpich_*|mpi_mpich_*|mpi_openmpi_*|mpi_openmpi_*']
einsums[build=mkl*] -> hdf5[version='>=1.14.2,<1.14.4.0a0|>=1.14.3,<1.14.4.0a0']
openfermion=1 -> hdf5=1.10.6
openfermionpsi4 -> openfermion[version='>=0.5'] -> hdf5[version='1.10.2.*|1.10.6.*']
ambit -> hdf5[version='>=1.10.2,<1.10.3.0a0|>=1.10.6,<1.10.7.0a0|>=1.12.2,<1.12.3.0a0|>=1.14.2,<1.14.4.0a0']

Package libgomp conflicts for:
cppe==0.3.1 -> _openmp_mutex[version='>=4.5'] -> libgomp[version='>=7.3.0|>=7.5.0']
gcp-correction -> _openmp_mutex[version='>=4.5'] -> libgomp[version='>=7.3.0|>=7.5.0']
dftd4-python -> _openmp_mutex[version='>=4.5'] -> libgomp[version='>=7.3.0|>=7.5.0']
einsums[build=mkl*] -> _openmp_mutex[version='>=4.5'] -> libgomp[version='>=7.3.0|>=7.5.0']
pyddx -> _openmp_mutex[version='>=4.5'] -> libgomp[version='>=7.3.0|>=7.5.0']
ambit -> _openmp_mutex[version='>=4.5'] -> libgomp[version='>=7.3.0|>=7.5.0']

Package libaec conflicts for:
einsums[build=mkl*] -> hdf5[version='>=1.14.3,<1.14.4.0a0'] -> libaec[version='>=1.0.6,<2.0a0|>=1.1.2,<2.0a0|>=1.1.3,<2.0a0']
ambit -> hdf5[version='>=1.14.2,<1.14.4.0a0'] -> libaec[version='>=1.0.6,<2.0a0|>=1.1.2,<2.0a0|>=1.1.3,<2.0a0']

Package matplotlib-base conflicts for:
geometric -> networkx -> matplotlib-base[version='>=3.3|>=3.4']
networkx -> matplotlib-base[version='>=3.3|>=3.4']
adcc -> matplotlib[version='>=3.0'] -> matplotlib-base[version='3.0.1|3.0.2|3.0.2|3.0.2|3.0.2|3.0.2|3.0.3|3.0.3|3.0.3|3.0.3|3.1.0|3.1.0|3.1.0|3.1.0|3.1.1|3.1.1|3.1.1|3.1.1|3.1.1|3.1.1|3.1.1|3.1.1|3.1.2|3.1.2|3.1.2|3.1.2|3.1.2|3.1.2|3.1.3|3.1.3|3.1.3|>=3.2.0,<3.2.1.0a0|>=3.2.1,<3.2.2.0a0|>=3.2.2,<3.2.3.0a0|>=3.3.0,<3.3.1.0a0|>=3.3.1,<3.3.2.0a0|>=3.3.2,<3.3.3.0a0|>=3.3.3,<3.3.4.0a0|>=3.3.4,<3.3.5.0a0|>=3.4.1,<3.4.2.0a0|>=3.4.2,<3.4.3.0a0|>=3.4.3,<3.4.4.0a0|>=3.5.0,<3.5.1.0a0|>=3.5.1,<3.5.2.0a0|>=3.5.2,<3.5.3.0a0|>=3.5.3,<3.5.4.0a0|>=3.6.0,<3.6.1.0a0|>=3.6.1,<3.6.2.0a0|>=3.6.2,<3.6.3.0a0|>=3.6.3,<3.6.4.0a0|>=3.7.0,<3.7.1.0a0|>=3.7.1,<3.7.2.0a0|>=3.7.2,<3.7.3.0a0|>=3.7.3,<3.7.4.0a0|>=3.8.0,<3.8.1.0a0|>=3.8.1,<3.8.2.0a0|>=3.8.2,<3.8.3.0a0|>=3.8.3,<3.8.4.0a0|>=3.8.4,<3.8.5.0a0',build='py37h167e16e_1001|py37h167e16e_1002|py37h5f35d83_1|py36hfd891ef_0|py37hfd891ef_0|py37h250f245_0|py36h250f245_0|py38h250f245_0|py36h250f245_1|py36h250f245_0|py37h250f245_0|py38h250f245_0|py38h250f245_1|py37h250f245_1|py36h250f245_2|py38h250f245_2|py37h250f245_2|py38h250f245_1|py36he7580a8_1|py37he7580a8_1|py36hfd891ef_1|py37hfd891ef_1|py37h5f35d83_0|py36h5f35d83_0|py36h5f35d83_1|py36h167e16e_0|py37h167e16e_0|py36h167e16e_1002|py36h167e16e_1001|py36h167e16e_1000|py37hc2fb212_1001']
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> matplotlib-base[version='>=3.0,=3|>=3.4|>=3.3|~=3.0']
networkx -> matplotlib[version='>=3.3'] -> matplotlib-base[version='>=3.3.0,<3.3.1.0a0|>=3.3.1,<3.3.2.0a0|>=3.3.2,<3.3.3.0a0|>=3.3.3,<3.3.4.0a0|>=3.3.4,<3.3.5.0a0|>=3.4.1,<3.4.2.0a0|>=3.4.2,<3.4.3.0a0|>=3.4.3,<3.4.4.0a0|>=3.5.0,<3.5.1.0a0|>=3.5.1,<3.5.2.0a0|>=3.5.2,<3.5.3.0a0|>=3.5.3,<3.5.4.0a0|>=3.6.0,<3.6.1.0a0|>=3.6.1,<3.6.2.0a0|>=3.6.2,<3.6.3.0a0|>=3.6.3,<3.6.4.0a0|>=3.7.0,<3.7.1.0a0|>=3.7.1,<3.7.2.0a0|>=3.7.2,<3.7.3.0a0|>=3.7.3,<3.7.4.0a0|>=3.8.0,<3.8.1.0a0|>=3.8.1,<3.8.2.0a0|>=3.8.2,<3.8.3.0a0|>=3.8.3,<3.8.4.0a0|>=3.8.4,<3.8.5.0a0']

Package networkx conflicts for:
openfermionpsi4 -> openfermion[version='>=0.5'] -> networkx
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> networkx[version='>=2.4|>=2.4,=2|~=2.4']
geometric -> networkx
openfermion=1 -> networkx
networkx

Package pybind11-abi conflicts for:
pylibefp -> pybind11-abi==4
cppe==0.3.1 -> pybind11-abi==4
pygdma -> pybind11-abi==4

Package platformdirs conflicts for:
ipykernel -> jupyter_core[version='>=4.12,!=5.0.*'] -> platformdirs[version='>=2.5']
scipy -> pooch -> platformdirs[version='>=2.5.0']

Package yaml conflicts for:
qcengine -> pyyaml -> yaml[version='>=0.1.7,<0.2.0a0|>=0.2.2,<0.3.0a0|>=0.2.5,<0.3.0a0']
qcportal -> pyyaml -> yaml[version='>=0.1.7,<0.2.0a0|>=0.2.2,<0.3.0a0|>=0.2.5,<0.3.0a0']
qcfractal -> pyyaml[version='>=5.1'] -> yaml[version='>=0.1.7,<0.2.0a0|>=0.2.2,<0.3.0a0|>=0.2.5,<0.3.0a0']

Package pytest conflicts for:
pytest-xdist -> pytest[version='>=2.4.2|>=2.7.0|>=3.0.0|>=4.4.0|>=6.0.0|>=6.2.0']
pytest-xdist -> pytest-forked -> pytest[version='>=2.6.0|>=3.1.0|>=3.10']
pytest[version='<8']

Package psutil conflicts for:
qcfractal -> qcengine[version='>=0.11.0'] -> psutil
pytest-xdist -> psutil[version='>=3.0']
ipykernel -> psutil
qcengine -> psutil
optking -> qcengine[version='>=0.21.0'] -> psutil
memory_profiler -> psutil

Package enum34 conflicts for:
ipykernel -> traitlets[version='>=4.1.0,<6.0'] -> enum34
nbsphinx -> traitlets -> enum34
qcfractal -> cryptography -> enum34

Package pathlib2 conflicts for:
ipykernel -> importlib-metadata[version='<5'] -> pathlib2
pytest-xdist -> pytest[version='>=4.4.0'] -> pathlib2[version='>=2.2.0']
pytest[version='<8'] -> pathlib2[version='>=2.2.0']

Package jupyter_core conflicts for:
ipykernel -> jupyter_core[version='>=4.12,!=5.0.*']
ipykernel -> jupyter_client[version='>=6.1.12'] -> jupyter_core[version='>=4.6.0|>=4.9.2']

Package pandas conflicts for:
openfermion=1 -> cirq-core[version='>=1.0,<2.dev0'] -> pandas[version='>=0.16.2|>=1.1|>=1.3']
geometric -> networkx -> pandas[version='>=1.1|>=1.3']
qcportal -> pandas[version='<1.5']
networkx -> pandas[version='>=1.1|>=1.3']
adcc -> pandas[version='>=0.25.0']
qcfractal -> pandas

Package toml conflicts for:
toml
pytest-xdist -> pytest[version='>=6.2.0'] -> toml
pytest[version='<8'] -> toml

Package postgresql conflicts for:
postgresql
qcfractal -> postgresql

Package singledispatch conflicts for:
ipykernel -> tornado[version='>=5.0,<7.0'] -> singledispatch
qcfractal -> tornado -> singledispatch

Package cffi conflicts for:
dftd4-python -> cffi
qcfractal -> bcrypt -> cffi[version='!=1.11.3,>=1.8|>=1.1|>=1.12|>=1.8,!=1.11.3|>=1.7']
dftd3-python[version='>=1.0'] -> cffi
qcportal -> zstandard -> cffi[version='>=1.11|>=1.8']

Package binutils_impl_linux-64 conflicts for:
c-compiler -> binutils -> binutils_impl_linux-64[version='2.32|>=2.32,<2.33.0a0|>=2.33.1,<2.33.2.0a0|>=2.34,<2.35.0a0|>=2.35,<2.36.0a0|>=2.35.1,<2.35.2.0a0|>=2.36.1,<2.36.2.0a0|>=2.39,<2.40.0a0|>=2.40,<2.41.0a0|>=2.32,<3.0a0',build=5]
fortran-compiler -> binutils -> binutils_impl_linux-64[version='2.32|>=2.32,<2.33.0a0|>=2.33.1,<2.33.2.0a0|>=2.34,<2.35.0a0|>=2.35,<2.36.0a0|>=2.35.1,<2.35.2.0a0|>=2.36.1,<2.36.2.0a0|>=2.39,<2.40.0a0|>=2.40,<2.41.0a0|>=2.32,<3.0a0',build=5]

Package pyyaml conflicts for:
qcportal -> pyyaml[version='>=5.1']
qcfractal -> pyyaml[version='>=5.1']
optking -> qcengine[version='>=0.21.0'] -> pyyaml
qcengine -> pyyaml

Package lz4-c conflicts for:
llvm-openmp -> zstd[version='>=1.5.2,<1.6.0a0'] -> lz4-c[version='>=1.9.3,<1.10.0a0|>=1.9.3,<1.9.4.0a0']
cmake -> zstd[version='>=1.5.2,<1.6.0a0'] -> lz4-c[version='>=1.8.1.2,<1.8.2.0a0|>=1.8.3,<1.8.4.0a0|>=1.9.2,<1.9.3.0a0|>=1.9.3,<1.10.0a0|>=1.9.3,<1.9.4.0a0']

Package attrs conflicts for:
basis_set_exchange -> jsonschema -> attrs[version='>=17.4.0|>=22.2.0']
pytest[version='<8'] -> attrs[version='>=17.2.0|>=17.4.0,<=19.1.0|>=17.4.0|>=19.2.0']
pytest-xdist -> pytest[version='>=6.2.0'] -> attrs[version='>=17.2.0|>=17.4.0,<=19.1.0|>=17.4.0|>=19.2.0']

Package mctc-lib conflicts for:
gcp-correction -> mctc-lib[version='>=0.2.4,<0.3.0a0']
dftd4-python -> dftd4[version='>=3.6.0,<3.7.0a0'] -> mctc-lib[version='>=0.2.4,<0.3.0a0|>=0.3.0,<0.4.0a0|>=0.3.1,<0.4.0a0']
dftd3-python[version='>=1.0'] -> simple-dftd3[version='>=1.0.0,<1.1.0a0'] -> mctc-lib[version='>=0.3.1,<0.4.0a0']

Package importlib_resources conflicts for:
qcelemental -> pint[version='>=0.10.0'] -> importlib_resources
qcfractal -> alembic -> importlib_resources
basis_set_exchange -> jsonschema -> importlib_resources[version='>=1.4.0']

Package pyparsing conflicts for:
ipykernel -> packaging -> pyparsing[version='<3,>=2.0.2|>=2.0.2,!=3.0.5|>=2.0.2,<3|>=2.0.2']
qcportal -> packaging -> pyparsing[version='<3,>=2.0.2|>=2.0.2,!=3.0.5|>=2.0.2,<3|>=2.0.2']
sphinx -> packaging[version='>=21.0'] -> pyparsing[version='<3,>=2.0.2|>=2.0.2,!=3.0.5|>=2.0.2,<3|>=2.0.2']
networkx -> matplotlib-base[version='>=3.4'] -> pyparsing[version='>=2.0.3,!=2.0.4,!=2.1.2,!=2.1.6|>=2.2.1|>=2.3.1|>=2.3.1,<3.1']
pytest[version='<8'] -> packaging -> pyparsing[version='<3,>=2.0.2|>=2.0.2,!=3.0.5|>=2.0.2,<3|>=2.0.2']

Package pyqt conflicts for:
adcc -> matplotlib[version='>=3.0'] -> pyqt[version='>=5.6.0,<5.7.0a0|>=5|>=5.10']
networkx -> matplotlib[version='>=3.3'] -> pyqt[version='>=5|>=5.10']

Package wheel conflicts for:
python=3.12 -> pip -> wheel
pip -> wheel

Package ncurses conflicts for:
python=3.12 -> ncurses[version='>=6.4,<7.0a0|>=6.4.20240210,<7.0a0']
python=3.12 -> readline[version='>=8.2,<9.0a0'] -> ncurses[version='>=6.3,<7.0a0']

Package jsonschema conflicts for:
nbsphinx -> nbformat -> jsonschema[version='>=2.0,!=2.5.0|>=2.4,!=2.5.0|>=2.6']
openfermion=1 -> nbformat -> jsonschema[version='>=2.0,!=2.5.0|>=2.4,!=2.5.0|>=2.6']
basis_set_exchange -> jsonschema

Package py conflicts for:
pytest-xdist -> pytest[version='>=6.2.0'] -> py[version='>=1.4.29|>=1.4.33|>=1.5.0|>=1.8.2']
pytest-xdist -> py[version='>=1.4.22']

Package python-fastjsonschema conflicts for:
nbsphinx -> nbformat -> python-fastjsonschema[version='>=2.15']
openfermion=1 -> nbformat -> python-fastjsonschema[version='>=2.15']

Package intel-openmp conflicts for:
ambit -> intel-openmp
adcc -> libtensorlight[version='>=3.0.1,<3.1.0a0'] -> intel-openmp

Package gmp conflicts for:
libint -> gmp[version='>=6.1.2,<7.0a0|>=6.2.0,<7.0a0']
libint -> mpfr[version='>=4.0.2,<5.0a0'] -> gmp[version='>=6.2.1,<7.0a0|>=6.3.0,<7.0a0']
scipy -> libgcc -> gmp[version='>=4.2']The following specifications were found to be incompatible with your system:

  - feature:/linux-64::__glibc==2.17=0
  - feature:/linux-64::__unix==0=0
  - feature:|@/linux-64::__glibc==2.17=0
  - feature:|@/linux-64::__unix==0=0
  - ipykernel -> __linux
  - ipykernel -> ipython[version='>=7.23.1'] -> __unix
  - libxc-c -> __glibc[version='>=2.17']
  - libxc-c -> cudatoolkit[version='>=11.2,<12'] -> __glibc[version='>=2.17,<3.0.a0']
  - openfermion=1 -> sympy -> __unix
  - postgresql -> tzcode -> __glibc[version='>=2.17,<3.0.a0']
  - qcfractal -> __unix
  - qcportal -> pyarrow[version='>=0.13.0'] -> __cuda[version='>=10.2|>=11.2']
  - qcportal -> pyarrow[version='>=0.13.0'] -> __glibc[version='>=2.17,<3.0.a0']

Your installed version is: not available
```