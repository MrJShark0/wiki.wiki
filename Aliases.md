```shell
$ cat ~/.bash_aliases 
alias h="history"
alias sshhtb=sudo openvpn ~/htb/****.ovpn
```
```shell
alias stamp='echo $(date +%s)'
alias rec='asciinema rec $(stamp)'
function http () {
  python -m SimpleHTTPServer ${1:-9000}
}
```