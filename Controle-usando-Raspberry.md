## **Controle usando Raspberry**

Como o intúito do projeto é realizar o controle do robô utilizando um raspberry,  foi necessário realizar algumas mudanças no código de controle do arduino, além é claro da programção do raspberry.

Foi utilizadoo sistema de comunicação I2C Mestre-escravo entre o raspberry e o arduino. Para isso,  foi necessário a utilização de um conversor lógico, já que o arduino trabalha com uma tensão de 5V e o raspberry com 3.3V. No meu caso foi necessário  uma vez que eu teria uma comunicação dupla,  do Rasp  para o arduino e do arduino para o rasp.  No caso de uma comunicação em um único sentido (Raspberry para arduino **obrigatoriamente**) não seria necessário a utilização do conversor. 

Aaixo pode-se ver como é feita a ligação entre o Rasp-conversor-arduino.  Utilizei a ligação da pagina [DroneBot Workshop
](https://dronebotworkshop.com/i2c-arduino-raspberry-pi/) como exemplo já que a ligação que utilizei é igual a deles.
![Ligação de exemplo usada pelo arduinoecia](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2019/09/pi-arduino-with-converter.jpeg?w=768&ssl=1)

Com a  ligação feita entre eles,  é necessário que nas configurações do raspberry tenha sido feita a habilitação para a comunicação I2C. 

Explicando como funcionará essa comunicação, o arduino será unicamente responsável pelo acionamento das rodas e a leitura do encoder, onde estes dados do encoder (Posição X,Y e Teta) serão enviadas de volta para o raspberry assim que o raspberry enviar a requisição.  E o raspberry irá enviar para o arduino a velocidade das rodas (RPM) atraves de um protocolo próprio que foi desenvolvido, semelhante ao utilizado anteriormente.  

* O primeiro valor será referente a qual moto estaremos nos comunicando.  Sendo 1 para o motor esquerdo,  2 para o direito e 9 para ambos;
* O segundo valor seráreferente a orientação do robô. Para frente(1)  ou para trás (0);
*  E o ultimo valor representa a velocidade em RPM da(s) roda(s).

Esses valores deverão ser mandados como inteiros em um vetor (V=[v1,v2,v3]) para que o arduino interprete esses valores e possa executar sua movimentação.

Uma dica para a utilização do raspberry é que você pode acessar o mesmo por meio de SSH (caso você tenha habilitado nas configurações do rasp) basta conectar seu computador na rede que o rasp gerou, e entrar por meio do IP dele.  Como no meu caso, por exempo:

`~$ sudo ssh ubuntu@10.42.0.1
`

Feito isso, você estará conectado no terminal do Rasp de forma sem fio,  então poderá executar códigos de testes sem a necessidade de fios. 

Os códigos de movimentação de Christina por meio de I2C estão disponíveis [neste repositório.](https://github.com/willcribeiro/Christina/tree/master/I2C)

Para a parte do circuito, foi bolado uma placa simples para que possa ser substituido a protoboard do sistema.  O esquemático da placa pode ser visto abaixo. 

<a><img src="https://i.ibb.co/vZtJHqs/Untitled-Diagram.png" alt="Untitled-Diagram" border="0"></a>

EM DESENVOLVIMENTO!!! Aguarde futuras atualizações =)

***

## **Referencias**
https://www.parallax.com/downloads
***
