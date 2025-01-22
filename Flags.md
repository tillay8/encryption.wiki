Flags are additions to scripts that modify their usage

These flags work on image.py, encrypt.py, and utils.py:

- `-p`: create new password, overwrite current saved password with it, and copy the new one to the clipboard. Add a number with the length of the password after. Example: `python3 utils.py -p 420`

- `-n`: manually type in a new password

These work on discord.py:

- `listen`: run the version that is the receiver for all discord messages in the channel

- `send`: run the version that sends discord messages in the channel