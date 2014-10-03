###  Overview

* the Bradner Lab main EC2 instance is configured for packaging with the user `packager`
    * you can use the ubuntu ssh key to as packager
    * the gpg passphrase only needs to be entered after a reboot of the ec2 machine
        * contact jdimatteo@gmail.com if you need the gpg passphrase 
* Ubuntu Launchpad account name is dfbradnerlab@gmail.com
* `make dput` needs to be run from a proper environment to update the bamliquidator ppa versions

### Example Updating the Package Version

````
$ ssh packager@ec2
$ cd pipeline/bamliquidator_internal/
$ git pull
$ make dput
````

### Environment Setup Notes

1. Follow the steps on https://github.com/BradnerLab/pipeline/wiki/bamliquidator#check-list
2. `sudo apt-get install devscripts debhelper gnupg-agent pinentry-curses`
3. generate a gpg key
4. register the gpg key for the PPA
5. to reduce number of times entering the gpg passphrase, configure gpg-agent (e.g. see http://unix.stackexchange.com/questions/46960/how-to-configure-gpg-to-enter-passphrase-only-once-per-session)