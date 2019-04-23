This is for future reference (aka cheat-sheet) for managing git commands if having multiple accounts

*1. **Generating the SSH Keys**

Before generating an SSH key, we can check to see if we have any existing SSH keys: `ls -al ~/.ssh` This will list out all existing public and private key pairs, if any.

If `~/.ssh/id_rsa` is available, we can reuse it, or else we can first generate a key to the default `~/.ssh/id_rsa` by running:

`ssh-keygen -t rsa`