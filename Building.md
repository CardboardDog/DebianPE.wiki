## Preface
You will need a Linux system with the packages listed [here](https://github.com/CardboardDog/DebianPE/wiki) installed.
Before building make sure to make the shell scripts executable: `$ chmod u+x *.sh`
> Remember: you can find prebuilt ISOs [here](https://github.com/CardboardDog/DebianPE/releases)!
## Configuring
This section will help you config DebianPE before building. Each of these setting can be found in `config.sh`.
### Automatic Downloads
By default DebianPE will automatically download the Debian ISO before patching.
#### Disabling
To use your own ISO set `DO_CHECKSUM=true` to `false` in `config.sh`. Next create a folder named "iso" and put your ISO inside. (You may change the location of the ISO by editing the `LOCATION="iso"` setting.) 
> If you decide to turn off automatic downloads I recommend [disabling](https://github.com/CardboardDog/DebianPE/wiki/Building#disabling-1) checksums and doing them manually.
#### URL
The URL can be changed in `config.sh`, change `DEBIAN_URL="https://cdimage.debian.org/debian-cd/current-live/${ARCH}/iso-hybrid"` to the preferred URL or mirror.
#### Version
Switching versions of Debian can be done in `config.sh` by swapping out `VERSION="12.11.0"`.
> Make sure the specified version is available on the URL stored in `config.sh`.
### Checksums
Before patching the ISO DebianPE will automatically perform a checksum on the ISO, if the checksum fails DebianPE will warn you but the patch will continue as normal. 
#### Disabling
To disable checksums `DO_CHECKSUM=true` must be set to `false`.
### Architectures
Although DebianPE can target arm64 or other architectures supported by Debian its not recommended.
#### Changing
You can change the target architecture in `config.sh` by editing `ARCH="amd64"`
###
## Building
This section will help you patch an ISO assuming you have configured DebianPE properly.
### Automatically
To patch your ISO execute `$ ./make.sh`
### Manually
While not recommended you can patch your ISO manually.
#### Cleaning
First you should execute `$ ./clean.sh` to remove any residual files from previous builds.
#### Downloading
Next execute `$ ./download.sh` if everything looks good proceed to the next step, if not check `config.sh` and make sure that your configuration is in good order.
#### Patching
Finally execute `$ ./patch.sh` you should find a new ISO in the dist folder.
> Make sure you delete any previously built ISOs in the dist folder or you will get an error.
***
That's it, you can now proceed to [installing](https://github.com/CardboardDog/DebianPE/wiki/Installing).