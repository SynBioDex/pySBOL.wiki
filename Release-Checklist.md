When you release a new pySBOL build, please:

1. Update the README.md to reflect the version number.
2. Update the setup.py to reflect the version number.
3. Update readthedocs documentation. Be sure to bump version when there is a version number change. This can be done through conf.py (https://github.com/SynBioDex/pysbol2/blob/master/docs/conf.py).
4. Put all the necessary files for each and every distributions (i.e. Win 32 Python 2). Double-check that version number is updated in `__init__.py`
4. Create Windows installers.
5. Create a new release with installers and necessary introductions. Be sure to bump version when there is a version number change.
6. Update SBOL website. Be sure to bump version when there is a version number change.