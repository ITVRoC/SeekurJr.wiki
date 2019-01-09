**PLATAFORMA MÓVEL**

O Seekur Jr se locomove pelo método de derrapagem (skid-steering) através de 4 rodas fixas com acionamento diferencial feito por 2 motores reversíveis. A plataforma integra uma série de disposivitos que auxiliam no desenvolvimento na autonomia do robô, como:
  * Laser range finder SICK LMS-111 
  * Câmera PTZ RVision SEE 
  * Câmera estéreo Mobile Ranger C3D
  * Unidade de Medição Inercial
  * GPS AgGPS 372
  * Roteador sem fio WRAP
  * Para-choques

O Seekur Jr possui uma arquitetura em duas camadas, composta por um microcontrolador e um computador embarcados. O microcontrolador opera o firmware SeekurOS que funciona como uma interface para a comunicação com os dispositivos da plataforma. O computador utiliza softwares, no sistema operacional UBUNTU 12.04, para enviar comandos para os dispositivos do robô através da interface SeekurOS.

{{::seekur_arquitetura.jpg?400|}} 

**BUMPERS**

O Seekur Jr possui oito bumpers (quatro na dianteira e quatro na traseira), que podem ser monitorados através do pacote Aria.

![Dianteira](https://user-images.githubusercontent.com/44469467/50913911-97354000-141c-11e9-9f54-f2b7412ed4b6.jpeg)

![Traseira](https://user-images.githubusercontent.com/44469467/50913921-9bf9f400-141c-11e9-8980-8ab3b17fb6b6.jpeg)

![Monitoramento através do Aria](https://user-images.githubusercontent.com/44469467/50913928-9e5c4e00-141c-11e9-9b0b-8e1e28225339.jpeg)


**BRAÇO MANIPULADOR**

O Schunk Powerball LWA 4P  é um braço robótico de 6 graus de liberdade. O dispositivo é constituido por três juntas compactas denominadas módulos ERB que integram dois eixos perpendiculares juntamente com seus circuitos de controle e acionamento. O manipulador possui um posicionamento preciso que é oferecido com a utilização de inversores harmônicos de folga zero, tornando-o ideal para tarefas robóticas de alta precisão. O braço é equipado com um efetuador de 2 graus de liberdade e um sensor de força e torque FTM 75. A comunicação com o manipulador é feita via CAN.

**CAMERA STEREO**

A camera stereo Mobile Ranger C3D produz imagens do tipo raw (natural em preto e branco) e com disparidade (calcula distancia de objetos na imagem). Todo o processamento é feito em sua placa dedicada nDepth (/dev/eagle0). O SEEKUR JR veio com o driver para linux da camera que é baseado nas bibliotecas frcam,frdev e OPENCV. Este driver também foi introduzido no ROS no pacote mobile_ranger. 
Mais informações: http://robots.mobilerobots.com/wiki/MobileRanger_C3D_Stereo_Camera
     
     
**CAMERA PTZ**

A RVISION SEE HP é uma camera robusta de pan/tilt/zoom que proporciona uma operação silenciosa com rotação contínua e boa repetibilidade. O zoom da câmera consegue chegar a 36x. A camera possui foco automático, estabilização de imagem e nitrogênio pressurizado. A comunicação é feita em protocolo serial (RS232/RS422). No SEEKUR JR, a alimentação e a comunicação da camera se unem em um único conector (Mil-Spec). O formato de vídeo utilizado para a camera é o NTSC.

**LASER SICK**

O laser SICK LMS111 é um laser monoplanar infravermelho que possui precisão e repetibilidade. O laser opera na faixa de 0 a 270 graus com resolução e alcance configuráveis. A comunicação é feita via ETHERNET pelo IP 192.168.0.1. O SEEKUR JR possui uma configuração de rede adicional para se comunicar com o laser.

Na frente do  SICK LMS200 laser rangefinder existem 3 luzes: Vermelha, verde e amarelo
   Quando apenas a luz vermelha e amarela estão ligadas, então um cliente (Como ARIA) se conectou ao laser, e  ele está inicializando. Quando a inicialização for completa, apenas a luz verde ficará acesa.
A luz verde ficará acesa durante a operação (Alguns comandos de configurações podem alterar esta luz, porém ela irá retornar se tudo estiver correto).
A luz vermelha ficará acesa (com a verde e a amarela desligadas) durante alguns comando de configuração.
A luz amarela ficará piscando a 1Hz caso o SICK LMS200 detectar algum objeto ou sujera obstruindo a visão na superfície da janela frontal.
As luzes amarela e vermeha ficarão piscando caso o SICK LMS200 não consiga retornar qualquer dado devido a alguma substância escura ou sujera obstruindo o laser.
As luzes amarela e vermeha ficarão piscando rápido, a 5Hz, caso o SICK LMS200 tenha algum erro interno e não possa operar.

**GPS**

O Sistema de Posicionamento Global (GPS) é o modelo Trimble AG-372. O dispositivo se comunica através do protocolo NMEA. O receptor é configurado pela MobileRobots para enviar dados NMEA através de sua porta "B", que está conectada ao computador de bordo do SEEKUR JR. A porta “A” pode ser utilizado para se comunicar com o AG-Remote, um software que opera apenas no Windows utilizado para configuração e visualização de dados do GPS. No SEEKUR JR, a alimentação e a comunicação da GPS se unem em um único conector.
