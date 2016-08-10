The `setup.py` script will generate executable files based on the code in `main.py`

Default behavior of this script will vary based on your IDE or interpreter. Some will dump the source code in a folder called _dist_, others will dump it directly in the directory of execution. The former is preferable, as it contains exactly what is needed (nothing more, nothing less*) for execution.

Calling the command `python setup.py` should generate the files as expected.

To prepare a Flash Drive based on the output files, copy the entire contents of the dist folder or generated output to a flash drive. Make all files except for the `.exe` file hidden.
Make sure to copy the necessary files, named correctly, to a directory on the flash drive called _programs_. Currently these files are:
* MWB.exe - Malwarebytes Installer
* ESET.exe - ESET Smart Installer
* SAS.exe - SuperAntiSpyware Installer
* SB.exe - SpyBot S&D2 Installer
* HC.exe - HouseCall Scanner
* CC.exe - CCleaner Installer
* MSE.exe - Microsoft Security Essentials Installer
* devcon.exe - Windows Device Console 'devcon' program
* Wi-Fi.xml - The NIUwireless network profile as exported from `netsh wlan export profile NIUwireless`
* AIO.exe - All In One Windows Repair Installer
* awp.exe - Pharos Anywhere Printer install