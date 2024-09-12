# Comando Tarefa 2 - Hands On Linux

**Abindo o kernel do linux:**\
cd ~/devtitans-kernel\
**Abrir o arquivo blacklist.config como superusuário:**\
sudo -E -s nvim blacklist.conf\

**Removendo o módulo de kernel do driver cp210x que pode ser carregado ao conectar o USB:**\
devtitans-2@devtitans-08:/etc/modprobe.d$ sudo rmmod cp210x\


**Visualizar o conteúdo do arquivo:**\
devtitans-2@devtitans-08:/etc/modprobe.d$ cat blacklist.conf\


**Utilizado para ver os  dispositivos conectados e ver o Id do smartlamp:**\
lsusb\


**Resposanveis por escrever o código:**\
-Ágata Clícia\
-Guilherme Silveira\
-Samuel Brito\


**Resposavel pela documentação:**\
-Lucas Nascimento