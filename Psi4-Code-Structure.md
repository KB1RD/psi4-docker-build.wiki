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

# Cleaning

Between subsequent calculations, you **MUST** clean using `psi4.core.clean()`. I couldn't find this in any of the tutorials, but if you don't do it, you get something like:
```
Traceback (most recent call last):
  File "test.py", line 47, in <module>
    h2oi = energyFromGeometryFile('geometries/01.xyz', method="ccsd")
  File "test.py", line 27, in energyFromGeometryFile
    return calculateEnergy(text, method, basis)
  File "test.py", line 12, in calculateEnergy
    e = psi4.energy(method + '/' + basis)
  File "/home/ubuntu/build/build/stage/lib/psi4/driver/driver.py", line 525, in energy
    wfn = procedures['energy'][lowername](lowername, molecule=molecule, **kwargs)
  File "/home/ubuntu/build/build/stage/lib/psi4/driver/procrouting/proc.py", line 871, in select_ccsd
    return func(name, **kwargs)
  File "/home/ubuntu/build/build/stage/lib/psi4/driver/procrouting/proc.py", line 2894, in run_ccenergy
    ref_wfn = scf_helper(name, **kwargs)  # C1 certified
  File "/home/ubuntu/build/build/stage/lib/psi4/driver/procrouting/proc.py", line 1887, in scf_helper
    e_scf = scf_wfn.compute_energy()
  File "/home/ubuntu/build/build/stage/lib/psi4/driver/procrouting/scf_proc/scf_iterator.py", line 82, in scf_compute_energy
    self.initialize()
  File "/home/ubuntu/build/build/stage/lib/psi4/driver/procrouting/scf_proc/scf_iterator.py", line 197, in scf_initialize
    self.form_H()
RuntimeError: 
Fatal Error: PSIO_ERROR: 18 (Incorrect block end address)

Practical advice: This error is probably disk related. First, check that your scratch isn’t full.
Second, make sure that you’re setting scratch ("psi4 -s" or "export PSI_SCRATCH") rather than letting it 
default to /tmp. Third, run the job again to see if the error is reproducible.
If it persists, finally, file an issue.

Error occurred in file: /home/ubuntu/build/psi4/src/psi4/libpsio/error.cc on line: 142
The most recent 5 function calls were:

psi::PsiException::PsiException(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, char const*, int)
psi::PSIO::write(unsigned long, char const*, char*, unsigned long, psi::psio_address, psi::psio_address*)
psi::PSIO::write_entry(unsigned long, char const*, char*, unsigned long)
psi::Matrix::save(psi::PSIO*, unsigned long, psi::Matrix::SaveType)
```

Unfortunately, the error isn't very helpful in determining this; I only figured out the cause by guessing that perhaps some stuff had been left over from the last calculation (since both calculations worked independently) and searching "psi4 clean up" online...

## Issues with Cleaning

I should note that sometimes, I've still seen issues even after cleaning. In these cases, restart Python completely. This can be an issue with Jupyter notebooks.