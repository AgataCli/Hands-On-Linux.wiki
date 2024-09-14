Descreva quais comandos de terminal você usou para descarregar o driver padrão do esp32

Descreva brevemente quais comandos de terminal foram necessários para encontrar os ids do smartlamp

Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

# Tutorial Blacklist ‐ (PROBE ‐ CPX201)

sudo rmmod cp210x

sudo nano blacklist.conf (comentar o descomentar cp210x)

sudo insmod probe.ko

sudo update-initramfs -u (atualizad o kernel)

sudo dmesg -w


# (REVISAR)

Abindo o kernel do linux:
cd ~/devtitans-kernel
Abrir o arquivo blacklist.config como superusuário:
sudo -E -s nvim blacklist.conf

Removendo o módulo de kernel do driver cp210x que pode ser carregado ao conectar o USB:
devtitans-2@devtitans-08:/etc/modprobe.d$ sudo rmmod cp210x

Visualizar o conteúdo do arquivo:
devtitans-2@devtitans-08:/etc/modprobe.d$ cat blacklist.conf

Utilizado para ver os dispositivos conectados e ver o Id do smartlamp:
lsusb

**Resposanveis por escrever o código:**

-Ágata Clícia

-Guilherme Silveira

-Samuel Brito

**Resposavel pela documentação:**

-Lucas Nascimento