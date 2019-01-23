# Instalação do Braço Schunk 

## Pacotes complementares 

Primeiramente é necessário instalar alguns pacotes adicionais ao ROS:

```sh
$ sudo apt-get install -y git ros-kinetic-libntcan ros-kinetic-libpcan ros-kinetic-controller-manager ros-kinetic-controller-manager-msgs ros-kinetic-joint-limits-interface ros-kinetic-cob-srvs ros-kinetic-cob-control-mode-adapter ros-kinetic-cob-dashboard ros-kinetic-cob-command-gui libmuparser-dev python-rosinstall python-wstool
```
Verificar atualizações do rosdep:

```sh
$ rosdep update
```
## Pacotes do braço:

Clonar os seguintes pacotes ao source do workspace:

```sh 
$ git clone https://github.com/ipa320/schunk_robots.git -b indigo_dev
$ git clone --single-branch -b kinetic https://github.com/ros-industrial/ros_canopen
```

## Moveit
Instalar o pacote do Moveit:

```sh 
$ sudo apt install ros-kinetic-moveit
```
Em seguida, adicionar o seguinte pacote a source do workspace:
```sh 
$ git clone https://github.com/ammarnajjar/lwa4p_moveit_config.git
```
Instalar as dependências dos pacotes utilizados:

```sh 
$ rosdep install --from-paths src --ignore-src --rosdistro kinetic -y
$ catkin_make
```
## Interface CAN
Instalação dos drivers necessários caso usar peak can: [ITV PCAN Driver installation](https://github.com/ITVRoC/espeleorobo-raspberry/wiki/PCAN-driver-installation)

Para esd_usb2:
```sh
sudo vim /etc/modules

	# /etc/modules: kernel modules to load at boot time.
	#
	# This file contains the names of kernel modules that should be loaded
	# at boot time, one per line. Lines beginning with "#" are ignored.
	esd_usb2
```
Configurações necessárias do CAN/USB: 
** OBS: ** As configurações devem ser realizadas antes de inicializar os pacotes

```sh 
$ sudo ip link set dev can0 down
$ sudo ip link set can0 type can bitrate 500000
$ sudo ip link set dev can0 up
$ sudo ifconfig can0 txqueuelen 20
```
Os Pacotes usam a porta can0 como padrão.

## Inicializando os braço Schunk
 
Primeiro launch a ser utilizado, para o controle do braço

```sh
roslaunch schunk_lwa4p robot.launch
```
Iniciar o serviço de inicialização do braço:

```sh
rosservice call /arm/driver/init
```
A seguinte mensagem deve ser mostrada:


```sh
success: True 
message: ''
```
### Pacote para movimentar o braço:

```sh
roslaunch lwa4p_movit_config demo.launch
```

*OBS:* Caso a simulação do braço esteja em uma posição diferente da posição verdadeira do braço, basta desmarcar e marcar o tópico MotionPlanning no Rviz 

![Desmarcar e marcar a caixa do MotionPlannig](https://user-images.githubusercontent.com/44469467/51552291-69f28400-1e57-11e9-882d-27ff0cec0e41.jpeg) 

# Calibração do Braço Schunk 


Caso seja necessário a calibração ou o teste do braço Schunk, é possível realizá-la através do executável LWA_Tool, disponível na pasta CANopenToolsExt-1.0.2.8, no [github do Seekur.](https://github.com/ITVRoC/SeekurJr)

Outra ferramenta que pode ser utilizada é COT_ReferenceTool.exe, que serve para alterar a referência de cada junta. Para isto, basta realizar os passos descritos na tela do programa. Além disso, existem outros executáveis na pasta que auxiliam na manutenção e observação dos parâmetros do braço.