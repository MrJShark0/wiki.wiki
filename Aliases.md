```shell
alias h="history"

alias sshhtb="sudo openvpn ~/htb/****.ovpn"

alias stamp='echo $(date +%s)'

alias rec='asciinema rec $(stamp)'

function http () {
  python -m SimpleHTTPServer ${1:-9000}
}
```