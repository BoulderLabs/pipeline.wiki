h3. Overview

* the Bradner Lab main EC2 instance is configured for packaging with the user `packager`
    * you can access this user by logging in as the ubuntu user then doing `sudo su packager`
* Ubuntu Launchpad account name is dfbradnerlab@gmail.com

h3. Environment Setup Notes

1. Follow the steps on https://github.com/BradnerLab/pipeline/wiki/bamliquidator#check-list
2. `sudo apt-get install devscripts debhelper gnupg-agent pinentry-curses`
3. generate a gpg key
4. register the gpg key for the PPA
5. 