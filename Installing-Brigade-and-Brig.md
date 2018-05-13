[Developers Guide](https://github.com/Azure/brigade/blob/master/docs/topics/developers.md)
to build the binary. Assuming Brigade is cloned and prerequisites met, simply run:

```bash
$ make brig
```
## Clone the Repository In GOPATH

Follow these steps when cloning the brigade repository to use an existing `GOPATH` for your system:

```bash
export GOPATH=$(go env GOPATH) # GOPATH is set to $HOME/go by default
export PATH=$GOPATH/bin:$PATH # 'make bootstrap brig' will try to execute binnaries in $GOPATH/bin
mkdir -p $GOPATH/src/github.com/Azure
git clone https://github.com/Azure/brigade $GOPATH/src/github.com/Azure/brigade
cd $GOPATH/src/github.com/Azure/brigade
```

To build just the client binaries, run this:

```
$ make bootstrap brig
```

Export path

For example, in Mac it looks like below.
```
export PATH=$PATH:/Users/<user>/go/src/github.com/Azure/brigade/bin/bin
```
