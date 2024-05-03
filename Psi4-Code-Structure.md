* Core code in `psi4/src/psi4`. It's organized into independently built libraries.
    * The PYTHON code calls each of these libraries -- Serves as the "glue" between them
* Functionals -- Built from `psi4/src/psi4/libfunctional`
    * Some functionals appear to be defined somewhere in the Psi4 codebase
    * Others come with [`LibXC`](https://libxc.gitlab.io/) -- They are wrapped by `LibXCFunctional`
    * All functionals are loaded by `psi4/driver/procrouting/dft/dft_builder.py`:
```py
dict_functionals = {}
dict_functionals.update(libxc_functionals.functional_list)
dict_functionals.update(lda_functionals.functional_list)
dict_functionals.update(gga_functionals.functional_list)
dict_functionals.update(mgga_functionals.functional_list)
dict_functionals.update(hyb_functionals.functional_list)
dict_functionals.update(dh_functionals.functional_list)
```
* You can select which functional and basis set you use from the Python API like so: (Example for calculating energy of H2O)
```py
import psi4

psi4.set_memory('500 MB')

h2o = psi4.geometry("""
O
H 1 0.96
H 1 0.96 2 104.5
""")

# e = psi4.energy('<functional>/<basis>')
e = psi4.energy('b3lyp/6-31g')

print()
print("Energy is", e, "Hartrees")
```
Both the functional and basis must be lower case. The complete list of functionals can be found by looking at those python files above. The complete list of bases is in `psi4/share/psi4/basis/`.