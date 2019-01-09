# Conexão com o SeekurJr
Primeiro é preciso definir a rota atravéz do ip do Seekur com o comando:
```sh
    $  sudo ip route add 10.0.125.0/24 via 10.0.126.1
```
### Comunicação 
Logo após é necessário fazer o login no servidor:
```sh
   $   ssh seekurjr@10.0.125.32
        password: seekurjr
```
# Pacotes
Para trabalhar com o SEEKUR JR dentro do sistema ROS, foi necessário buscar pacotes  com drivers que oferecessem controle sobre a plataforma, o braço Schunk e os demais dispositivos (Cameras Stereo e PTZ, GPS, Laser, Bumpers, IMU).

Os principais pacotes utilizados são:

  * **Rosaria/Ros-ARNL**: pacotes que fazem interface com o sistema Aria para comunicar com o SEEKUR JR.
  * **p2os**: driver para acionamento dos motores da plataforma móvel através de comandos de velocidade. Disponibiliza interface para teleoperação através de teclado ou joystick.
  * **schunk robotics**: driver e controlador do braço Schunk. O controlador atua no espaço das juntas utilizando interpolação pelo método spline. 
  * **MoveIt!**: planeja trajetória com desvio de obstáculos e envia para o controlador do braço Schunk. Fornece interface gráfica e uma variedade de algorítimos de planejamento de trajetória com desvio de obstáculos. 
  * **LMS1xx**: lê os valores de ângulo e distância fornecidos pelo laser.
  * **gscam**: exibi as imagens adquiridas pela câmera PTZ.
  * **mobile_ranger**: driver da câmera stereo que utiliza a biblioteca OpenCV para exibir imagens com disparidade e calcular a profundidade dos pontos selecionados. Além disso, foi incorporado nesse pacote um algorítimo de detecção de círculos e elipses.
  * **seekurjr_description**: descreve o Seekur Jr no formato URDF (Unified Robot Description Format) 
  * **GMapping**: utiliza o método SLAM (Simultaneous Localization and Mapping) para mapear o ambiente e localizar o Seekur Jr no mapa. 
  * **move_base**: planeja e controla trajetórias para navegação autônoma com desvio de obstáculos. 


O espaço de trabalho do ROS (catkin_ws/src) está dividido em pastas de acordo com as funcionalidades dos pacotes : Navegação/Mapeamento, Braço_Schunk, Moveit, URDF, Camera_stereo, Camera PTZ, GPS e ROSARIA/ROSARNL.

Os pacotes podem ser executados de maneira direta utilizando o comando:
   rosrun nome_do_pacote nome_do_no
ou através de arquivos launch 
   roslaunch nome_do_pacote nome_do_arquivo_launch.launch	

**OBS** Devido ao site do mobile robots estar fora do ar, é possivel acessa-lo apenas por cache:[Página Principal](http://web.archive.org/web/20180404225814/http://robots.mobilerobots.com:80/wiki/Main_Page) ou 
[Categorias](http://web.archive.org/web/20180323175136/http://robots.mobilerobots.com:80/wiki/Special:Categories)
  
# Como executar os nós dos pacotes

## INTERFACE ARIA (ROSARIA/ROSARNL)

```sh
   $ rosrun rosaria RosAria _port:=/dev/ttyS0
```

**Descrição**: No pacote ROSARIA são criados tópicos que demonstram o status de alguns dispotivios do SEEKUR JR como os bumpers e a bateria.

```sh
   $ rosrun rosarnl rosarnl_node
```

**Descrição**: No pacote ROS-ARNL são criados tópicos que auxiliam no mapeamento e navegação do SEEKUR JR através de valores de odometria e leitura do laser. Para mais informações:[ Manual Aria](http://web.archive.org/web/20181126180001/robots.mobilerobots.com/docs/api/ARIA/2.9.1/docs/index.html)

**OBS**: Os pacotes de  interface com o sistema ARIA (rosaria/rosarnl) utilizam a porta serial ttyS0. Esta porta também é utilizada pelo pacote P2OS_Driver. Portanto, por questões de compatiblidade os pacotes do sistema ARIA não são muito utilizados.

## LASER SICK (LMS1XX)

```sh
   $ rosrun lms1xx LMS1xx_node _host:=192.168.0.1
```
**Descrição**: Este nó é o driver de comunicação com o laser que cria o tópico /scan que recebe as medicões feitas pelo laser no formato de mensagem sensor_msgs/LaserScan.

## MAPEAMENTO E NAVEGAÇÃO (P2OS)

As operações de mapeamento e navegação precisam das transformadas (/tf) entre os componentes da plataforma para funionar. Quando estes pacotes são executados em outra máquina, é necessário que haja uma sincronia de clock entre as mesmas para que as transformadas sejam encontradas no tempo correto. Para isso, pode ser utilizado o servidor NTP. O SEEKUR JR está configurado (/etc/ntp.conf) para ser cliente de servidores NTP. Assim, configurando a outra máquina como servidor (/etc/ntp.conf), pode-se utilizar o comando
```sh
   sudo ntpdate -u "ip_da_outra_maquina"
```
Este comando deve-ser executado no terminal do SEEKUR JR para que ele se sincronize com a outra máquina.

```sh
   $ roslaunch p2os_launch pioneerMasterLaunchFile.launch
```

**Descrição**: Este arquivo launch é composto por diversos arquivos launch. Estes launchs basicamente executam nós que possibilitam a teleoperação do SEEKUR JR e futuro mapeamento do ambiente, como descrito a seguir:
p2os_driver :  comunica com os motores e IMU do SEEKUR JR. Gera a transformada base_link → Odom.
teleop_keyboard: possibilita teleoperação por teclado.
teleop_joy: possibilita teleoperação por joystick.
sicklms: chama o nó de comunicação com o laser descrito anteriormente (LMS1XX).
tf_base_link_to_laser: Gera uma transformada estática entre o base_link e o laser.

```sh
   $ roslaunch p2os_launch gmapping.launch
```

**Descrição**: Este launch executa o nó de mapeamento que utliza a técnica SLAM. O nó recebe os valores de leitura do laser através do tópico /scan e então gera um mapa do ambiente no tópico /map cujo tipo de mensagem é nav_msgs/OccupancyGrid.
Este pacote gera a tranformada map → odom que jutamente com as tranformadas geradas anteriormente (odom → base_link → laser) possibilitam calcular a localização do SEEKUR JR dentro do mapa gerado. A localização do SEEKUR JR é publicada no tópico /pose.

```sh
   $ roslaunch p2os_launch navigation.launch
```

**Descrição**: Este launch é composto por outros arquivos launch. Estes launchs são basicamente  configurações para que o pacote move_base execute tarefas de navegação com desvio de obstáculos. Antes de executar este launch, deve-se executar primeiro o gmapping, pois o navigation precisa de um mapa para funcionar. Quando executado, o navigation gera um mapa de custo local e global. Tanto para visualizar os mapas quanto para indicar o ponto objetivo de trajetória deve ser utilizado o RVIZ (rosrun rviz rviz). No RVIZ o ponto objetivo é indicado através da opcao 2D Nav Goal. Ao escolher o ponto final em que o SEEKUR JR deverá estar, o controlador irá (base_local_planner) gerar uma trajetória global e local. A trajetória global está direcionada para atingir o ponto final escolhido. Já a trajetória local está direcionada para desvio de obstáculos nas regiões próximas ao SEEKUR JR. Ambas as trajetórias também podem ser visualizadas no RVIZ. 

**Obs**: Para verificar em tempo real todas os parametros de navegação configurados no move_base, pode-se utilizar o comando “rosrun rqt_reconfigure rqt_reconfigure”. Através dessa ferramenta é possível verificar mais rapidamente o impacto de cada parâmetro no desempenho do robô.


## BRAÇO MANIPULADOR SCHUNK

Para movimentar o braço SCHUNK deve-se inicialmente checar se as portas de inicialização (8 e 29) do mesmo foram ativadas. Para ativar as portas deve-se utilizar o comando 

```sh
   $ seekurPower -8 reset -29 reset
```

```sh
   $ roslaunch schunk_bringup lwa4p_solo.launch
```

**Descrição**: Este launch executa o driver do braço schunk que se comunica através do protocolo CAN. Juntamente com o driver é criado um servidor de ações do tipo FollowJointTrajectory que serve como interface para se comunicar com o controlador do braço. Ao enviar comandos de posição do braço para o controlador (através do tópico:FollowJointTrajectory/goal) , este utiliza o método spline para interpolar pontos e gerar uma trajetória. O envio de comandos para o controlador do braço pode ser feito através de uma interface que vem junto com o pacote chamada Dashboard ou através do pacote Moveit.

```sh
   $ roslaunch schunk_bringup dashboard_lwa4p.launch
```

**Descrição**: Interface para enviar comandos para o controlador do braço schunk. Uma vez que o driver do braço foi iniciado, deve-se utilizar o comando Init All para inicializar todos os nós do braço (Usualmente a inicialização falha na primeira tentativa. Assim, deve-se reiniciar o driver lwa4p_solo e depois tentar o comando novamente).

**Obs**: Além do acionamento do braço via ROS é possível acioná-lo diretamente através da biblioteca IPA_CANOPEN localizada na pasta do pacote schunk_robots. Na pasta ipa_canopen/ipa_canopen_core/bin existem arquivos executáveis que permitem mover e calibrar os nós do braço. Dentre os parâmetros necessários vale ressaltar que o braço está localizado em /dev/pcan33 e que a comunicação funciona somente com o conversor PeakCan.

## MOVEIT

**Obs**: Para executar o moveit primeiramente é necessário executar o driver/controlador do braço e ativar as juntas do manipulador através do comando init all no dashboard.


 ### Moveit_seekur

O pacote moveit_seekur foi gerado através do assistente do moveit (rosrun moveit_setup_assistant moveit_setup_assistant). Para gerar este pacote no assistente foi carregado o arquivo urdf.xacro do SEEKUR JR equipado com o braço schunk. 

O arquivo URDF(Unified Robot Description Format) construído é baseado nos pacotes de descrição seekurjr_gazebo e schunk_description. Ele descreve os componentes principais do robô e é essencial para que o moveit possa calcular o espaço de trabalho em que pode atuar. 

```sh
   $ roslaunch seekur_jr_moveit demo.launch
```

**Descrição**: Carrega os parametros de controlador, matriz de conflitos e URDF gerados. Executa o pacote moveit e abri uma interface gráfica no RVIZ. Através da interface é possível ajustar a posição inicial e final desejada do braço, planejar a trajetória e executar o movimento planejado. Além disso, é possível inserir objetos no ambiente do manipulador para verificar trajetórias com desvio de obstáculos.



### Moveit_interface_seekur

O moveit_interface deve ser executado após o demo.launch. Este pacote foi criado para enviar requisições ao moveit através de um nó dentro do ROS. O pacote é constituído por 2 nós.

```sh
   $ rosrun moveit_interface_seekur move_group_interface_seekur
```

**Descrição**: Este nó integra a identificação de elipses com a manipulação do braço Schunk. Para isso, ele recebe os valores de posição e profundidade enviados pela camera_stereo (mobile_ranger) e então calcula a posição final do efetuador do braço. Utilizando a posição atual e a posição final calculada uma requisição de planejamento de trajetória é enviada ao moveit.  Caso uma trajetória seja encontrada, ela será executada.

```sh
   $ rosrun moveit_interface_seekur move_group_interface_integrado
```

**Descrição**: Este nó foi criado para integrar o sistema de navegação da plataforma, a identificação de furos e a manipulação do braço schunk. Ao ser executado este nó fica aguardando um sinal do move_base de que a navegação foi concluída com sucesso. Após o sinal positivo da navegação o algorítimo executado é semelhante ao do nó anterior.

## CAMERA PTZ

Antes de executar o nó da PTZ é necessário configurar o v4l2 para o formato NTSC, através do comando: 
```sh 
$ v4l2-ctl -s ntsc
```
Além disso, é necessário checar se a porta 10 do SEEKUR JR está ativada. Para ativar a porta deve-se utilizar o comando: 
```sh
$ seekurPower -10 reset
```
### Launcher para captura de imagens:

```sh
   $ roslaunch gscam camera_raw.launch
```

**Descrição**: publica as imagens da camera PTZ em um tópico do tipo sensor_msgs/Image. As imagens podem ser visualizadas na janela que se abre ao executar o nó ou através do RVIZ.

### Nó para controle da PTZ:

Para controlar a camera PTZ pelo ROS, deve-se primeiramente iniciar o RosAria:

```sh
   $ rosrun rosaria RosAria
```

Depois deve-se iniciar o nó de interface Aria:


```sh
   $ rosrun pan_tilt_zoom ptz_com4
```

**Descrição**: Este nó utiliza a interface ARIA para enviar comandos de pan, tilt e zoom para a camera. O node se subscreve no tópico do RosAria '/RosAria/ptz_goal' e quando uma mensagem chega ao tópico, ele chama um callback que manda o comando direto para o Aria, controlando a PTZ.

## CAMERA STEREO (MOBILE_RANGER)

A câmera estéreo MobileRanger tem sua própria placa de processamento nDepth cujo driver eagle cria um dispositivo no diretório /dev/eagle0.
Foi criado um pacote “mobile_ranger” que utiliza um código baseado na biblioteca OPENCV  que veio com o SEEKUR JR de fábrica.

```sh
   $ rosrun mobile_ranger stereo_cam
```
**Descrição**: Baseado no código opencv_simple_color. Este nó publica em 3 tópicos. O tópico /stereo_cam_right exibe as imagens raw da camera direita, o tópico /stereo_cam_disp_nocolor exibe as imagens com disparidade e o tópico /stereo_cam_disp exibe a imagem com disparidade onde a profundidade é diferenciada por cores.

```sh
   rosrun mobile_ranger stereo_cam_distance
```

**Descrição**: Baseado no código opencv_simple_color_mouse e no código de detecção de elipses fast_ellipse_detector. Este nó além de publicar os tópicos do nó anterior, ele publica as coordenadas e profundidade da imagem no centro do círculo ou elipse detectado. A profundidade e coordenadas são calculados através de uma média móvel com um buffer de 5 valores.  Os valores médios são publicados no tópico  /depth.


## GPS

Inicialmente deve-se liberar energia para o GPS através da porta 6 do SEEKUR JR. através do comando:

```sh
   $ seekurPower -6 reset
```
Para executar o nó do GPS, utiliza-se o comando:

```sh
   $ rosrun nmea_gps_driver nmea_gps_driver_py
```

**Descrição**: Este nó publica tópicos como posição (/fix), velocidade (/vel) e tempo de referência (/time_reference) do GPS.

**Obs**: O GPS necessita de um mínimo de satélites para conseguir calcular sua posição. Dentro do laboratório do ITV este número não é alcançado e o GPS não retorna valores corretos. O GPS possui um aplicativo para windows (Agremote) que gera um diagnóstico com mais detalhes. 

