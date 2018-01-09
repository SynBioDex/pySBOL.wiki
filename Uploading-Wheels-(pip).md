### Before generating and uploading wheels, read this information carefully
**Versioning in PyPI is very strict. You need to follow a [specific guideline](https://www.python.org/dev/peps/pep-0440/) when bumping the version number.**

**There is absolutely ***NO*** do-overs. Once you upload a version, that namespace is occupied forever. Therefore, we will follow post-release version scheme for minor bug fixes. When you wish to upload a new version without changes in version number, add `.post<post-release-version-number>` at the end.**

pySBOL supports Microsoft Windows, Apple Mac OS X, and various Linux distros. Check each section for detailed instructions.

[Windows](https://github.com/SynBioDex/pySBOL/wiki/Uploading-Wheels-(pip)#windows)

[Mac OS X](https://github.com/SynBioDex/pySBOL/wiki/Uploading-Wheels-(pip)#mac-os-x)

[Linux](https://github.com/SynBioDex/pySBOL/wiki/Uploading-Wheels-(pip)#linux)

### Windows

To generate wheels and upload it to PyPI, you need Python, [twine](https://pypi.python.org/pypi/twine), and PyPI account with the right authentication. Make sure that the version number in [`setup.py`](https://github.com/SynBioDex/pySBOL/blob/master/setup.py) is correct. For different versions of Python, it is recommended to use [miniconda distributions](https://conda.io/miniconda.html), as linking command console with different Python executable can become messy.

To build a Python wheel run:

`python setup.py bdist_wheel --python-tag=cp27 --plat-name=win_amd64`

in command console. Above line generates a Python wheel for 64-bit Python 2.7. Change flags if you want to generate wheels for different Python versions (cp35, cp36, etc.) or different architecture (win32). Once finished, a wheel will be generated under `dist` folder within sub-folder (Win_64_2, etc.) with name such as:

`pySBOL-2.3.0.post1-cp27-none-win_amd64.whl`

Make sure to rename 'none' to 'cp27m' (or 'cp36m', etc.). 

To upload the wheels to PyPI, run:

`twine upload <file-location> -u <username> -p <password>`

It is also possible to configure a `.pypirc` file so that you don't have to type in your username and password every time when you upload. See [this page](https://packaging.python.org/tutorials/distributing-packages/#create-an-account) for more info.

### Mac OS X

### Linux

Because there are numerous different Linux distros out there, generating wheels can be quite strenuous. Thus, we utilize [manylinux](https://github.com/pypa/manylinux) to generate a manylinux-compatible wheel that will work on most of the modern Linux distros. To generate pySBOL wheels for Linux using manylinux container, you will need [Docker](https://www.docker.com/). That means technically you don't need a Linux machine!

In order for maximum compatibility, current manylinux container is based on ancient Cent OS 5. This means we will have to do a lot of tinkering to make this work! Following the commend line below step-by-step will lead you to a functional pySBOL manylinux wheel. Before generating wheels, make sure that the version number in [`setup.py`](https://github.com/SynBioDex/pySBOL/blob/master/setup.py) is correct.

**Running manylinux container**
`docker pull quay.io/pypa/manylinux1_x86_64`
`docker run -it quay.io/pypa/manylinux1_x86_64 bash`
