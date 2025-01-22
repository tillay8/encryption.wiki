## get the repo

To install this project, you first need to download the github repo

this can be done by running 
```
git clone https://github.com/tillay8/encryption
```
and then
```
cd encryption
```
to get into the directory

The directory is divided into 3 subdirectories

`pgpcli` - Source code for the go script pgpcli for the PGP standard of encryption

`symmetric` - Source code for all of the direct end-to-end encryption using AES. 

`scripts` - Various bash scripts to do various tasks involving encryption

## Running python scripts
To run a python script from the encryption top directory, run 
```
python3 symmetric/<python script name>.py <flags>
```
## To install pgpcli

make sure you are in the pgpcli subdirectory

run
```
go build -o pgpcli
```
this will download dependencies then create a pgpcli binary that can be run like so from the base directory:
```
pgpcli/pgpcli
```