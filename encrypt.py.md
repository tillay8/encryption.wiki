encrypt.py is located at [symmetric/encrypt.py](https://github.com/tillay8/encryption/blob/main/symmetric/encrypt.py)

It only works on linux with a desktop environment installed. 

## Dependencies

This requires the python libraries [pycryptodome](https://pypi.org/project/pycryptodome/) and [cryptography](https://pypi.org/project/cryptography/) 

these can be installed with pip (`pip install pycryptodome cryptography`)

it can also be installed with some package managers (`sudo pacman -S python-pycryptodome python-cryptography`) (`sudo apt install python3-pycryptodome`)

If you are on X11, install the clipboard tool `xclip` with your package manager

If you are on Wayland, install the clipboard tool `wl-clipboard` with your package manager

to figure out which you are on, run 
```
echo $XDG_SESSION_TYPE
```
## Running
```
python3 symmetric/encrypt.py
```
When run, the script checks what is on your clipboard. 

If it is unencrypted text, it prompts the user to type something to encrypt. 

If it is encrypted text, it decrypts it and prints that out. 

This program is compatible with [flags](https://github.com/tillay8/encryption/wiki/Flags). 