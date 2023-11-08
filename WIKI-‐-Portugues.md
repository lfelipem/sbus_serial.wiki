# Introdução
Esse projeto é um _fork_ de [Jenswilly](https://github.com/jenswilly/sbus_serial). Ele implementa um nó de ROS para analisar dados seriais SBUS oriundos de controle remoto.

# Setup de Teste
Esse projeto foi testado com o seguinte setup:

* Raspberry Pi 4
* Linux Ubuntu 20.04
* ROS Noetic
* Futaba R3006SB receiver
* Futaba T6K controller

# Implementação e Utilização

# Execução
`roslaunch sbus_serial sbus_serial.launch`

# Topico
`sbus_serial_node` publica no topico `/sbus` com uma taxa padrao de 5Hz que pode ser configurada no parametro `refresh_rate_hz`.

# Mensagem
O topico /sbus contem a seguinte estrutura de dados:
`#!msg`
`Header header`
`int16[16] rawChannels`
`int16[16] mappedChannels`
`bool failsafe`
`bool frame_lost`

# Mapeando valores
Os valores brutos podem variar de -32768 até 32767 e podem ser normalizados para valores 0-255 ou -100 a 100 por exemplo. 
Para realizar o mapeamento dos valores devesse primeiro definir qual é a faixa de atuação de cada canal do seu controle, essa faixa varia de cada controle, para tal utilize a aplicação `sbus_calibrate` e passe a porta serial por parâmetro.
Apos isso, defina os parâmetro `outMinValue` e `outMaxValue` como os valores mínimo e máximo.

# Canais Mapeados

fazer!