## Setup

```
cd /path/to/somewhere/
middleman init project
cd project
git clone git@github.com:nakamurakengo/scotch-box.git scotchbox
cd scotchbox
vagrant up
```

## How to use

Vagrant's Apache sends request to host's middleman if a file does not exist.  
```
cd /path/to/somewhere/project/
middleman server
```
Start vagrant if not started.


## Ports

http://192.168.33.10 for build directory  
http://192.168.33.10:8080 for source directory
