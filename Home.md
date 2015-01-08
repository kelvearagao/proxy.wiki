# Instalação do proxy no ubuntu 14.04 server

## Programas a serem instalados
1. Squid3
2. Sarg
3. Webmin
4. isc-dhcp-server

## Instalação do squid3
    apt-get update
    apt-get install squid3

## Instalação do Sarg
    apt-get install apache2
    apt-get install sarg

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

## Definir as interfaces wan e lan
    vim /etc/network/interfaces

## Adicionar as seguintes modificações:
    auto eth0
    iface eth0 inet dhcp

    auto eth1
    iface eth1 inet static
    address 192.168.10.1
    netmask 255.255.255.0

## Selecionar a interface lanudo
    vim /etc/default/isc-dhcp-server

Adicionar a seguinte modificação

    INTERFACES="eth1"

## Configurar a subnet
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

## configurar firewall
    vim /home/firewall

Adiciona as seguintes configurações:
#!/bin/bash 
################### # DECLARANDO VARIÁVEIS # ################### 
# Interface de rede que recebe a internet 
IFACE_WEB="eth0" 

# Interface de rede ligada a rede interna 
IFACE_LAN="eth1" 
# Rede interna 
REDE_INTERNA="10.0.0.0/24" 

# Esta função limpa todas as regras e libera todos os acessos, 
# caso necessite de redirecionamentos (NAT) 
# Favor incluir as linhas referentes a nat, que não está incluso neste exemplo 
# Cria a função 
function stop() { 
# Limpa todas as regras 
iptables -F 
iptables -t nat -F 
iptables -t mangle -F 
# Coloca as políticas padrões como ACCEPT, liberando todo e qualquer acesso 
iptables -A INPUT -P ACCEPT 
iptables -A OUTPUT -P ACCEPT 
iptables -A FORWARD -P ACCEPT 
# Habilita o roteamento no kernel # 
echo 1 > /proc/sys/net/ipv4/ip_forward 
# Compartilha a internet iptables -t nat -A POSTROUTING -o $IFACE_WEB -j MASQUERADE 
# Fecha a função 
} 

# FUNÇÃO START # 
# Esta função tem por finalidade setar as regras a fim de realizar as liberações, 
# pois trabalharemos com # # as políticas do iptables como DROP # 
# Cria a função function start () { 
# Limpa as regras criadas anteriormente # 
# Limpa a tabela filter 
iptables -F 
# Limpa a tabela nat 
iptables -t nat -F 
# Limpa a tabela mangle 
iptables -t mangle -F 
# Coloca as políticas padrões como DROP, ou seja nenhum acesso foi liberado # 
iptables -P INPUT DROP 
iptables -P OUTPUT DROP 
iptables -P FORWARD DROP 
# Carrega módulos # 
# Em alguns casos esses módulos serão úteis, realize uma pesquisa sobre cada um # 
/sbin/modprobe ip_tables 
/sbin/modprobe iptable_filter 
/sbin/modprobe ip_conntrack 
/sbin/modprobe ip_conntrack_ftp 
/sbin/modprobe nf_conntrack_ipv4 
/sbin/modprobe ip_nat_ftp 
/sbin/modprobe ipt_MASQUERADE 
/sbin/modprobe iptable_mangle 
/sbin/modprobe iptable_nat 
/sbin/modprobe nf_nat 
/sbin/modprobe nf_conntrack 
/sbin/modprobe x_tables 
/sbin/modprobe nf_nat_pptp 
# Habilita o roteamento no kernel # 
echo 1 > /proc/sys/net/ipv4/ip_forward 
# Compartilha a internet 
iptables -t nat -A POSTROUTING -o $IFACE_WEB -j MASQUERADE 
############# # REGRAS DE NAT # ############# 
# Acesso remoto via RDP para um host RWindows 
iptables -t nat -A PREROUTING -i $IFACE_WEB -p tcp --dport 3389 -j REDIRECT --to 10.0.0.2:3389 ############### # REGRAS DE INPUT # ############### 
# Libera o squid a partir da rede interna 
iptables -A INPUT -p tcp --dport 3128 -s $LAN -j ACCEPT 
# Libera SSH Apenas para a rede interna 
iptables -A INPUT -p tcp --dport 22 -s $LAN -j ACCEPT 
################ # REGRAS DE OUTPUT # ################ 
# Libera as portas 80 e 443 apenas para localhost 
iptables -A OUTPUT -p tcp -m multiport --dports 80,443 -j ACCEPT 
# Libera DNS apenas para localhost 
iptables -A OUTPUT -p tcp --dport 53 -j ACCEPT 
iptables -A OUTPUT -p udp --dport 53 -j ACCEPT 
# Libera FTP para localhost (muito útil para o apt-get, yum, etc) 
iptables -A OUTPUT -p tcp -m multiport --dports 20,21 -j ACCEPT 
iptables -A OUTPUT -p udp -m multiport --dports 20,21 -j ACCEPT 
################# # REGRAS DE FORWARD # ################# 
# Libera o acesso a clientes de email, pop e smtp 
iptables -A FORWARD -p tcp -m multiport --dports 25,110 -j ACCEPT 
# Fecha a função } 
# FIM DA FUNÇÃO START # 
############################ # CRIANDO OS PARÂMETROS DO SCRIPT # ############################ 
#Aqui serão definidos os parâmetros: 
# start = Ativa todas as regras, realizando os bloqueios e liberações 
# stop = Limpa todoas as regras, "libera geral" ;-) 
#restart = Carrega novas regras inseridas posteriormente 

case $1 
in start) start ;; 
stop) stop ;; 
restart) 
stop start ;; *) 

echo "Erro, utilize os seguintes parâmetros: start | stop | restart" exit 0 ;; esac 
# FIM DO SCRIPT DE FIREWALL #

    
   
## Links recomendados
    http://www.hardware.com.br/livros/linux-redes/compartilhando.html
    http://www.vivaolinux.com.br/dica/Proxy-Autenticado-Atualizacao-automatica-do-Microsoft-Security-Essentials-e-Windows-Update
    http://wiki.squid-cache.org/SquidFaq/WindowsUpdate
    http://www.vivaolinux.com.br/artigo/Como-configurar-um-IPTABLES-simples-e-seguro-no-Slackware
    http://www.vivaolinux.com.br/artigo/Squid-+-Iptables-Combinacao-Infalivel?pagina=3







