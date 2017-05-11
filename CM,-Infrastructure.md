# Process
* Badoo https://habrahabr.ru/company/badoo/blog/317700/
* Баланс автотестов https://habrahabr.ru/company/badoo/blog/313878/

# Gitlab 
* Gitlab https://about.gitlab.com/products/

# Graphite
* http://taint.org/2014/01/16/145944a.html

# Ansible
* docs http://docs.ansible.com/ansible/playbooks.html

# Ubuntu
* Install jdk8 from Oracle 

https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04

* hdd performance 
```
sudo hdparm -Tt /dev/sda1
```
* open port
```
nc -l 10080
```
* show file systems
```
df -T
```
* show log   
```
tail -f debug.log
```
* broken ascii art via putty

http://superuser.com/questions/735269/why-does-yast-now-show-lines-as-lqqqqqqqqqqqqqqq

* port forwarding
```
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to 1080
sudo iptables-save
```
* ssh port forwaring
http://unix.stackexchange.com/questions/115897/whats-ssh-port-forwarding-and-whats-the-difference-between-ssh-local-and-remot

* top-like commands
```
sudo apt-get install iptraf
sudo apt-get install iftop
sudo apt-get install iotop
```

* change lang http://askubuntu.com/questions/133318/how-do-i-change-the-language-via-a-terminal
* pub key auth 
  * http://askubuntu.com/questions/306798/trying-to-do-ssh-authentication-with-key-files-server-refused-our-key
  * https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2
  * http://superuser.com/questions/211174/how-can-i-save-my-passphrase-for-an-ssh-server-in-putty
```
cat ~/.ssh/id_rsa.pub | ssh user@123.45.56.78 "mkdir -p ~/.ssh && cat >>  ~/.ssh/authorized_keys"
```
id_rsa.pub example:
```
ssh-rsa AAAA....6w== user name
```
* ~/.ssh/config http://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/
* Linux videos https://www.youtube.com/user/itsemaev/videos
* Linux stack tuning https://strizhechenko.github.io/2017/04/13/linux-network-stack-remarks.html#%D0%9A%D0%B0%D0%BA-%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%82%D1%8C-%D0%B8-%D1%82%D1%8E%D0%BD%D0%B8%D1%82%D1%8C-%D1%81%D0%B5%D1%82%D0%B5%D0%B2%D0%BE%D0%B9-%D1%81%D1%82%D0%B5%D0%BA-%D0%BD%D0%B5-%D0%BE%D1%81%D0%BE%D0%B1%D0%BE-%D0%B2-%D0%BD%D0%B5%D0%B3%D0%BE-%D0%B2%D0%BD%D0%B8%D0%BA%D0%B0%D1%8F

# other
 * graylog2 https://habrahabr.ru/post/282974/ 
 * graylog2 https://habrahabr.ru/post/132116/
 * sentry https://github.com/getsentry/sentry

# Git
* BOOKS
  * Git Guide http://think-like-a-git.net/sections/graphs-and-git.html
  * Pro Git (EN) https://git-scm.com/book/en/v2 (RU) https://git-scm.com/book/ru/v2/
  * Ry Git Book http://rypress.com/tutorials/git/index
  * git cheat sheet (RU) https://medium.com/@ABatickaya/%D1%88%D0%BF%D0%B0%D1%80%D0%B3%D0%B0%D0%BB%D0%BA%D0%B0-%D0%BF%D0%BE-git-55eeea487676#.emdis2exj
  * interactive cheatsheet http://ndpsoftware.com/git-cheatsheet.html
  * git intro (habr) https://habrahabr.ru/post/313890/
  * Visual Git Intro !!! https://marklodato.github.io/visual-git-guide/index-ru.html
  * Merge vs Rebase https://www.atlassian.com/git/tutorials/merging-vs-rebasing/conceptual-overview
* Git GUI clients for windows
  * https://www.sourcetreeapp.com/
  * https://www.gitkraken.com/
  * https://tortoisegit.org/
* Git Installation For Windows
  * install git for windows https://git-for-windows.github.io/
  * install private key (use OPENSSH KEYS ONLY)
    * register public key on the server
    * copy private key to file %HOME%\.ssh\id_rsa
    * open git bash, run to check the key: ssh git@redmine.in -p 56777
  * cache password: edit %git%\etc\bash.bashrc, add these lines
    eval `ssh-agent`
    ssh-add
  * @see 
    http://serverfault.com/questions/194567/how-do-i-tell-git-for-windows-where-to-find-my-private-rsa-key/198614#198614
    http://guides.beanstalkapp.com/version-control/git-on-windows.html
* Pretty Print http://stackoverflow.com/questions/1057564/pretty-git-branch-graphs
* Git Flow explained http://nvie.com/posts/a-successful-git-branching-model/
* GitHubFlow vs GitLabFlow vs GitFlow http://stackoverflow.com/questions/18188492/what-are-the-pros-and-cons-of-git-flow-vs-github-flow/35915110#35915110
* Git Flow is harmful https://habrahabr.ru/company/at_consulting/blog/283326/
* GibHub tricks (RU) https://habrahabr.ru/company/2gis/blog/306166/