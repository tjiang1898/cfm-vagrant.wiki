```
# .bashrc

# User specific aliases and functions

alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
alias vi='vim'
alias s-srv1='ssh root@192.168.2.10'
alias s-srv2='ssh root@192.168.2.11'
alias s-srv3='ssh root@192.168.2.12'
alias l-srv1='ssh root@192.168.2.13'
alias l-srv2='ssh root@192.168.2.14'
alias l-srv3='ssh root@192.168.2.15'
alias l-srv4='ssh root@192.168.2.16'

alias attachapi='docker exec -e COLUMNS="`tput cols`" -e LINES="`tput lines`" -ti $(docker ps|grep config_api_1|cut -b 194-) bash'
alias attachdm='docker exec -e COLUMNS="`tput cols`" -e LINES="`tput lines`" -ti $(docker ps|grep devicemgr|cut -b 194-) bash'
alias attachst='docker exec -e COLUMNS="`tput cols`" -e LINES="`tput lines`" -ti $(docker ps|grep schema|cut -b 194-) bash'
alias restartapi='docker restart $(docker ps|grep config_api_1|cut -b 194-)'
alias restartdm='docker restart $(docker ps|grep devicemgr|cut -b 194-)'
alias restartst='docker restart $(docker ps|grep schema|cut -b 194-)'

alias vqfx1='cd /root/cfm-vagrant/cfm-1x1-vqfx-7srv && vagrant ssh vqfx1'
alias vqfx2='cd /root/cfm-vagrant/cfm-1x1-vqfx-7srv && vagrant ssh vqfx2'

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi
```