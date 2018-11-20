The IP/domain and listening port of your the Apollo client server will need to be hard-coded into _apollo_client.py_ before a standalone executable is created using the below instructions.

On Linux you will need _Python 2.x_, _PyInstaller_, and _pycrypto_, then run something like the below command to generate a _dist/ _folder that contains a stand-alone ELF executable:

`pyinstaller2 --onefile basicRAT_client.py `

On Windows you will need _Python 2.x_, _PyInstaller_, _pycrypto_, _pywin32_, and _pefile_, then run something like the below command to generate a _dist/_ folder that contains a stand-alone portable executable:

`C:\path\to\PyInstaller-3.2\PyInstaller-3.2\pyinstaller.py --onefile basicRAT_client.py`
