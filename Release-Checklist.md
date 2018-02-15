When you release a new pySBOL build, please:

1. Update the [`README.md`](https://github.com/SynBioDex/pySBOL/blob/master/README.md) to reflect the version number.
2. Update the [`setup.py`](https://github.com/SynBioDex/pySBOL/blob/master/setup.py) to reflect the version number.
3. Update readthedocs documentation. Be sure to bump version when there is a version number change. This can be done through updating [`conf.py`](https://github.com/SynBioDex/pysbol2/blob/master/docs/conf.py).
4. Compile the wrappers following the instructions in the libSBOL repository. Simply copy the project folder that is generated in your libSBOL release directory over into the pySBOL repository. For example, copy the Win_64_2 folder from libSBOL/release/wrapper into pySBOL/Win_64_2. Double-check that version number is updated in `__init__.py` for each and every distribution. Be sure to change [this file](https://github.com/SynBioDex/libSBOL/blob/master/wrapper/__init__.py) before compiling Python distributions to make this process easier.
4. Create Windows installers using scripts under [here](https://github.com/SynBioDex/pySBOL/tree/master/installer).
5. Create a [new release](https://github.com/SynBioDex/pySBOL/releases) with installers and necessary introductions. Be sure to bump version when there is a version number change.
6. Upload wheels to [PyPI](https://pypi.python.org/pypi) for `pip` support.
7. Upload Windows installation files to [Sourceforge](https://sourceforge.net/projects/pysbol/).
8. Update [SBOL website](http://sbolstandard.org/). Be sure to bump version when there is a version number change.