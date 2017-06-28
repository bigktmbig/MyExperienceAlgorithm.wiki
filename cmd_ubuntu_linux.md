* list port listen
`netstat -ntlp | grep LISTEN`

* open ports firewall
`sudo ufw allow 6784`
* check connect
`nc -l 6784` or `lsof -i`
* check OS: lsb_release -a

