![Foto do protótipo](https://github.com/AgataCli/Hands-On-Linux/blob/main/esp32/equipe4_foto_prototipo.jpg)
# Montagem 

  - GPIO26: Controle do LED com resistor (valor não definido).
  - GPIO34: Leitura do LDR através de um resistor (valor não definido).
  - Dois GND: Um para o LED e outro para o LDR.

# Dúvidas e Solucoes:
   
    - Dúvida 1: Lidar com as funcoes de escrita e leitura do analog
    - Solucao 1: Ler a documentacao 

    - Dúvida 2: Lidar com resistores (Enfrentamos problemas para setar corretamente a luminosidade do Led)
    - Solucao 2: Leituras de tutorias de montagem de firmware e ajuda dos tutores (Estávamos usando o resistor erroneamente)

    - Dúvida 3: Como converter direito os valores para ficar no range solicitado
    - Solucao 3: Leitura de documentacao e uso do Map

    - Dúvida 4: Como separar os comandos
    - Solucao 4: Leitura de documentacao e uso do indexOf() e substring()

    - Dúvida 5: Valores bugados do LDR
    - Solucao 5: Aparentemente nosso LDR tá com mal contato e retorna 0 muitas vezes

# Responsáveis
  
    - Cristiano Góes     - Montagem do circuito na protoboard
    - Ágata Brazao       - Código do Firmware
    - Guilherme Silveira - Código do Firmware e documentacao

 
    