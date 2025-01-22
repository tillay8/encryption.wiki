Discord.py is designed for seamless encryption integration with discord. 

It only works on linux. However, a desktop environment is not required :) 

## Dependencies

This requires the python library [pycryptodome](https://pypi.org/project/pycryptodome/)

pycryptodome can be installed with pip (`pip install pycryptodome`)

it can also be installed with some package managers (`sudo pacman -S python-pycryptodome`)

# To use

put your discord token into a file named `token` in the directory `~/tilcord`. This is the default configuration file directory

if you dont know how to get your discord token, google it

make the file `~/tilcord/channel` to be the channel id of where you want to send the messages

to set it from inside the script, type `set <channel id>`

you also needs a users.csv script at `~/tilcord/users.csv`. This script should be formatted like so:
```
user1, red
user2, blue
user3, teal
```
Currently supported colors are:

`black, dark_red, green, dark_yellow, dark_blue, purple, teal, light_gray, dark_gray, red, lime, yellow, blue, magenta, cyan, and white`

Hopefully in the future, support will be added for the proper role colors. 

to add a user from within the script, type `adduser username, color` into the send console. If it worked, it will give an output, otherwise try again. 

if you run the script with flag `-listen` it will print out all decrypted messages in real time that are sent in that channel

if you run the script with flag `-send` it will prompt for a message to send to the channel, and then send it encrypted

make sure you have already set a password with encrypt, image, or utils scripts and and a [flag](https://github.com/tillay8/encryption/wiki/Flags)