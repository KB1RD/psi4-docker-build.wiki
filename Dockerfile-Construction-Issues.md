I probably should've written this down while I was writing the dockerfile, but anyway here are a few quick notes before I forget:

1. I tried to build without Docker on Linux (Ubuntu 20.04), but I had an issue with cmake: https://forum.psicode.org/t/build-failing-property-vendor-is-not-allowed/3050/3
    1. Ironically, the docker container builds on the same version of Ubuntu with the same cmake version... But it works
2. The Dockerfile is based on the Azure Linux pipeline: https://github.com/psi4/psi4/blob/master/.azure-pipelines/azure-pipelines-linux.yml
3. First, I got Psi4 to build using the files copied into the Docker container when it was build. I don't want to do this because then each time I want to test an update the container has to *completely* rebuild, but it helped test. Then, I simply used a volume to mount my local Psi4 directory in the container
    1. Initially, it failed with something like the following message:
        > Could NOT find Python (missing: Python_NumPy_INCLUDE_DIRS NumPy) (found
suitable version “3.9.19”, minimum required is “3.8”)
    2. To fix this, I deleted the Psi4 directory entirely, deleted all intermediate docker containers, and re-cloned Psi4. This fixed the issue. Previously, I had deleted the build directory and `.gitignore`-d files entirely, so I'm not sure what was different here, but its been working since
    3. Jinlin encountered the same error on an M1 Mac, and was able to fix the issue with a dependency version change: https://forum.psicode.org/t/failed-to-build-psi4-from-source-using-conda-on-macos-silicon/3053
4. Useful docker commands:
    1. Docker doesn't clean up after itself post-build, so these commands are helpful in freeing up on the order of `10^1` GB from your disk. But, **use these carefully, they may delete stuff you want.**
    2. Remove ALL stopped containers: `docker rm $(docker ps -a -q)`
    3. Remove ALL unused and untagged images: `docker rmi $(docker images --filter "dangling=true" -q --no-trunc)`