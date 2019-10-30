# Generating a gpg key to add in repos for decrypting secret files

1- install gpg
<br />
2- install git-crypt
<br />
3- generate you gpg key and add <YOUR_NAME> and <YOUR_EMAIL> when you are prompt for name and email
`gpg --gen-key`
<br />
4- gpg --export -a <YOUR_NAME> > public.key
<br />
5- share the public key with the repo admin to add 
<br />
> Note for repo admin to add someone's key to a repo you must be able to decrypt it (your key on it)
> admin follow the link to add user key.
https://github.com/cdmbase/knowledge-base/wiki/Encrypting-secret-files-and-use-in-jenkins#adding-user-key-to-a-repo

6- Start decrypting by running the git-crypt command in the repo
```
$ git clone <REPO>
$ cd <REPO>
$ git-crypt unlock
$ cat <ANY_SECRET_FILE>
```

