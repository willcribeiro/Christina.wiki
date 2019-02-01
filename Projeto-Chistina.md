##  **Introdução** 
Nesta Wiki irá conter a documentação de como está sendo desenvolvido o projeto e a progreção do robô. 

##  **Componentes** 
Os componentes elétricos [Parallax](https://www.parallax.com/) utilizados são os seguintes.

* HB-25 Motor Controller 
* Motor Mount and Wheel Kit
* Position Controller Kit

Fora estes, também será utilizado: (Obs.:  Esses são os componentes usados até o momento,  é possivel que haja mudança)
* Bateria 12V
* Raspberry Pi 3
* Arduino UNO 

## **HB-25**
O HB-25 é o contolador dos motores, também conhecido como ponte H. Ele será responsável por enviar a tenção para os motores, fazendo o acionamento deles, assim como sua velocidade. 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/dM4FJ1B/Captura-de-tela-de-2019-02-01-17-19-37.png" alt="Captura-de-tela-de-2019-02-01-17-19-37" border="0"></a>

O HB-25 possui 4 entradas de pinos, O **B** se refere ao GND, O **R** ao VCC (5V) e o **W** o pino de sinal. As conecções M1 E M2 são as ligações do motor, já o + e o - ,  são referentes a alimentação para o motor. É importante frisar que essa alimentação devera'ser entre +6VDC até +16VDC.

Esta ponte H apresenta dois modos de funcionamento.  No seu primeiro modo,  o que será o controle de apenas um motor, o pino **J** deverar está **Jampiado**. Para realizar o controle neste modo você precisará enviar um pulso PWM, o comprimento de onda desse pulso deverá está contido entre **0.8 a 2.2ms** , se o comprimento de onda desse pulso estiver fora deste intervalo,  a ponte H irá ignorar esse pulso.
Para o envio de um novo pulso, deverá aguardar um período mínimo de **5.25ms** caso contrário a ponte H não conseguirá receber o sinal adequadamente. 

A segunda forma de controle, seria controlar mais de um motor utilizando um único controlador(Arduino pro exemplo).  A ligação deverá ser feita como mostrado abaixo.

<a href="https://ibb.co/sKsFJqM"><img src="https://i.ibb.co/HtGrpqk/Captura-de-tela-de-2019-02-01-17-33-45.png" alt="Captura-de-tela-de-2019-02-01-17-33-45" border="0"></a>

Lembrando sempre de remover o jumper da ultima ponte H. 

## **Referencias**
https://www.parallax.com/downloads