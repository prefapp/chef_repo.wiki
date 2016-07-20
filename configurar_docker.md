PREPARAR DOCKER PARA KITCHEN-DOCKER
-----------------------------------------------------
Para que kitchen-docker poida usar o host donde estamos desarrollando, necesitamos configurar
o demonio de docker cunha serie de parámetros.

- Básicamente necesitamos docker instalado na maquina de desenrolo e escoitando nunha ip interna que teñan acceso todos os container creado.
Por exemplo, a IP do bridge que crea docker!

- Para evitar problemas cas novas versións de docker (runC) previamente debemos evitar que o demonio de docker cree o bridge (docker0)
e facelo nos manualmente:

 ```
 #/etc/network/interfaces
auto mydocker0
iface mydocker0 inet static
    address 172.17.0.1
    netmask 255.255.0.0
    bridge_ports none

 ```

 - Ahora simplemente falta configurar o demonio de docker para que tire contra ese bridge, e escoite na interfaz local
 ```
 # /etc/default/docker

 DOCKER_OPTS="-H tcp://172.17.0.1:4243 -H unix:///var/run/docker.sock -b mydocker0"
 ```
