image.py is located at [symmetric/image.py](https://github.com/tillay8/encryption/blob/main/symmetric/image.py)

It only works on linux with a desktop environment installed.

## Dependencies

This requires the python library [pycryptodome](https://pypi.org/project/pycryptodome/) and also [pillow](https://pypi.org/project/pillow/)

pycryptodome and pillow can be installed with pip (`pip install pycryptodome pillow`)

it can also be installed with some package managers (`sudo pacman -S python-pycryptodome python-pillow`)

If you are on X11, install the clipboard tool xclip with your package manager

If you are on Wayland, install the clipboard tool wl-clipboard with your package manager

to figure out which you are on, run
```
echo $XDG_SESSION_TYPE
```
## Usage

This script is designed to encrypt and decrypt images securely. 

To use:

First, take a **screenshot** and make sure the image is copied to your clipboard after running.

Then, run the script with 
```
python3 symmetric/image.py
```
this will replace the image on your clipboard with a bunch of encrypted text. 

pasting the text in a discord text box will create a `message.txt`. send that

To decrypt an image, click the download button in the bottom right corner of the discord file box. 

This will download it to the `~/Downloads` directory. 

Then, run the python script again. It should detect the `~/Downloads/message.txt`, decrypt it, and open it as an image in your default image viewing tool, and then delete the local message file

(The default image tool can be changed by changing the instance variable `image_viewer`)

You can also have encrypted text on your clipboard to decrypt, but that is not recommended due to how discord stores images. 


 