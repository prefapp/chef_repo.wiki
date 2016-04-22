MONTANDO UN ENTORNO DE DESARROLLO DE CHEF CON DOCKER
-----------------------------------------------------
Con este tutorial non fai falta ruby nin chef instalado no anfitrion, xa que vamos a usar 
un container ca imaxen 4eixos/cookbooks_dev, dende onde lanzar test-kitchen co driver de docker, 
o cal vai a crear novos containers para facer as probas a traves do docker do anfitrion

0) Se necesita ter docker instalado na maquina de desenrolo escoitando no interfaz do bridge de docker

```
# /etc/default/docker

DOCKER_OPTS="-H tcp://172.17.0.1:4243 -H unix:///var/run/docker.sock"
```

1) Clonamos o repositorio de cookbooks nun directorio da máquina de traballo:
p.ex /home/alambike/chef_repo

```sh
> git clone git://github.com/prefapp/chef_repo.git /home/alambike/chef_repo
```

2) Crear un ficheiro generico de configuracion para chef, p. exemplo en "/home/alambike/solo.rb"
```
cookbook_path               ["/home/chef_repo/vendor_cookbooks","/home/chef_repo/cookbooks"]  
ssl_verify_mode             :verify_peer

```

2) Crear un docker ca imaxen **4eixos/cookbook_dev**, co directorio donde están os repos dos cookbooks atachado ao container en "/home/chef_repo", 
e cunha variable de entorno ca ruta ao directorio de cookbooks no anfitrion (LOCAL_COOKBOOKS_PATH)

```sh
docker run­-ti -v /home/alambike/chef_repo/:/home/chef_repo \ 
-v /var/run/docker:/var/run/docker \
-v /home/alambike/solo.rb:/etc/chef/solo.rb
-e LOCAL_COOKBOOKS_PATH=/home/alambike/chef_repo \ 
4eixos/cookbooks_dev bash
```
Ahora xa estaría o entorno montado e xa se poderían probar cookbooks con chef-solo e un node.json, 
Pero  probar a man que todo funcionara ben, non e nada cómodo.

TEST-KITCHEN
============
Con kitchen queda todo configurado dentro de cada cookbook, e ademáis xa te orienta para usar boas prácticas, preparar tests, ten un container novo de cada vez ...

3) Para usar kitchen, entrar dentro do directorio dun determinado cookbook que se queira probar (se non existe se crearía o directorio), e editar (ou crear) o ficheiro .kitchen.yml

O fundamental para que chute neste entorno, con driver de docker, serían estos parámetros

```yaml
---
driver:
  name: docker
  use_sudo: false
  disable_upstart: false
  remove_images: true
  socket: <%= ENV['DOCKER_HOST'] || 'tcp://172.17.0.1:4243' %>

provisioner:
  name: chef_solo
  solo_rb: {
    "ssl_verify_mode": "verify_peer",
    "cookbook_path": ["/home/chef_repo/vendor_cookbooks", "/home/chef_repo/cookbooks/"],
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
        <%= ENV['LOCAL_COOKBOOKS_PATH'] %>:/home/chef_repo:ro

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

```

E lanzar o test-kitchen:

```sh
docker run­-ti --rm \
-v /home/alambike/chef_repo/:/home/chef_repo \ 
-v /var/run/docker.sock:/var/run/docker.sock \
-v ${PWD}:/home/kitchen \
-e LOCAL_COOKBOOKS_PATH=/home/alambike/chef_repo \
-e DOCKER_HOST=tcp://172.17.0.1:4243 \
4eixos/cookbooks_dev bash -c 'cd /home/kitchen && kitchen converge'
```
Ahora xa estaría o entorno montado e xa se poderían probar cookbooks con chef-solo e un node.json, 

SINTAXIS
--------
A paxina de documentacion de test­kitchen é  http://kitchen.ci/

- Probar a syntasis do .kitchen.yml e ver todas as instancias que hai configuradas e en que estado están:

```sh
kitchen list

Instance Driver Provisioner Last Action

default­prefapp Docker ChefSolo <Not Created>
```

- Probar a convergencia (crea un container e executen as recetas definidas no runlist da suite)

```sh
kitchen converge <instance>
```

(se non se pasa suite usa a primeira instancia que exista)

- Para borrar un container, por exemplo para volver a executar a converxencia dende 0

```sh
kitchen destroy <instance>
```

- Para loguearse dentro de un container creado, por ssh

```sh
kitchen login <instance>
user:kitchen, pass:kitchen
```

- Pasar os test ( definidos na carpeta do cookbook test/integration/<nome da suite>/serverspec)
```
kitchen verify <instance>
```

SERVERSPEC
--------

Para facer os test, estamos usando esto:
http://serverspec.org/
