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
I still can't install the dependencies; I'm still stuck on `conda env update psi4 -f env_p4env.yaml` since it can't resolve dependencies. TODO: Paste logs