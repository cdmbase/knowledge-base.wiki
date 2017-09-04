

vscode
======

OS X

git clone https://github.com/microsoft/vscode
cd vscode
./scripts/npm.sh install

npm run compile


To build @vscode/base-node
--------------
```js
npm run vsBaseNodeBuild
```
And run the commands the `config/dist-vs-base-node/` location. 
Commands are in file `config/packages/vsBaseNode-postscript.sh`