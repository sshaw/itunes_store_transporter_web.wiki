To use the Transporter GUI you must [install The Transporter](https://itunespartner.apple.com/en/movies/faq/Transporter_Getting%20Set%20Up) (`iTMSTransporter`)

Once installed you can [run one of our Docker images](https://cloud.docker.com/u/screenstaring/repository/docker/screenstaring/itunes-store-transporter-gui) or [install it for your system](#system-install).

## Docker Image

1. [Install Docker](https://www.docker.com/products/docker-desktop)
1. [Run our Docker image](https://cloud.docker.com/u/screenstaring/repository/docker/screenstaring/itunes-store-transporter-gui#usage)

## System Install

1. [Install your system's dependencies](#system-dependencies)
1. [Install The GUI](#itunes-store-transporter-gui)

### System Dependencies 

#### Windows

Install Ruby with DevKit. If you're using MySQL you must use Ruby < 2.4. 

* Ruby 2.3 With DevKit
  * [x86 (32 Bit)](https://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-32-4.7.2-20130224-1151-sfx.exe)
  * [x64 (64 Bit)](https://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-64-4.7.2-20130224-1432-sfx.exe)

* Ruby 2.4 With DevKit
  * [x86 (32 Bit)](https://github.com/oneclick/rubyinstaller2/releases/download/rubyinstaller-2.4.4-2/rubyinstaller-devkit-2.4.4-2-x86.exe)
  * [x64 (64 Bit)](https://github.com/oneclick/rubyinstaller2/releases/download/rubyinstaller-2.4.4-2/rubyinstaller-devkit-2.4.4-2-x64.exe)
   
All Ruby downloads can be found [here](https://rubyinstaller.org/downloads/)

#### GNU/Linux

All dependencies should be installed as the root user. See distribution specific list below.

##### Fedora

```
yum install ruby.x86_64
yum install ruby-devel.x86_64
yum install gcc.x86_64
yum install make.x86_64
yum install sqlite-devel.x86_64 # or whatever DB you use
```

##### Ubuntu

```
apt install openjdk-8-jre # required by iTMSTransporter
apt install ruby2.3
apt install ruby2.3-dev
apt install build-essential
apt install zlib1g-dev
apt install liblzma-dev
apt install libffi-dev
apt install libxml2-dev
apt install libxslt1-dev
apt install libsqlite3-dev # or whatever DB you use
```
## iTunes Store Transporter GUI

After installing your [system's dependencies](#system-dependencies), from the itunes_store_transporter_web root directory run: 
```
ruby install.rb
```

Now follow the prompts.

For installation options see `ruby install.rb --help`.


Information on starting/stopping the web server and workers, and configuring The GUI can be found [here](https://github.com/sshaw/itunes_store_transporter_web#installation).  

