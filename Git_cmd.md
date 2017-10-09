LINUX:
* check exist ssh key: ls -al ~/.ssh, cat ~/.ssh/id_rsa.pub or cat ~/.ssh/id_dsa.pub
* Create new ssh key: ssh-keygen -> enter-> enter ...
`ssh-keyscan -t rsa github.com >> ~/.ssh/known_hosts`
(_`mkdir ~/.ssh`_
_`vim known_hosts - if you already have known_hosts, skip this.`_
_`ssh-keyscan -t rsa github.com >> ~/.ssh/known_hosts`_
_`ssh-keygen -t rsa -C "user.email"`_)

** add .gitignore **
`echo "" > .gitignore` then 
`git add .gitignore` then 
`git commit -m "message" .gitignore`