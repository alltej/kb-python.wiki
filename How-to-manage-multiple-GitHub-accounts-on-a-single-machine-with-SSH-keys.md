This is for future reference (aka cheat-sheet) for managing git commands if having multiple accounts

1. **Generating the SSH Keys**

Before generating an SSH key, we can check to see if we have any existing SSH keys: `ls -al ~/.ssh` This will list out all existing public and private key pairs, if any.

If `~/.ssh/id_rsa` is available, we can reuse it, or else we can first generate a key to the default `~/.ssh/id_rsa` by running:

`ssh-keygen -t rsa`

A private key and public key `~/.ssh/id_rsa.pub` will be created at the default ssh location `~/.ssh/`.

For the work accounts, we will create different SSH keys. The below code will generate the SSH keys, and saves the public key with the tag “work-uname@workmail.com” to `~/.ssh/id_rsa_work.pub`

`$ ssh-keygen -t rsa -C "work-uname@workmail.com" -f "id_rsa_work"`

We have two different keys created:

`~/.ssh/id_rsa`
`~/.ssh/id_rsa_work`

2. **Adding the new SSH key to the corresponding GitHub account**

Copy the public key `$ pbcopy < ~/.ssh/id_rsa.pub` and then log in to your personal GitHub account:
Add the key under `Settings>SSH and GPG keys` in github.
Do the same for the work github account.

3. **Registering the new SSH Keys with the ssh-agent**

To use the keys, we have to register them with the ssh-agent on our machine. Ensure ssh-agent is running using the command 

`$ eval "$(ssh-agent -s)"`.

Add the keys to the ssh-agent:

`$ ssh-add ~/.ssh/id_rsa`
`$ ssh-add ~/.ssh/id_rsa_work`

4. **Creating the SSH config File**

`$ cd ~/.ssh/`
`$ touch config           // Creates the file if not exists`
`$ vi config   `

Make configuration entries for the relevant GitHub accounts similar to the one below in your `~/.ssh/config` file:

   `# Personal account, - the default config`
    Host github.com
       HostName github.com
       User git
       IdentityFile ~/.ssh/id_rsa

   `# Work account`
    Host work-uname.github.com  
       HostName github.com
       User git
       IdentityFile ~/.ssh/id_rsa_work

5. **Setting the git remote Url for the local repositories**

To list the config name and email in the local Git directory, do _`git config user.name`_ and _`git config user.email`_. If it’s not found, update accordingly.

`git config user.name "work-uname"   // Updates git config user name`
`git config user.email "work-uname@workmail.com"`


6. **Cloning Repositories**

git clone git@work-uname.github.com:work-uname/repo_name.git


7. **For Locally Existing Repositories**

git remote set-url origin git@work-uname.github.com:work-uname/repo_name.git

8. **If you are creating a new repository on local**

git remote add origin git@work-uname.github.com:work-uname/repo_name.git 