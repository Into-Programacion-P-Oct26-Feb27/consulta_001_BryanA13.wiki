# Consulta 01 - Entornos de virtualización y Docker
## Nombre: Bryan Andrés Armijos Guamán

### ¿Qué es la virtualización en informática?

La vitalización permite crear varios escenarios de simulación a partir de una sola maquina física, también llamados "computadores virtuales". Utiliza una capa de software denominada "hipervisor" para poder crear versiones virtuales de recursos reales como la memoria, los servidores, almacenamiento y redes.
Hay una maquina general la cual es el anfitrión, y cada a partir de una sola maquina física, maquina seria su invitado que corre dentro de este anfitrión con su propio sistema operativo, además de ello el hipervisor es el programa cuya participación es es repartir los recursos del anfitrión entre las demas maquinas de las cuales de clasifican dos tipos:

* tipo 1: se ejecuta directamente sobre el hardware.
* tipo 2: ejecuta sobre un sistema operativo normal.

<img width="660" height="464" alt="image" src="https://github.com/user-attachments/assets/876f855c-0ef2-47ec-8244-a37947fe0836" />

### ¿Qué es Docker y para qué sirve?

Docker es una plataforma de código abierto la cual sirve para crear, distribuir y ejecutar aplicaciones dentro de contenedores. Los cual permite empaquetar una aplicación con todo lo que esta necesita para que se ejecute de igual forma en cualquier entorno. 
Docker evite que el programa que funcione en un solo operador "desarrollador" no funcione en otros, porque con Docker la aplicación viaja con todo incluido.
A partir de un Docker file se puede construir imágenes con el ejecutando uno o mas contenedores, sirve también para que el trabajo sea portable, reproducible y fácil de desplegar y para aprovechar mejor los recursos del equipo.

<img width="648" height="308" alt="image" src="https://github.com/user-attachments/assets/b4ca3744-3c1a-407b-8894-74158310bdc5" />
<img width="738" height="360" alt="image" src="https://github.com/user-attachments/assets/11eef3e5-d636-43e8-9aea-9b6dd429a28f" />

### ¿Qué es un contenedor en Docker?

Es un entorno aislado y ligero donde se ejecuta una aplicación junto con sus librerías y dependencias. Es la "instancia en funcionamiento" de una imagen, donde la imagen es como la receta y el contenedor seria el plato ya finalizado.
Por dentro los contenedores funcionan sin emular el hardware. Comparten el núcleo del sistema operativo del anfitrión, es así como una sola instancia del sistema puede ejecutar varios contenedores aislados, es por ello que son mas livianos que una maquina virtual.
Al tener los contenedores que compartir un mismo sistema operativo, una vulnerabilidad puede afectar a todos los contenedores.

<img width="1400" height="728" alt="image" src="https://github.com/user-attachments/assets/f80582c4-b9be-4527-b0e2-41d64813ffce" />

### ¿En qué situaciones se utiliza Docker?

* Se utiliza en el desarrollo de software en donde todo el equipo trabaja con el mismo entorno, sin la necesidad de configurar e instalar todo a man.
* También es usado en la integración y despliegue continuo, donde Docker es la base de los pipelines modernos y herramientas como Jenkins, GitHub Actions o GitLab CI que usan contenedores para que cada ejecución sea reproducible y aislada.
* Sirve para la computación en la nube ya que los proveedores permiten desplegar aplicaciones en contenedores. Algunos servicios de infraestructura en la nube ofrecen aplicaciones basadas en contenedores Docker sobre maquinas virtuales.  

<img width="590" height="417" alt="image" src="https://github.com/user-attachments/assets/ecbc2200-a948-47c8-a556-eb5b0b5161e9" />

## Referencias

Albistur Urrutia, C. A. (s. f.). Servidor de máquinas virtuales didácticas [Proyecto de título, Universidad Católica de la Santísima Concepción]. Repositorio de tesis UCSC. https://tesis.ucsc.cl/bitstreams/8ca754e7-76c3-4fcf-832c-374895aba665/download

Arsys. (s. f.). ¿Qué es Docker y qué ventajas tiene trabajar con sus contenedores? https://www.arsys.es/blog/soluciones/docker-ventajas-contenedores

Fernández Ameijeiras, J. Á. (2017). Orquestación de aplicaciones corporativas mediante virtualización de contenedores usando Docker [Trabajo final, Universitat Oberta de Catalunya]. O2, repositorio institucional de la UOC. http://hdl.handle.net/10609/60465

KeepCoding. (s. f.). Qué es Docker: guía completa para entender los contenedores. https://keepcoding.io/blog/docker/

Red Hat. (s. f.). ¿Qué es la virtualización? https://www.redhat.com/es/topics/virtualization/what-is-virtualization

TechTarget. (s. f.). Virtualización basada en contenedores (virtualización a nivel de sistema operativo). Computer Weekly. https://www.computerweekly.com/es/definicion/Virtualizacion-basada-en-contenedores-virtualizacion-a-nivel-de-sistema-operativo