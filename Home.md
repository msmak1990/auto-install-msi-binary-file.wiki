# Welcome to the _auto-install-msi-binary-file_ wiki!

### Below are steps on what script does:

No. | Steps
:----: | :----
1 | Pre-validate to check the administration right when executing the script.
2 | Pre-validate on three **required** parameters which are `*.msi` binary file name, `*.msi` binary directory, installation _log file_ directory.
3 | Validate the availability of full path of `*msi` binary file exists or not. If not, then throw the exception error message.
4 | Install silently `*msi` binary file 
5 | Throw an error exception handling message if getting an error during the installation process.
6 | Write the installation process into the file from the base location directory of `*msi` binary file.  
