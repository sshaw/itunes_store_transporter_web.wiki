To use the Transporter GUI you must first [install The Transporter](https://itunespartner.apple.com/en/movies/faq/Transporter_Getting%20Set%20Up)

## Windows

It'll work, just no instructions yet. 

## GNU/Linux

### System Dependencies

Should be installed as the root user. See distribution specific list below.

#### Fedora

```
yum install ruby.x86_64
yum install ruby-devel.x86_64
yum install gcc.x86_64
yum install make.x86_64
yum install sqlite-devel.x86_64 # or whatever DB you use
```

#### Ubuntu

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

### Transporter GUI

After install your [system's dependencies](#system-dependencies), from the itunes_store_transporter_web root directory run: 
```
ruby install.rb
```

Now follow the prompts.