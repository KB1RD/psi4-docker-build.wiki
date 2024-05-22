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

# Adding Functionals

* As documented above, functionals are implemented in `psi4/driver/procrouting/dft/`

* Code in `dft_builder.py` initializes all functionals based on dictionaries stored in `*_functionals.py` files
  * Dict format is defined [here](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L33). Yes, the unbalanced curly braces are a typo.
* Functionals in `libxc_functionals.py` are **pure** LibXC functionals -- Both the exchange and correlation components are implemented in LibXC as part of the same code
  * The `"xc_functionals"` map lists out the XC functionals and their arguments to use from LibXC. I have never seen a case where more than one functional is present, but it seems like the code [can support it](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L266).
  * Most functionals are listed out like so: `"xc_functionals": {"<NAME>": {}}`, where `<NAME>` is the [LibXC functional name](https://libxc.gitlab.io/functionals/). The empty `{}` means that none of the constants/parameters to the functional are modified.
  * These are missing citation and description fields since these are provided in the [LibXC docs](https://libxc.gitlab.io/functionals/).
  * Implementing these functionals is really easy: Find the corresponding line in the functional list, and put that name in the `"xc_functionals"` field. Optionally add aliases.

* Everything else is a bit more complex, and uses more [Superfunctional fields](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L33)
  * These functionals are build from X and C components from LibXC. Simply [add them individually.](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/mgga_functionals.py#L288)
  * Citations are not needed if the citation is the same as that from LibXC. However, many papers introduce novel combinations of existing density functionals. Citations **are** needed (as the citation is not in LibXC) for these. [Example](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/gga_functionals.py#L34).
  * All exchange functionals come directly from LibXC, except for the following caveats:
    * The Hartree-Fock Exchange, which is defined OUTSIDE of the [`"x_functionals"` field](https://github.com/UBCC3/psi4/blob/ba3164c5be93d511ed8118b313f187171883dd71/psi4/driver/procrouting/dft/lda_functionals.py#L57). Notice there I replaced the whole LibXC functional field with the `x_hf` exchange, and turned the `alpha` up to 1 to make it appear. (**TODO:** Was I also supposed to turn the beta up??)
    * Functionals with [tweaks to the constant terms](https://github.com/psi4/psi4/blob/master/psi4/driver/procrouting/dft/hyb_functionals.py#L134) presumably based on a refit. These still come from libxc, but LibXC is told to apply those tweaks.
    * A mix of a density functional and the [Hartree-Fock exchange](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/hyb_functionals.py#L263). The DFT still comes from LibXC, but has an additional constant coefficient.
    * Psi4 implements the [mp2 correlation directly](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L67). I guess its the [correlation analog of the `x_hf` parameter](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dh_functionals.py#L357), as it is similarly used in mixed functionals.
    * Presumably, a mix of density functionals with alphas that sum to one. See below. Haven't tried this yet, hasn't been done.
  * Again, aliases should be used to make life for everyone easier.
  * Those are all the examples I can think of?
  * The exact formula for constructing one of these functionals is [defined at the top of the superfunctional header file](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/src/psi4/libfunctional/superfunctional.h#L55):
    * `E_XC = E_X + E_C + E(-D)`
    * `E_X  = (1-\alpha_x) E_X^DFA [\omega_x] + \alpha_x E_X^HF + (1-\alpha_x) E_X^HF,LR`
    * `E_C  = E_C^DFA [\omega_c] + \alpha_c E_C^MP2`
    * ~**TODO:**~ I'm not entirely convinced that this is right... There is more than one alpha parameter. See the difference between [here](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L309) and [here](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L346) (latter link using defs [here](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L302), and [here](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L329)) -- No, it isn't the whole story, see below...
    * ~**TODO:**~ Can alpha parameters be used to make a linear combination? Note: won't work for linear combination of same fnctl with different "tweaks".
    * **EDIT:** Yes, it can! The alpha paramater for an [X fnctl is actually `(1-alpha)`](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/src/psi4/libfunctional/functional.h#L54), and the alpha parameter for the HF energy is specified separately. Notice how for the hybrid fnctls, the alphas between the X fnctl and the X HF always add to 1 -- This is because the former is alpha and the latter is `(1-alpha)`. Because the alphas are split up, we can actually (kindof) abuse this for a linear combination.
  * **TL;DR** - Psi4 redefines `"alpha"` to mean a coefficient for each place where it is defined. Hence, to implement a linear combination of several density functionals, *no modification of the Psi4 codebase needs to be done*. The [comment at the top of the superfunctional file](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/src/psi4/libfunctional/functional.h#L45) is wrong.

* Dispersion
  * Dispersion is referred to by the `-whatever` at the end of the DFT name. Ex, `B3LYP-D3` has `D3` dispersion correction.
  * Many dispersion-corrected functionals are built [from QCEngine](https://github.com/MolSSI/QCEngine/blob/master/qcengine/programs/empirical_dispersion_resources.py).
    * Dispersion correction coeffs are [pulled from that file](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/dft_builder.py#L157) and added as new density functionals. Some functionals that I have implemented are "magically" dispersion-corrected by QCengine. I don't have to do a thing and `OLYP-D3BJ` shows up in my DFT list after I add `OLYP` itself.
    * You can also [manually specify dispersion parameters](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/hyb_functionals.py#L559). The QCEngine corrected version is not created if a DFT with the same name already exists. Be sure you get **ALL** the aliases or a QCengine version could end up being loaded alongside your new version with a similar name (ex, difference of a `-` and `_` could mean that you load dispersion corrections from a different source!)
    * Finally, LibXC has some dispersion corrections build in. See `HYB_GGA_XC_WB97X_D3` for example. I don't understand the role of the [additional dispersion definition](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/driver/procrouting/dft/libxc_functionals.py#L113) here. **TODO:** Does this dispersion definition have an effect? Wouldn't this add the dispersion correction twice?

* Misc other stuff
  * DFTs are added in order. Colliding names are ignored; First functional to be added wins. As I said above, make sure that your aliases are the same so you don't end up with functionals from different sources with equivalent (but slightly different) names.
  * [Superfunctional `grac_*`](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/src/psi4/libfunctional/superfunctional.h#L85) -- **TODO**: What does it do? How do I use it in the dict schema?
  * [Superfunctional VV10](https://github.com/psi4/psi4/blob/bf9d20fc579995b0bc2c38b749a31c0d6f85c82e/psi4/src/psi4/libfunctional/superfunctional.h#L93) -- **TODO:** Is it being used? If so, where? How do I use it in the dict schema?

## Process
As you can see, implementing DFTs isn't very difficult, but requires that you have the right functionals and constants.