minimal.py is located at [symmetric/minimal.py](https://github.com/tillay8/encryption/blob/main/symmetric/minimal.py)
## About
minimal.py is special because it only has the base required features and thus has wider compatibality. 

## Dependencies

This requires the python library [pycryptodome](https://pypi.org/project/pycryptodome/)

pycryptodome can be installed with pip (`pip install pycryptodome`). This is the best option for windows. 

it can also be installed with some package managers (`sudo pacman -S python-pycryptodome`)

## Running
```
python3 symmetric/minimal.py
```
to use, type your message into the text box. 

if its unencrypted, it will encrypt it and print the encrypted text which can then be copied

if it is encrypted, it will decrypt it and print the decrypted version.