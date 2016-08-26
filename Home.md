# Instalação do proxy no ubuntu 14.04 server

## Programas a serem instalados
1. Squid3
2. Sarg
3. Webmin
4. isc-dhcp-server

## Instalação do squid3
    apt-get update
    apt-get install squid3
    vim /etc/squid3/squid.conf

Adicionar as seguintes configurações:
    
    # responsável pela autenticação
    auth_param basic program /usr/lib/squid3/basic_ncsa_auth /etc/squid3/passwd      
    auth_param basic children 5 startup=5 idle=1
    auth_param basic realm Squid proxy-caching web server
    auth_param basic credentialsttl 2 hours

    # Only allow cachemgr access from localhost                                     
    http_access allow localhost manager                                              
    http_access deny manager

    acl autenticados proxy_auth REQUIRED

    acl url_blocked_users_ti url_regex -i "/etc/squid3/url_blocked_users_ti.txt"
    acl url_allow_users_co url_regex -i "/etc/squid3/url_blocked_users_co.txt"
    acl users_di proxy_auth "/etc/squid3/users_di.txt"
    acl users_ti proxy_auth "/etc/squid3/users_ti.txt"                               
    acl users_co proxy_auth "/etc/squid3/users_co.txt"
    
    http_access deny url_blocked_users_ti users_ti                                   
    http_access deny !url_allow_users_co users_co
    http_access allow users_co
    http_access allow autenticados                                                   
    http_access allow localhost                                                      
    http_access allow all

## Instalação do Sarg
    apt-get install apache2
    apt-get install sarg
    vim /etc/sarg/sarg.conf

adicionar as seguintes configurações:

     access_log /var/log/squid3/access.log
     output_dir /var/www/html/squid-reports
     resolve_ip yes

## Instalação do Webmin
    echo "deb http://download.webmin.com/download/repository sarge contrib" | sudo tee -a /etc/apt/sources.list
    echo "deb http://webmin.mirror.somersettechsolutions.co.uk/repository sarge contrib" | sudo tee -a /etc/apt/sources.list
    wget http://www.webmin.com/jcameron-key.asc
    sudo apt-key add jcameron-key.asc
    sudo apt-get update
    sudo apt-get install webmin

ou

adiciona em /etc/apt/sources.list:

    deb http://download.webmin.com/download/repository sarge contrib

e executa os seguintes comandos:

    aptitude update
    wget -q http://www.webmin.com/jcameron-key.asc
    apt-key add jcameron-key.asc 
    aptitude install webmin 

## Instalação do isc-dhcp-server
    sudo apt-get install isc-dhcp-server
    vim /etc/dhcp/dhcpd.conf

Realiza as seguintes modificações:

    option domain-name "aeaturismo.com";
    option domain-name-servers 8.8.4.4, 8.8.8.8.8;

    authoritative;

    subnet 192.168.10.0 netmask 255.255.255.0 {
        range 192.168.10.5 192.168.10.50;
        option domain-name-servers 8.8.8.8, 8.8.4.4;
        option domain-name "local.aeaturismo.com";
        option routers 192.168.10.1;
        option broadcast-address 192.168.10.255;
    }

Definir as interfaces wan e lan

    vim /etc/network/interfaces

Adicionar as seguintes modificações:

    auto eth0
    iface eth0 inet dhcp

    auto eth1
    iface eth1 inet static
    address 192.168.10.1
    netmask 255.255.255.0

Selecionar a interface lan

    vim /etc/default/isc-dhcp-server

Adicionar a seguinte modificação

    INTERFACES="eth1"

Configurar a subnet

    vim /etc/dhcp/dhcpd.conf

Adicionar as seguintes modificações

    subnet  192.168.10.0 netmask 255.255.255.0 {

        option routers                  192.168.10.1;
        option subnet-mask              255.255.255.0;
        option broadcast-address        192.168.10.255;
        option domain-name-servers      192.168.10.1, 8.8.8.8;
        #option ntp-servers              10.152.187.1;
        #option netbios-name-servers     10.152.187.1;
        #option netbios-node-type 2;

        #default-lease-time 86400;
        #max-lease-time 86400;

        #host bla3 {
                #hardware ethernet 00:KK:HD:66:55:9B;
                #fixed-address 10.152.187.2;
        #}
    }

## Configurar firewall
    vim /home/firewall

Adiciona as seguintes configurações:

    #!/bin/bash
    echo "Inicializando o servico de firewall"
    INTERNET=p1p1

    #input controla o acesso no firewall
    #output controla o acesso que sai do firewall
    #forward controla o acesso que passa pelo firewall para uma máquina ou rede que nao seja o firewall
    iptables -P INPUT ACCEPT
    iptables -P OUTPUT ACCEPT
    iptables -P FORWARD ACCEPT
    iptables -F
    iptables -t nat -F

    echo 1 > /proc/sys/net/ipv4/ip_forward

    #bloqueia portas
    iptables -A FORWARD -p -tcp --dport 80 -j REJECT
    iptables -A FORWARD -p -tcp --dport 8080 -j REJECT
    iptables -A FORWARD -p -tcp --dport 443 -j REJECT

    #lendo arquivo /home/allow.txt para liberacao de enderecos de IP especificos
    for AP in $(cat /home/allow.txt); do
    iptables -I FORWARD -p tcp -s $AP --dport 80 -j ACCEPT
    iptables -I FORWARD -p tcp -s $AP --dport 8080 -j ACCEPT
    iptables -I FORWARD -p tcp -s $AP --dport 443 -j ACCEPT
    done

    #compartilha conexao
    iptables -d nat -A POSTROUNTING -o $INTERNET -j MASQUERADE
    
   
## Links recomendados
    http://www.hardware.com.br/livros/linux-redes/compartilhando.html
    http://www.vivaolinux.com.br/dica/Proxy-Autenticado-Atualizacao-automatica-do-Microsoft-Security-Essentials-e-Windows-Update
    http://wiki.squid-cache.org/SquidFaq/WindowsUpdate
    http://www.vivaolinux.com.br/artigo/Como-configurar-um-IPTABLES-simples-e-seguro-no-Slackware
    http://www.vivaolinux.com.br/artigo/Squid-+-Iptables-Combinacao-Infalivel?pagina=3
    http://www.hardware.com.br/comunidade/atualizacoes-configurando/1125246/







