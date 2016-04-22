MONTANDO UN ENTORNO DE DESARROLLO DE CHEF CON DOCKER
====================================================
Con este tutorial non fai falta ruby nin chef instalado no anfitrion, xa que vamos a usar un container ca imaxen 4eixos/cookbooks_dev, 
dende onde lanzar test-kitchen co driver de docker, o cal vai a crear novos containers para facer as probas a traves do docker do anfitrion

0) Se necesita ter docker instalado no pc e configuralo para que escoite nun socket tcp.

por exemplo:

```
# /etc/default/docker

DOCKER_OPTS="-H 0.0.0.0:4243 -H unix:///var/run/docker.sock"
```

1) Clonar o repositorio de cookbooks nun directorio da máquina de traballo:
p.ex /home/juan/cookbooks

```
> git clone --recursive git://github.com/prefapp/cookbooks.git /home/juan/cookbooks

> cd /home/juan/cookbooks

> git submodule foreach -q --recursive 'branch="$(git config -f $toplevel/.gitmodules submodule.$name.branch)"; git checkout $branch'

```

1b) Si xa está clonado se poden actualizar os cookbooks cos últimos cambios con 
```
> git submodule update --remote
```

2) Crear un docker ca imaxen 4eixos/cookbooks_dev, co directorio donde están os repos dos cookbooks atachado ao container en "/home/cookbooks", 
e cunha variable de entorno ca ruta ao directorio de cookbooks no anfitrion (LOCAL_COOKBOOKS_PATH)

```
docker run ­ti ­v /home/juan/cookbooks/:/home/cookbooks \ 
-e LOCAL_COOKBOOKS_PATH=/home/juan/cookbooks \ 
-e DOCKER_HOST=tcp://172.17.0.1:4243 \ 
4eixos/cookbooks_dev /bin/bash
```
Ahora xa estaría o entorno montado e xa se poderían probar cookbooks con chef-solo e un node.json, 
pero sería necesario configurar o /etc/chef/solo.rb  (crear a carpeta) para poñer ben
as rutas dos cookbooks, e demais, e probar a man que todo funcionara ben, o cal é un lio.

TEST-KITCHEN
============
Con kitchen queda todo configurado dentro de cada cookbook, e ademáis xa te orienta para usar boas prácticas, preparar tests, 
ten un container novo de cada vez ...

3) Para usar kitchen, entrar dentro do directorio dun determinado cookbook que se queira probar (se non existe se crearía o directorio), 
e editar (ou crear) o ficheiro .kitchen.yml

O fundamental para que chute neste entorno, con driver de docker, serían estos parámetros

```
---
driver:
  name: docker
  use_sudo: false
  disable_upstart: false
  remove_images: true
  socket: <%= ENV['DOCKER_HOST'] || 'tcp://172.17.42.1:4243' %> # ip do gateway de docker e porto donde esta o demonio escoitando

provisioner:
  name: chef_solo
  solo_rb: {
    "ssl_verify_mode": "verify_peer",
    "recipe_url": "https://s3­eu­west­1.amazonaws.com/riyic/cookbooks.tar.gz",
    "cookbook_path": ["/var/chef/cookbooks", "/home/cookbooks/"],
    "log_level": "debug",
}

platforms:
  - name: prefapp
    driver:
      image: 4eixos/base:latest
      platform: ubuntu
      require_chef_omnibus: false
      use_cache: false
      remove_images: false
      volume:
        <%= ENV['LOCAL_COOKBOOKS_PATH'] %>:/home/cookbooks:ro

suites:
  - name: default
    run_list: [
      "recipe[riyic::default]",
      <LISTA DE RECETAS A PROBAR>
      "recipe[riyic::test_helper]"
]

    attributes: {
        JSON DE ATRIBUTOS PARA PROBAR AS RECETAS
    }


SINTAXIS
--------
A paxina de documentacion de test­kitchen é  http://kitchen.ci/

- Probar a syntasis do .kitchen.yml e ver todas as instancias que hai configuradas e en que estado están:

kitchen list

```
Instance Driver Provisioner Last Action

default­prefapp Docker ChefSolo <Not Created>
```

- Probar a convergencia (crea un container e executen as recetas definidas no runlist da suite)

kitchen converge <instance>

(se non se pasa suite usa a primeira instancia que exista)

- Para borrar un container, por exemplo para volver a executar a converxencia dende 0

kitchen destroy <instance>

- Para loguearse dentro de un container creado, por ssh

kitchen login <instance>

user:kitchen, pass:kitchen

- Pasar os test ( definidos na carpeta do cookbook test/integration/<nome da suite>/serverspec)

kitchen verify <instance>

SERVERSPEC
==========
Para facer os test, estamos usando esto:
http://serverspec.org/
