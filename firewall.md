```bash
#!/bin/bash

echo "Inicializando o servico de firewall"

INTERNET=p1p1

# input controla o acesso no firewall
# output controla o acesso que sai do firewall
# forward controla o acesso que passa pelo firewall para uma maquina ou rede que nao seja o firewall
iptables -P INPUT ACCEPT
iptables -P OUTPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -F
iptables -t nat -F

echo 1 > /proc/sys/net/ipv4/ip_forward

#iptables -A FORWARD -p tcp --dport 80 -j REJECT
#iptables -A FORWARD -p tcp --dport 8080 -j REJECT
#iptables -A FORWARD -p tcp --dport 443 -j REJECT

#Lendo arquivo /home/allow.txt para libercao de enderecos de IP especificos
for AP in $(cat /home/allow.txt); do

iptables -I FORWARD -p tcp -s $AP --dport 80 -j ACCEPT
iptables -I FORWARD -p tcp -s $AP --dport 8080 -j ACCEPT
iptables -I FORWARD -p tcp -s $AP --dport 443 -j ACCEPT

done

iptables -t nat -A POSTROUTING -o $INTERNET -j MASQUERADE
```