# Comandos para descarregar o driver
Após modificar os arquivos "probe.c" e "Makefile", foi executado o comando make para obter o "probe.ko". Vale ressaltar que a principal mudança em probe.c se tratou da identificaçao dos ids do smartlamp (identificados com o comando LSMOD no terminal).

Para conseguir ter o driver funcionando corretamente, foi necessário os seguintes passos:
## Tutorial Blacklist ‐ (PROBE ‐ CPX201)

sudo nano blacklist.conf (comentar o descomentar cp210x)

sudo rmmod cp210x (removendo o módulo de kernel do driver cp210x que pode ser carregado ao conectar o USB)

sudo update-initramfs -u (atualizad o kernel, porém em geral esse comando não funcionava e fez-se necessário reiniciar o computador)

sudo insmod probe.ko (instalar o driver)

sudo dmesg -w (onde foi possível verificar a execução)


**Responsáveis:**

-Ágata Brazão: código, retirada de dúvidas (principalmente sobre a blacklist) e execução

-Guilherme Silveira: modificação do código, retirada de dúvidas (principalmente sobre a blacklist)

-Samuel Brito: execução do driver

-Lucas Nascimento: documentação