# Manual de Desenvolvimento & Soluções Técnicas

> Referência pessoal de setup, configurações de ambiente, desenvolvimento mobile, ferramentas, infraestrutura e solução de problemas técnicos.

---

## Tabela de Conteúdos

### Setup & Configuração

* **[1. Mobile](#1-mobile)**
  * [`Android SDK no Zsh`](#android-sdk-no-zsh)
  * [`Alias — Liberar RAM`](#alias--liberar-ram)

* **[2. Docker](#2-docker)**
  * [`Limpeza de Cache`](#limpeza-de-cache)
  * [`Docker no HD Externo`](#docker-no-hd-externo)

* **[3. Git](#3-git)**
  * [`SSH`](#ssh)
  * [`Remover Arquivos Pesados do Histórico`](#remover-arquivos-pesados-do-histórico)

* **[4. Linux](#4-linux)**
  * [`Oh My Zsh`](#oh-my-zsh)
  * [`SSH & Acesso Remoto`](#ssh--acesso-remoto)
  * [`Modo Texto (sem interface gráfica)`](#modo-texto-sem-interface-gráfica)
  * [`Pendrive Bootável`](#pendrive-bootável)
  * [`Fixar Janela no Topo`](#fixar-janela-no-topo)
  * [`Atalhos de Teclado no Linux Mint`](#atalhos-de-teclado-no-linux-mint)
  * [`Lançadores & Atalhos Desktop (PinApp & .desktop)`](#lançadores--atalhos-desktop-pinapp--desktop)
  * [`Controle de Brilho do Monitor (ddcutil)`](#controle-de-brilho-do-monitor-ddcutil)
  * [`mpv — Instância Única, Volume Inicial e Não Fechar no Fim`](#mpv--instância-única-volume-inicial-e-não-fechar-no-fim)
  * [`Desativar atualizações automáticas e pop-ups do Ubuntu`](#desativar-atualizações-automáticas-e-pop-ups-do-ubuntu)

* **[5. Hardware & Armazenamento](#5-hardware--armazenamento)**
  * [`Montagem Automática de Discos`](#montagem-automática-de-discos)
  * [`Hashcat`](#hashcat)

* **[6. Bluetooth & Controles](#6-bluetooth--controles)**
  * [`DualShock 4 no Linux Mint 22.3`](#dualshock-4-no-linux-mint-223)
  * [`Teste de Polling Rate (Gamepadla)`](#teste-de-polling-rate-gamepadla)
  * [`Overclock de Controle USB (1000Hz)`](#overclock-de-controle-usb-1000hz)

---

### Solução de Problemas

* **[7. Mobile Troubleshooting](#7-mobile-troubleshooting)**
  * [`Emulador travando com "Emulator is Not Responding"`](#emulador-travando-com-emulator-is-not-responding)
  * [`JAVA_HOME não configurado`](#java_home-não-configurado)
  * [`Erro de Build no Gradle — OutOfMemoryError: Metaspace`](#erro-de-build-no-gradle--outofmemoryerror-metaspace)

* **[8. Linux Troubleshooting](#8-linux-troubleshooting)**
  * [`Tela congelando — dual GPU NVIDIA + AMD no Wayland`](#tela-congelando--dual-gpu-nvidia--amd-no-wayland)
  * [`Tela preta durante jogos — nvidia-modeset GPU timeout`](#tela-preta-durante-jogos--nvidia-modeset-gpu-timeout)
  * [`PATH quebrado — sudo e apt não encontrados`](#path-quebrado--sudo-e-apt-não-encontrados)
  * [`Erro ENOSPC — Limite de file watchers atingido (inotify)`](#erro-enospc--limite-de-file-watchers-atingido-inotify)
  * [`Ícone de engrenagem/catraca duplicado no Ubuntu Dock (StartupWMClass)`](#ícone-de-engrenagemcatraca-duplicado-no-ubuntu-dock-startupwmclass)
  * [`Stremio travando/congelando a interface (UI) no Linux (NVIDIA + Wayland)`](#stremio-travandocongelando-a-interface-ui-no-linux-nvidia--wayland)
  * [`Waydroid com janela piscando em loop e alto consumo de CPU (NVIDIA)`](#waydroid-com-janela-piscando-em-loop-e-alto-consumo-de-cpu-nvidia)

---

## Setup & Configuração

---

## 1. Mobile

### Android SDK no Zsh

Adicione ao `~/.zshrc`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```

### Alias — Liberar RAM

```bash
alias lp='sudo sync && echo 3 | sudo tee /proc/sys/vm/drop_caches'
```

---

## 2. Docker

### Limpeza de Cache
```bash
docker rm -f $(docker ps -aq) 2>/dev/null; docker rmi -f $(docker images -aq) 2>/dev/null; docker volume rm $(docker volume ls -q) 2>/dev/null && docker network prune -f && docker system prune -a --volumes -f && docker system df 
```

> Libera o espaço do cache de build inútil instantaneamente.

### Docker no HD Externo


O Docker é composto por dois serviços independentes que precisam ser configurados separadamente: o **dockerd** e o **containerd**. Se você configurar apenas um deles, o outro continuará gravando no SSD sem que você perceba.

**0. Garantir montagem correta do HD no fstab:**
```bash
sudo mkdir -p /run/media/data/hd-externo-1tb
sudo nano /etc/fstab
```
Adicione:
```text
UUID=aa377c86-d063-47d9-b91d-9ad912d09fab /run/media/data/hd-externo-1tb ext4 defaults,nofail,x-systemd.automount 0 2
```
Corrigir permissões após montar:
```bash
sudo chmod 755 /run/media/data/
sudo chown $USER:$USER /run/media/data/hd-externo-1tb
```
Testar:
```bash
sudo systemctl daemon-reload
sudo mount -a
```

**1. Verificar onde o HD está montado:**
```bash
df -h
```

**2. Parar os serviços:**
```bash
sudo systemctl stop docker docker.socket containerd
```

**3. Configurar o Docker — edite `/etc/docker/daemon.json`:**
```bash
sudo nano /etc/docker/daemon.json
```
```json
{
  "data-root": "/run/media/data/hd-externo-1tb/docker",
  "runtimes": {
    "nvidia": {
      "args": [],
      "path": "nvidia-container-runtime"
    }
  }
}
```

**4. Configurar o containerd — gere e edite o `config.toml`:**
```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo nano /etc/containerd/config.toml
```

Altere a linha `root` para:
```text
root = '/run/media/data/hd-externo-1tb/containerd'
```

> Deixe a variável `state` como está — ela aponta para `/run/containerd` (memória RAM) e não deve ser alterada.

**5. Mover os dados existentes para o HD (se necessário):**
```bash
sudo rsync -aP /var/lib/docker/ /run/media/data/hd-externo-1tb/docker/
sudo rsync -aP /var/lib/containerd/ /run/media/data/hd-externo-1tb/containerd/
```

**6. Iniciar os serviços:**
```bash
sudo systemctl start containerd && sudo systemctl start docker
```

**7. Confirmar:**
```bash
docker info | grep "Docker Root Dir"
```

**8. Apagar as pastas antigas do SSD (após confirmar que está funcionando):**
```bash
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd
```
## 3. Git

### SSH

```bash
ssh-keygen -t ed25519 -C "seu.email@dominio.com"
```


```bash
ssh-keygen -t ed25519 -C "email@gmail.com" -f ~/.ssh/id_ed25519 -N "" && git config --global user.email "email@gmail.com" && git config --global user.name "Mateus Santos" && cat ~/.ssh/id_ed25519.pub

```

### Remover Arquivos Pesados do Histórico

```bash
git filter-branch --force --index-filter "git rm --cached --ignore-unmatch *.apk *.aab *.img *.jpg *.pdf *.mp4" --prune-empty --tag-name-filter cat -- --all
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push origin --force --all
```

---

## 4. Linux

### Oh My Zsh

Themes: https://github.com/ohmyzsh/ohmyzsh/wiki/Themes — tema recomendado: `bira`

**Reinstalar do zero:**

Instalar: 

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
Instalar e instalar:

```bash
uninstall_oh_my_zsh && rm -f ~/.zshrc && sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

**Autosuggestions:**

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions && sed -i 's/plugins=(git)/plugins=(git zsh-autosuggestions)/' ~/.zshrc && source ~/.zshrc
```

macOS:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions && sed -i '' 's/plugins=(git)/plugins=(git zsh-autosuggestions)/' ~/.zshrc && source ~/.zshrc
```

**Mudar shell padrão:**

```bash
chsh -s $(which zsh)
sudo chsh -s $(which zsh) root
```

### SSH & Acesso Remoto

```bash
sudo apt install openssh-server
sshfs user@servidor:/caminho/remoto ./pasta_local
```

### Modo Texto (sem interface gráfica)
```bash
# desativar (persistente)
sudo systemctl set-default multi-user.target

# ativar (persistente)
sudo systemctl set-default graphical.target

# desativar (temporário)
sudo systemctl isolate multi-user.target
```

> No Linux Mint: `sudo systemctl disable lightdm` / `enable lightdm`

### Pendrive Bootável

**Balena Etcher** - recomendado: Fedora Media Writer: Ele grava ISOs de qualquer distribuição Linux perfeitamente. Você pode instalar rodando:

```bash
flatpak install flathub org.fedoraproject.MediaWriter
```

**Balena Etcher** - [etcher.balena.io](https://etcher.balena.io)



### Fixar Janela no Topo

```bash
sudo apt install wmctrl
wmctrl -r :SELECT: -b add,above
wmctrl -r :SELECT: -b remove,above
```

### Atalhos de Teclado no Linux Mint

1. Menu → pesquise `Teclado`
2. Aba **Atalhos de Teclado**
3. Clique em **Adicionar atalho personalizado**
4. Cole o comando desejado e defina a tecla

> **Dica:** Combine com o `wmctrl` acima para fixar janelas com um atalho.

### Lançadores & Atalhos Desktop (PinApp & .desktop)

Para criar e gerenciar inicializadores manuais de aplicativos (AppImages, binários locais, scripts) no menu e na barra lateral:

**1. Via ferramenta visual PinApp (Flatpak):**
O utilitário PinApp permite criar atalhos graficamente, salvando as configurações e ícones em:
* Diretório de ícones: `~/.var/app/io.github.fabrialberio.pinapp/data/user-icons/`
* Diretório de lançadores: `~/.local/share/applications/`

**2. Estrutura manual de um arquivo `.desktop`:**
Os arquivos de atalho de usuário ficam em `~/.local/share/applications/nome-do-app.desktop`:

```ini
[Desktop Entry]
Name=NomeDoApp
Type=Application
Exec=/caminho/do/executavel %U
Icon=/caminho/do/icone.png
Terminal=false
StartupWMClass=classe-da-janela
Categories=Development;
```

Atualizar o cache de aplicativos do sistema após criar ou editar:

```bash
update-desktop-database ~/.local/share/applications/
```

### Controle de Brilho do Monitor (ddcutil)

Controle de brilho físico do monitor via hardware (DDC/CI através do cabo HDMI/DisplayPort).

**Instalação:**

```bash
sudo apt install -y ddcutil
```

**Comandos:**

```bash
# Detectar monitores conectados
sudo ddcutil detect

# Ver brilho atual (VCP 10)
sudo ddcutil getvcp 10

# Ajustar brilho (+10, -10 ou valor fixo 0-100)
sudo ddcutil setvcp 10 + 10
sudo ddcutil setvcp 10 - 10
sudo ddcutil setvcp 10 60
```

> **Extensão recomendada:** `DDC Brightness Controller`

### mpv — Instância Única, Volume Inicial e Não Fechar no Fim

Configuração para o mpv abrir com volume fixo, não fechar quando o vídeo termina e **substituir o vídeo atual** ao clicar em outro (em vez de abrir várias janelas).

> O mpv não tem opção nativa de instância única no `mpv.conf`. A forma oficial do repositório é o `TOOLS/umpv`, que por padrão **adiciona na fila** (`append-play`). Aqui ele é alterado para `replace`.

| Arquivo | Função |
| :--- | :--- |
| `~/.config/mpv/mpv.conf` | `volume=60` (volume inicial) e `keep-open=yes` (não fecha no fim) |
| `~/.local/bin/umpv` | Reaproveita a janela já aberta e troca o vídeo (`replace`) |
| `~/.local/share/applications/mpv.desktop` | Faz o duplo clique abrir pelo `umpv` |

> `keep-open=yes` é necessário: no mpv 0.41 o perfil `builtin-pseudo-gui` usa `idle=once`, que fecha o player ao terminar o vídeo.

**Instalação:**

```bash
# 1. mpv.conf: volume 60 e não fechar no fim do vídeo
mkdir -p ~/.config/mpv
printf 'volume=60\nkeep-open=yes\n' > ~/.config/mpv/mpv.conf

# 2. umpv: baixar e trocar "fila" por "substituir"
mkdir -p ~/.local/bin
curl -L https://raw.githubusercontent.com/mpv-player/mpv/master/TOOLS/umpv -o ~/.local/bin/umpv
chmod +x ~/.local/bin/umpv
sed -i 's/append-play/replace/' ~/.local/bin/umpv

# 3. Duplo clique abrindo pelo umpv
mkdir -p ~/.local/share/applications
cp /usr/share/applications/mpv.desktop ~/.local/share/applications/
sed -i "s|^Exec=.*|Exec=$HOME/.local/bin/umpv %U|" ~/.local/share/applications/mpv.desktop
update-desktop-database ~/.local/share/applications
```

**Conferir:**

```bash
echo "--- mpv.conf:"; cat ~/.config/mpv/mpv.conf
echo "--- umpv:"; grep -n "loadfile" ~/.local/bin/umpv
echo "--- atalho:"; grep -n "^Exec=" ~/.local/share/applications/mpv.desktop
```

> Feche todas as janelas do mpv antes de testar: o `umpv` só reaproveita janelas abertas por ele mesmo.

**Desfazer:**

```bash
rm -f ~/.config/mpv/mpv.conf
rm -f ~/.local/bin/umpv
rm -f ~/.local/share/applications/mpv.desktop
update-desktop-database ~/.local/share/applications
```

### Desativar atualizações automáticas e pop-ups do Ubuntu

No Ubuntu com systemd, esta configuração desativa as verificações, os downloads e as instalações periódicas do APT, incluindo as atualizações automáticas de segurança. A etapa da sessão gráfica desativa os avisos do `update-notifier` apenas para o usuário que a executar. As atualizações manuais continuam disponíveis com `sudo apt update && sudo apt upgrade`.

**1. Desativar as tarefas automáticas do APT**

Se o APT já estiver instalando atualizações, aguarde a conclusão. Os comandos param os timers e bloqueiam novas ativações dos serviços. O arquivo de configuração desativa a rotina periódica do APT. Se o arquivo já existir com configurações próprias, guarde uma cópia antes de sobrescrevê-lo.

```bash
sudo systemctl disable --now apt-daily.timer apt-daily-upgrade.timer &&
  sudo systemctl mask apt-daily.service apt-daily-upgrade.service &&
  sudo tee /etc/apt/apt.conf.d/99disable-auto-updates >/dev/null <<'EOF'
APT::Periodic::Enable "0";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
EOF
```

Confira se os timers estão desativados e inativos, os serviços estão mascarados e as três opções têm valor `0`.

```bash
systemctl is-enabled apt-daily.timer apt-daily-upgrade.timer apt-daily.service apt-daily-upgrade.service
systemctl is-active apt-daily.timer apt-daily-upgrade.timer
apt-config dump | grep -E '^APT::Periodic::(Enable|Update-Package-Lists|Unattended-Upgrade) '
```

**2. Desativar os avisos do `update-notifier` na sessão gráfica**

Execute em um terminal da sessão gráfica, como o próprio usuário e sem `sudo`. Em instalações sem `update-notifier`, como um Ubuntu Server sem interface gráfica, basta a etapa 1.

```bash
gsettings set com.ubuntu.update-notifier no-show-notifications true
```

Se o esquema do GSettings estiver ausente em um desktop que usa o `update-notifier`, pule apenas esse comando. Para impedir que o notificador inicie no próximo login, crie a entrada de autostart do usuário. O caminho padrão é `~/.config/autostart`. Se já houver uma entrada pessoal, guarde uma cópia antes de substituí-la.

```bash
autostart_dir="${XDG_CONFIG_HOME:-$HOME/.config}/autostart"
mkdir -p "$autostart_dir" && cat > "$autostart_dir/update-notifier.desktop" <<'EOF'
[Desktop Entry]
Type=Application
Name=Update Notifier
Exec=update-notifier
Hidden=true
EOF
```

Por fim, encerre o notificador se ele estiver em execução para o seu usuário. O filtro usa a linha de comando para distinguir `update-notifier` de processos com nomes mais longos que começam da mesma forma.

```bash
notifier_pattern='^(/usr/bin/)?update-notifier([[:space:]]|$)'
if pgrep -u "$(id -u)" -f -- "$notifier_pattern" >/dev/null; then
  pkill -u "$(id -u)" -f -- "$notifier_pattern"
fi
```

Confira o valor `true` com `gsettings get com.ubuntu.update-notifier no-show-notifications` quando o esquema estiver disponível e confirme que o arquivo de autostart contém `Hidden=true`.

Referências oficiais: [Ubuntu Server — Automatic updates](https://ubuntu.com/server/docs/how-to/software/automatic-updates/), [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html), [especificação de autostart do freedesktop.org](https://specifications.freedesktop.org/autostart/latest/) e [manual do pgrep/pkill no Ubuntu](https://manpages.ubuntu.com/manpages/noble/man1/pgrep.1.html).

---

## 5. Hardware & Armazenamento

### Montagem Automática de Discos

```bash
sudo blkid
sudo nano /etc/fstab
```

Adicione a linha:

```text
UUID=your_UUID /run/media/data/hd-externo-1tb ext4 defaults,nofail 0 2
```

### Hashcat

```bash
hashcat -m 22000 arquivo.hc22000 -a 3 ?d?d?d?d?d?d?d?d
```

---

## 6. Bluetooth & Controles

### DualShock 4 no Linux Mint 22.3

O controle conecta via Bluetooth mas o Steam não reconhece porque o BlueZ por padrão exige "bonding" completo para aceitar conexões HID. Controles genéricos e DS4 não fazem esse processo, ficando bloqueados mesmo aparecendo como conectados.

**Solução 1 — Controle não reconhecido pelo Steam**

Edite `/etc/bluetooth/input.conf`:

```bash
sudo nano /etc/bluetooth/input.conf
```

Mude para:

```text
ClassicBondedOnly=false
```

> **Por quê?** Com `true` (padrão), o BlueZ só aceita dispositivos HID que completaram o processo de bonding. Controles genéricos e DS4 não fazem esse processo, ficando bloqueados mesmo aparecendo como conectados.

**Solução 2 — Controle não reconecta automaticamente**

Edite `/etc/bluetooth/main.conf`:

```bash
sudo nano /etc/bluetooth/main.conf
```

Na seção `[Policy]`, deixe assim:

```text
AutoEnable=true
ReconnectAttempts=7
ReconnectIntervals=1,2,4,8,16,32,64
ReconnectUUIDs=00001112-0000-1000-8000-00805f9b34fb,0000111f-0000-1000-8000-00805f9b34fb,0000110a-0000-1000-8000-00805f9b34fb,0000110b-0000-1000-8000-00805f9b34fb
```

Depois de qualquer alteração, reinicie:

```bash
sudo systemctl restart bluetooth
```

Verifique se o controle foi reconhecido:

```bash
ls /dev/input/js*
```

> No Linux Mint 23.x nenhuma dessas configurações é necessária — o padrão já funciona.

### Teste de Polling Rate (Gamepadla)

Para testar a latência real e o polling rate do controle via USB ou Bluetooth:

```bash
git clone https://github.com/cakama3a/Polling.git ~/Downloads/Polling
cd ~/Downloads/Polling && uv run python Python.py
```

### Overclock de Controle USB (1000Hz)

Para forçar a porta USB a solicitar dados a 1ms (1000Hz), utilize o módulo do kernel `usb_oc-dkms`. Exemplo para DualShock 4 (`054c:09cc`):

```bash
curl -Lo /tmp/usb-oc-dkms.deb https://github.com/p0358/usb_oc-dkms/releases/download/v1.1/usb-oc-dkms_1.1_amd64.deb
sudo apt install -y /tmp/usb-oc-dkms.deb
echo "options usb_oc interrupt_interval_override=054c:09cc:1" | sudo tee /etc/modprobe.d/usb_oc.conf
echo "usb_oc" | sudo tee /etc/modules-load.d/usb_oc.conf
sudo modprobe usb_oc
```

> **Nota:** Desconecte e conecte o cabo USB para aplicar. Para desligar o overclock temporariamente (caso cause instabilidade), use `sudo modprobe -r usb_oc`.

---

## Troubleshooting

---

## 7. Mobile Troubleshooting

### Emulador travando com "Emulator is Not Responding"

**Problema:** O emulador exibe a mensagem "Emulator is Not Responding" e trava constantemente, mesmo com hardware potente.

**Causa:** O `hw.gpu.mode=auto` faz o emulador hesitar entre software rendering e GPU real, ignorando a GPU dedicada e causando travamentos.

**Solução1:** Aumentar o timeout de janelas do gnome:

Desativar completamente (0):
```bash
gsettings set org.gnome.mutter check-alive-timeout 0
```
Voltar pra 20 segundos:
```bash
gsettings set org.gnome.mutter check-alive-timeout 20000
```
Verificar qual tá ativo agora:
```bash
gsettings get org.gnome.mutter check-alive-timeout
```

**Solução2:** Abra o `config.ini` do AVD:
```bash
nano ~/.android/avd/NOME_DO_SEU_AVD.avd/config.ini
```

Localize e altere:

```text
hw.gpu.mode=auto
```

Para:

```text
hw.gpu.mode=host
```

Salve com **Ctrl+O** → Enter → **Ctrl+X**, feche e reabra o emulador.

Adicione o usuário ao grupo kvm:
```bash
sudo usermod -aG kvm $USER
groups
```

> Com `host`, o emulador usa diretamente a GPU real do sistema, eliminando os travamentos causados pela renderização por software.

---

### JAVA_HOME não configurado

**Problema:**

```text
ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.
```

**Solução:**

1. Instale o Java caso não tenha:

```bash
sudo apt install openjdk-17-jdk
```

2. Adicione ao `~/.zshrc` ou `~/.bashrc`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

3. Aplique:

```bash
source ~/.zshrc
java -version
```

> Se o caminho não existir, verifique com `find /usr/lib/jvm -maxdepth 1 -type d` qual versão está instalada.

---

### Erro de Build no Gradle — OutOfMemoryError: Metaspace

**Problema:**

Durante o build do Android (`assembleRelease`, `kspReleaseKotlin` ou `lintVitalAnalyzeRelease`), a compilação falha por esgotamento de memória no Gradle:

```text
Execution failed for task ':expo-updates:kspReleaseKotlin'.
> A failure occurred while executing com.google.devtools.ksp.gradle.KspAAWorkerAction
   > Metaspace
e: [ksp] java.lang.OutOfMemoryError: Metaspace
```

**Causa:**

O limite padrão de memória `Metaspace` da JVM do Gradle é insuficiente para processar simultaneamente todos os módulos nativos, o compilador Kotlin e a análise de código do Android Lint.

**Solução:**

1. Crie ou atualize o arquivo global `~/.gradle/gradle.properties` com os limites de memória ampliados:

```bash
cat > ~/.gradle/gradle.properties << 'EOF'
org.gradle.jvmargs=-Xmx8192m -XX:MaxMetaspaceSize=3072m -XX:+HeapDumpOnOutOfMemoryError
kotlin.daemon.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=1536m
EOF
```

2. Confirme o conteúdo do arquivo:

```bash
cat ~/.gradle/gradle.properties
```

Saída esperada:

```text
org.gradle.jvmargs=-Xmx8192m -XX:MaxMetaspaceSize=3072m -XX:+HeapDumpOnOutOfMemoryError
kotlin.daemon.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=1536m
```

3. Encerre os daemons antigos do Gradle para aplicar as novas configurações:

```bash
cd android && ./gradlew --stop && cd ..
```

4. Execute o build novamente:

```bash
bunx expo run:android --variant release -d
```

---

## 8. Linux Troubleshooting

### Tela congelando — dual GPU NVIDIA + AMD no Wayland

**Problema:** Sistema congela completamente (tela trava, mouse/teclado não respondem), forçando desligar no botão físico. Causado por conflito entre driver NVIDIA e iGPU AMD com Wayland.

**Desabilitar a iGPU AMD:**

```bash
echo "blacklist amdgpu" | sudo tee /etc/modprobe.d/blacklist-amdgpu.conf
sudo update-initramfs -u
sudo reboot
```

**Ativar modeset da NVIDIA (necessário pro Wayland):**

```bash
echo "options nvidia-drm modeset=1" | sudo tee /etc/modprobe.d/nvidia-drm.conf
sudo update-initramfs -u
sudo reboot
```

**Desfazer (voltar ao padrão):**

```bash
sudo rm /etc/modprobe.d/blacklist-amdgpu.conf
sudo rm /etc/modprobe.d/nvidia-drm.conf
sudo update-initramfs -u
sudo reboot
```

---

### Tela preta durante jogos — nvidia-modeset GPU timeout

**Problema:** Durante jogos na Steam a tela apaga completamente, mas os jogos continuam rodando em segundo plano. O sistema não trava — só o display perde o sinal.

**Causa:** Sob carga da GPU, o display engine da NVIDIA trava aguardando progresso da GPU (`Error while waiting for GPU progress: 0x0000c67e`). Bug conhecido do driver NVIDIA com Wayland em sistemas dual GPU (NVIDIA dedicada + AMD integrada).

**Solução:** Edite o GRUB:

```bash
sudo nano /etc/default/grub
```

Altere a linha:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nvidia-drm.modeset=1 nvidia.NVreg_PreserveVideoMemoryAllocations=1 nvidia.NVreg_EnableGpuFirmware=0"
```

```bash
sudo update-grub && sudo reboot
```

### PATH quebrado — sudo e apt não encontrados

**Problema:** Após um `apt autoremove` acidental, comandos como `sudo`, `apt` e `su` param de funcionar com `command not found`.

**Causa:** O autoremove removeu dependências essenciais do sistema em cascata.

**Solução:**

1. Restaure o PATH da sessão atual:

```bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$PATH
```

2. Reinstale os pacotes essenciais usando o caminho completo:

```bash
/usr/bin/sudo /usr/bin/apt install ubuntu-desktop gnome-session gnome-shell
```

3. Reinicie o sistema após a instalação.

> Prevenção: Nunca confirme um `apt autoremove` sem revisar a lista completa do que será removido. Se aparecer `gnome-session`, `gnome-shell` ou `xwayland` na lista, cancele com `n`.

---

### Erro ENOSPC — Limite de file watchers atingido (inotify)

**Problema:**

```text
Error: ENOSPC: System limit for number of file watchers reached
```

**Causa:** O bundler do Expo/Metro (ou ferramentas como VS Code/Vite) tenta monitorar arquivos do projeto e o limite padrão de `inotify` watchers do kernel Linux foi atingido.

**Verificar limite atual:**

```bash
cat /proc/sys/fs/inotify/max_user_watches
```

**Aumentar temporariamente:**

```bash
sudo sysctl fs.inotify.max_user_watches=524288
sudo sysctl fs.inotify.max_user_instances=1024
```

**Tornar permanente:**

Crie ou edite o arquivo `/etc/sysctl.d/99-inotify.conf`:

```bash
sudo nano /etc/sysctl.d/99-inotify.conf
```

Adicione o conteúdo:

```ini
fs.inotify.max_user_watches=524288
fs.inotify.max_user_instances=1024
fs.inotify.max_queued_events=32768
```

Aplique as alterações:

```bash
sudo sysctl --system
```

**Confirmar:**

```bash
cat /proc/sys/fs/inotify/max_user_watches
```

---

### Ícone de engrenagem/catraca duplicado no Ubuntu Dock (StartupWMClass)

**Problema:** Ao fixar um atalho na barra lateral do Ubuntu (GNOME Dash / Ubuntu Dock) e abrir o aplicativo, o ícone fixado não exibe o ponto azul de execução e um segundo ícone genérico com formato de engrenagem/catraca cinza é gerado no final da barra.

**Causa:** O gerenciador de janelas do GNOME associa a janela em execução ao seu respectivo lançador `.desktop` através da propriedade `WM_CLASS`. Se o arquivo `.desktop` não declarar explicitamente a diretiva `StartupWMClass`, o sistema não consegue vincular a janela aberta ao ícone fixado e cria um inicializador temporário com o ícone genérico de ferramenta/engrenagem.

**Como descobrir a classe da janela (`wmclass` / `app_id`):**

1. Pressione `Alt + F2`.
2. Digite `lg` e pressione `Enter` para abrir o *Looking Glass* do GNOME.
3. Clique na aba **Windows** e localize o aplicativo aberto na lista para ver o campo **`wmclass`** (ou `app_id`).
4. Pressione `Esc` (ou clique no `X` no canto superior direito) para fechar o Looking Glass.

**Solução 1 — Atualizar o arquivo `.desktop` no terminal:**

Adicione o parâmetro `StartupWMClass` com o valor obtido no arquivo correspondente em `~/.local/share/applications/`:

Exemplo para **Antigravity IDE**:

```ini
[Desktop Entry]
Name=AntigravityIDE
Type=Application
Icon=/home/data/.var/app/io.github.fabrialberio.pinapp/data/user-icons/pinned-app.svg
Exec=/home/data/Documents/AntigravityIDE/antigravity-ide --no-sandbox %F
StartupWMClass=antigravity-ide
Terminal=false
```

Exemplo para **Antigravity** (Standalone):

```ini
[Desktop Entry]
Name=Antigravity
Type=Application
Icon=/home/data/.var/app/io.github.fabrialberio.pinapp/data/user-icons/pinned-app-1.svg
Exec=/home/data/Documents/Antigravity/Antigravity-x64/antigravity --no-sandbox %U
StartupWMClass=antigravity
Terminal=false
```

Atualize o banco de dados de atalhos do sistema:

```bash
update-desktop-database ~/.local/share/applications/
```

**Solução 2 — Configurar diretamente pelo PinApp:**

1. Abra o **PinApp** e selecione o aplicativo desejado.
2. Clique no botão **`+ Add Key`** na parte inferior.
3. No campo do nome da chave, preencha: `StartupWMClass`.
4. No campo do valor, informe a classe da janela (exemplo: `antigravity-ide` ou `antigravity`).
5. Salve as alterações.

---

### Stremio travando/congelando a interface (UI) no Linux (NVIDIA + Wayland)

> ⭐ **IMPORTANTE / TESTADO E FUNCIONANDO:**  
> A última configuração testada que funcionou perfeitamente e resolveu em definitivo o congelamento do Stremio foi a aplicação combinada dos overrides abaixo (desativando o renderizador DMA-BUF do WebKit, forçando o renderizador OpenGL no GTK e utilizando o backend X11).

**Problema:** Ao usar o aplicativo do Stremio no Linux (versão Flatpak com GTK4 / `stremio-linux-shell`) em placas de vídeo NVIDIA sob sessão Wayland, ao fazer rolagem rápida (*scroll*) pelas listas de filmes, séries e animes, a interface gráfica congela por completo e deixa de responder a qualquer clique ou atalho de teclado (embora o áudio/vídeo continue rodando em segundo plano). No terminal ou nos logs, é registrado o erro:

```text
ERROR stremio_linux_shell::app::webview: Failed to send message: TypeError: undefined is not a function
```

**Causa:** Conflito e *deadlock* de sincronização gráfica entre o driver proprietário da NVIDIA e o motor WebKitGTK/GTK4 com o renderizador DMA-BUF e o renderizador padrão de cenas do GTK4 (`ngl`/`vulkan`) durante a rolagem contínua de páginas pesadas na webview.

**Solução — Aplicar overrides permanentes no Flatpak:**

Execute no terminal:

```bash
flatpak override --user --env=WEBKIT_DISABLE_DMABUF_RENDERER=1 --env=GSK_RENDERER=gl com.stremio.Stremio
flatpak override --user --env=GDK_BACKEND=x11 com.stremio.Stremio
```

*(Ou em comando único combinando todas as variáveis):*

```bash
flatpak override --user --env=WEBKIT_DISABLE_DMABUF_RENDERER=1 --env=GSK_RENDERER=gl --env=GDK_BACKEND=x11 com.stremio.Stremio
```

**O que cada variável faz:**
- `WEBKIT_DISABLE_DMABUF_RENDERER=1`: Desativa o renderizador DMA-BUF do WebKitGTK que trava com a GPU da NVIDIA ao rolar a página.
- `GSK_RENDERER=gl`: Força o GTK4 a utilizar o renderizador OpenGL clássico e estável da NVIDIA em vez de renderizadores instáveis.
- `GDK_BACKEND=x11`: Executa a interface sobre o XWayland (X11), eliminando incompatibilidades do compositor Wayland com o WebKitGTK e a GPU NVIDIA.

**Testar e reiniciar:**

Feche a instância travada e abra o Stremio novamente:

```bash
pkill -9 stremio
flatpak run com.stremio.Stremio
```

---

### Waydroid com janela piscando em loop e alto consumo de CPU (NVIDIA)

**Problema:** A janela do Waydroid abre e fica piscando continuamente sem carregar a interface de fato, enquanto o processo `com.android.settings` (parte do Android) consome processador excessivamente em looping.

**Causa:** Incompatibilidade gráfica em sistemas com placa de vídeo NVIDIA utilizando driver proprietário sob Wayland. O Waydroid tenta utilizar aceleração de GPU para desenhar a tela, mas o driver proprietário não possui compatibilidade com o pipeline gráfico utilizado pelo Android (Mesa/GBM). Como resultado, o sistema entra em um ciclo ininterrupto de falhas ao tentar renderizar a interface.

**Solução:** Forçar o Waydroid a desativar a renderização por GPU e processar a interface via CPU utilizando o renderizador por software SwiftShader.

1. Pare a sessão ativa do Waydroid:

```bash
waydroid session stop
```

2. Edite o arquivo de propriedades base do Waydroid:

```bash
sudo nano /var/lib/waydroid/waydroid_base.prop
```

3. Adicione a seguinte linha no final do arquivo:

```text
ro.waydroid.software_rendering=1
```

*(No nano, salve com `Ctrl+O`, tecle `Enter` e saia com `Ctrl+X`)*.

4. Reinicie o container do zero e inicie a sessão:

```bash
sudo systemctl restart waydroid-container
waydroid session start
```

Aguarde até surgir a mensagem:

```text
Android with user 0 is ready
```

5. Em outro terminal, abra a interface gráfica:

```bash
waydroid show-full-ui
```

**Resultado:** A janela abre e funciona normalmente. Como todo o processamento gráfico é feito via CPU em vez de GPU, o desempenho é mais limitado, sendo indicado para tarefas leves e menos recomendado para jogos pesados ou gráficos 3D exigentes.
