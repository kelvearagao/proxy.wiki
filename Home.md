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

## Definir as interfaces wan e lan
    vim /etc/network/interfaces

## Adicionar as seguintes modificações:
    auto eth0
    iface eth0 inet dhcp

    auto eth1
    iface eth1 inet static
    address 192.168.10.1
    netmask 255.255.255.0

## Selecionar a interface lan
    vim /etc/default/isc-dhcp-server
Adicionar a seguinte modificação
    INTERFACES="eth1"

## Configurar

    
   
## Links recomendados
    http://www.hardware.com.br/livros/linux-redes/compartilhando.html
    http://www.vivaolinux.com.br/dica/Proxy-Autenticado-Atualizacao-automatica-do-Microsoft-Security-Essentials-e-Windows-Update
    http://wiki.squid-cache.org/SquidFaq/WindowsUpdate








