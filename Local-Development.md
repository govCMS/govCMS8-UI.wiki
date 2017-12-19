* [Build and compile assets](#build-and-compile-assets)
* [Drupal VM](#govcms8-ui-drupal-vm): An isolated virtual machine, built with [Vagrant](https://www.vagrantup.com/) and [Ansible](https://www.ansible.com/)

## Build and compile assets

Install the npm modules

    $ cd MYPROJECT
    $ npm (or yarn) install

Compile the assets

    $ cd MYPROJECT
    $ npm (or yarn) run prod (or dev)

Watch for changes and compile the assets

    $ cd MYPROJECT
    $ npm (or yarn) run watch

Watch for changes and compile the assets with browserSync

    $ cd MYPROJECT
    $ npm (or yarn) run browser-sync

Test

    $ cd MYPROJECT
    $ npm (or yarn) run test


## govCMS8 UI Drupal VM

Visit [Drupal VM](http://www.drupalvm.com/) for more details.

### Install dependencies

Download the Drupal VM dependencies listed in [Drupal VM's README](https://github.com/geerlingguy/drupal-vm#quick-start-guide). 

If you're running [Homebrew](http://brew.sh/index.html) on Mac OSX, this is as simple as:

    brew tap caskroom/cask
    brew install ansible
    brew cask install virtualbox vagrant

### Boot the VM


```cd``` into this project directory then run ```vagrant up```

### Knowing issues

 * [Virtualbox 5.2.0 and Vagrant 2.0.0](https://github.com/hashicorp/vagrant/issues/9090)
