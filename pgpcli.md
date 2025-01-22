For sharing passwords between people securely use pgpcli.

The only dependency is go, which can be installed using your package manager, usually under the name of `go` or `golang`

pgpcli uses the PGP asymetric standard for encryption and provides a wrapper for PGP encryption

to compile:

make sure you are in the pgpcli subdirectory, then run 
```
go build -o pgpcli
```
this will create a pgpcli binary, which can be "dot slashed" or run by 
```
./pgpcli
```
Note: this binary can be run from anywhere, as long as you write the path to it properly

The menu is pretty straightforward. By default, keys are stored in ~/wpgp, but that can be changed by modifying the source code

pgpcli also checks your clipboard to see if you have a public or private key on your clipboard, and will run the proper steps if so.