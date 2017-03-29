## dependencies

* osx 10.12 or higher version is tested.
* node version v6.7.0
* npm version 3.10.3
* nvm version 0.33.1

We recommend using nvm to manage node version.

## build 
`npm install && script/build --install`

In china you can use `cnpm install && script/build --install` instead

## FAQ

### 1 install https://atom.io/download/electron/v1.3.13/iojs-v1.3.13.tar.gz failed
iojs-v1.3.13.tar.gz stores on amazon S3. Use a vpn to download it.   
If you use shadowsocks you can follow [this](http://droidyue.com/blog/2016/04/04/set-shadowsocks-proxy-for-terminal/) to setup your terminal.

### 2 script/build failed. Cannot find module `github-download`  
cd script && npm install
