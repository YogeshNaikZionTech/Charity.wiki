# Git Setup

## 1. Git installation

### Windows
* The best option is to use github windows client from <a href="https://help.github.com/articles/getting-started-with-github-for-windows" target="_blank">here</a>
* The next best option is to install TortoiseGit from <a href="http://code.google.com/p/tortoisegit" target="_blank">here</a>
* Optionally, you can also install git command line tools from <a href="http://git-scm.com/downloads" target="_blank">here</a>

### Linux
* Git should be installed on the machine usually, check git by issuing the command **git --version** and if its not installed, follow the below steps

#### Pre-requite 
* yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel
* OR
* apt-get install libcurl4-gnutls-dev libexpat1-dev gettext \libz-dev libssl-dev

#### Install git after above pre-requisite
* Install git issuing command **sudo yum install git-core**
* OR
* Install git issuing command **sudo apt-get install git-core**
* To verify, open terminal and issue command **git --version**

## 2. Git config
* Initial git global configuration setup by issuing the commands on a terminal
* **git config --global user.name "user name"**, same as the one used to create github account.
* **git config --global user.email sagark@ziontech.com**, replace with you own email used during create github account

## 3. Github SSH keys

#### Linux
* Follow the instructions as defined <a href="https://help.github.com/articles/generating-ssh-keys" target="_blank">here</a>. But do not set the password.

#### Windows
* Windows can use https github URI to work with github
* Checkout some articles on github <a href="https://help.github.com/categories/58/articles" target="_blank">here</a>
* If you still want to use SSH
* Follow the instructions as defined <a href="https://help.github.com/articles/generating-ssh-keys" target="_blank">here</a>
* OR
* Install **Putty**, select the windows installer <a href="http://www.putty.org" target="_blank">here</a>
* Generate SSH key using the **Putty Gen**, Run the program from Start --> Putty --> Run PuttyGen
* Add your SSH public key to your github profile page <a href="https://github.com/settings/profile" target="_blank">here</a> as described above Mac/Linux
* Start Pagent whenever doing git work, Run the program from Start --> Putty --> Run Pagent
* Add the generated public key to Pagent, this allows Git/TortoiseGit on windows to authenticate with github

## 4. Github help
* Github provides lot of help <a href="https://help.github.com/" target="_blank">here</a>

## 5. Git references
* Git <a href="http://git-scm.com/documentation" target="_blank">reference</a>