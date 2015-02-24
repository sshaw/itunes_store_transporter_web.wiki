## GNU/Linux

### Fedora

As the root user:

```
yum install ruby.x86_64
yum install ruby-devel.x86_64
yum install gcc.x86_64
yum install make.x86_64
yum install sqlite-devel.x86_64 # or whatever DB you use
```

Then, from the itunes_store_transporter_web root directory: 
```
ruby setup.rb
```

Now follow the prompts.