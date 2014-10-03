###  Overview

* `make dput` needs to be run from a proper environment to update the bamliquidator ppa version
* the Bradner Lab main EC2 instance is configured for packaging with the user `packager`
    * you can use the ubuntu ssh key to as packager
    * the gpg passphrase only needs to be entered after a reboot of the ec2 machine
        * contact jdimatteo@gmail.com if you need the gpg passphrase 
* Ubuntu Launchpad account name is dfbradnerlab@gmail.com
    * Upload errors and acknowledgments are emailed to dfbradnerlab@gmail.com
* it takes a few minutes for new versions to be published
    * it takes a couple minutes for the upload acknowledgment to be emailed
    * next, it takes a couple more minutes to go from status "Pending" to "Published" at https://launchpad.net/~bradner-computation/+archive/ubuntu/pipeline/+packages

### Example Updating the Package Version

````
$ ssh packager@ec2
$ cd pipeline/bamliquidator_internal/
$ git pull
$ make dput
````

### Environment Setup Notes

1. Follow the steps on https://github.com/BradnerLab/pipeline/wiki/bamliquidator#check-list
2. `sudo apt-get install devscripts debhelper gnupg-agent pinentry-curses python-stdeb python-all-dev`
3. generate a gpg key and register the gpg key for the PPA
    * I don't remember how I did this, but you can copy the already registered key by copying the whole ec2:/home/packager/.gnupg directory to another computer to get up and running
4. to reduce number of times entering the gpg passphrase, configure gpg-agent (e.g. see http://unix.stackexchange.com/questions/46960/how-to-configure-gpg-to-enter-passphrase-only-once-per-session)