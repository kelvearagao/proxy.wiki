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


## Links recomendados
    http://www.hardware.com.br/livros/linux-redes/compartilhando.html







