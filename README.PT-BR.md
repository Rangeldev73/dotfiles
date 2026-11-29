# dotfiles

[🇺🇸 English](README.md)

Minha configuração de Arch Linux + Hyprland para o notebook Lenovo LOQ 15IRX9 (Intel i5-13450HX + RTX 4050), mantida reproduzível: cada arquivo de configuração fica aqui como um pacote do GNU Stow, e um script de bootstrap transforma uma instalação limpa do Arch exatamente neste sistema: pacotes, dotfiles, arquivos de sistema e serviços. Testado primeiro numa VM do VirtualBox e depois instalado no hardware real.

Cada decisão por trás dele (layout do disco, criptografia, GPU, energia, tema) está registrada com o motivo em [`bootstrap/notes/`](bootstrap/notes/), para que a máquina possa ser reconstruída, ou entendida, sem adivinhação.

![Desktop com Waybar e wallpaper](assets/desktop.png)

![Vitrine (Super+D): fastfetch, relógio, btop, cmatrix e cava](assets/showcase.png)

## Destaques

- **Bootstrap reproduzível.** O [`bootstrap/install.sh`](bootstrap/install.sh) instala as listas de pacotes, compila o `yay` para o AUR, cria os links de todos os pacotes do Stow, copia arquivos de sistema para `/` e habilita os serviços. Pode ser rodado mais de uma vez, tem modo `--dry-run`, detecta o perfil da máquina pelo hostname (`loq` ou `vm`) e move qualquer configuração existente que bloquearia um link para `~/.dotfiles-backup/<data-hora>/`, em vez de sobrescrever.
- **Disco criptografado e protegido por snapshots.** LUKS2 + Btrfs com subvolumes separados (`@`, `@home`, `@log`, `@pkg`, `@snapshots`, `@swap`, `@docker`, `@containerd`), snapshots do Snapper + snap-pac a cada transação do pacman e um hook do pacman que copia o `/boot` (FAT32, fora do Btrfs) para dentro do subvolume raiz, de forma que cada snapshot carrega o kernel correspondente.
- **Hibernação** num swapfile de 20 GiB em subvolume próprio, retomada pelo systemd (sem parâmetros `resume=` no kernel).
- **Gráficos híbridos de forma deliberada.** O Hyprland roda só na iGPU Intel (nomes fixos `/dev/dri/intel-igpu` / `nvidia-dgpu` via regra udev); a RTX 4050 (`nvidia-open`) é usada sob demanda com `prime-run` no Godot e no Steam/Proton.
- **Cuidado com a bateria.** Perfis do TLP (balanced na tomada, low-power na bateria) com modo de conservação da bateria; o hypridle escurece, bloqueia, apaga a tela e só suspende quando está na bateria.
- **Configuração por máquina.** O `hyprland.lua` carrega `machines/<hostname>.lua` para escala do monitor e escolha de GPU, com `default.lua` como fallback.
- **Um tema consistente.** Paleta GitHub Dark (Primer) com destaque ciano-gelo (`#7dcfff`) e JetBrains Mono Nerd Font em Hyprland, Waybar, Rofi, kitty, swaync, hyprlock, GTK 3/4, btop, cava e VS Code.
- **Nenhum segredo no git.** O pacote `ssh` guarda só o `~/.ssh/config`; chaves e `known_hosts` são ignorados. Chrome, VS Code e Claude Desktop guardam credenciais no gnome-keyring via `--password-store=gnome-libsecret`.

## Stack

| Área | Escolha |
|---|---|
| Distro / kernel | Arch Linux, `linux`, `intel-ucode` |
| Boot | systemd-boot, initramfs baseado em systemd (`sd-encrypt`, `sd-vconsole`), autologin no tty1 protegido pelo LUKS |
| Disco | LUKS2 (senha), Btrfs (`zstd:1`), Snapper + snap-pac |
| Compositor | Hyprland (config em Lua), hyprpaper, hypridle, hyprlock, hyprpolkitagent |
| Barra / lançador / notificações | Waybar, Rofi, swaync |
| Terminal / shell | kitty, bash, Starship |
| GPU | Intel (Mesa, `vulkan-intel`) + NVIDIA (`nvidia-open`, `nvidia-prime`) |
| Energia | TLP |
| Áudio | PipeWire + WirePlumber |
| Tema | `adw-gtk3-dark`, Papirus-Dark, Bibata-Modern-Ice, JetBrains Mono Nerd Font |
| Ferramentas de dev | JDK 25 + 21, Maven, Docker (ativado por socket), C/C++, Python + uv, Node LTS, .NET, Godot (C#) |

## Estrutura do repositório

Toda pasta de primeiro nível, exceto `bootstrap/` e `assets/` (prints do README), é um pacote do Stow: o conteúdo espelha o `$HOME`.

```
hypr/       Hyprland (hyprland.lua, theme.lua, machines/), hyprpaper, hypridle, hyprlock, scripts
waybar/     barra, estilos, menu de energia
rofi/       lançador de apps em dois painéis + tema de lista (histórico da área de transferência)
swaync/     central de notificações
kitty/      terminal, cores, sessão da vitrine
gtk/        configurações e CSS do GTK 3/4
starship/   prompt
bash/       .bashrc, .bash_profile (inicia o Hyprland no tty1)
btop/ cava/ fastfetch/   monitor, visualizador, info do sistema (com tema)
vscode/     settings.json + flags de Wayland
chrome/ claude/          flags de Wayland e do cofre de senhas
ssh/        só o ~/.ssh/config

bootstrap/
  install.sh          script pós-instalação
  pkgs-*.txt          listas de pacotes: common, dev, aur, loq, vm
  files/              arquivos de sistema para todas as máquinas (copiados para /)
  files-loq/          arquivos de sistema só do LOQ: mkinitcpio, TLP, regras udev
  notes/              guia de instalação, decisões de design, testes, atalhos
```

## Instalação

Disco, LUKS, bootloader e `fstab` são passos manuais a partir da ISO, documentados em [`bootstrap/notes/loq-install.md`](bootstrap/notes/loq-install.md) (em inglês). Depois do primeiro boot, num TTY (fora do Hyprland) e como usuário normal:

```bash
git clone https://github.com/Rangeldev73/dotfiles.git ~/dotfiles
cd ~/dotfiles
bash bootstrap/install.sh --dry-run   # mostra todas as ações antes
bash bootstrap/install.sh             # perfil escolhido pelo hostname, ou passe loq | vm
```

A configuração inicial do Snapper também é manual: [`bootstrap/notes/snapper.md`](bootstrap/notes/snapper.md).

Para criar ou refazer os links de um único pacote depois de editá-lo (arquivo novo num pacote também exige isso):

```bash
stow --no-folding -R -v -d ~/dotfiles -t ~ hypr
```

## Atalhos

Os essenciais (`Super` = tecla Windows). Cola completa: [`bootstrap/notes/keybinds.md`](bootstrap/notes/keybinds.md).

| Teclas | Ação |
|---|---|
| `Super+Q` | Terminal (kitty) |
| `Super+R` | Lançador de apps (Rofi) |
| `Super+E` | Gerenciador de arquivos (Thunar) |
| `Super+C` | Fechar janela |
| `Super+L` | Bloquear a tela |
| `Super+D` | Vitrine (fastfetch, btop, relógio, cmatrix, cava) |
| `Super+Shift+V` | Histórico da área de transferência |
| `Super+1..0` / `Super+Shift+1..0` | Ir para / mover janela para o workspace |
| `Print` / `Shift+Print` | Captura de uma área / da tela inteira |

## Notas que vale a pena ler

As notas estão em inglês.

| Arquivo | O que cobre |
|---|---|
| [`loq-design.md`](bootstrap/notes/loq-design.md) | Decisões de disco, criptografia, boot e hibernação, e o porquê |
| [`loq-install.md`](bootstrap/notes/loq-install.md) | Instalação passo a passo a partir da ISO |
| [`loq-first-boot-tests.md`](bootstrap/notes/loq-first-boot-tests.md) | O que foi verificado depois do primeiro boot |
| [`loq-hardware.md`](bootstrap/notes/loq-hardware.md) | Dados do hardware coletados na ISO |
| [`loq-dev-tools.md`](bootstrap/notes/loq-dev-tools.md) | Java, Docker, .NET, Godot, Steam |
| [`loq-visual.md`](bootstrap/notes/loq-visual.md) | Cada decisão do tema, incluindo ajustes de apps fora do git (IntelliJ, Godot, Chrome) |

## Limitações conhecidas / pendências

- Feito para um notebook específico. Outras máquinas caem no fallback `default.lua`, mas os arquivos de sistema de `files-loq/` e o `pkgs-loq.txt` são só do LOQ.
- A RTX 4050 não desliga sozinha (RTD3 não está disponível neste modelo); para a bateria durar o máximo, a dGPU é desativada na BIOS (UMA Graphics).
- Secure Boot desligado e LUKS desbloqueado só por senha; `sbctl` e desbloqueio por TPM são passos possíveis no futuro.
- O systemd-boot não tem menu para dar boot num snapshot: um rollback completo é feito pelo pendrive de instalação.
- Monitor externo no HDMI (provavelmente ligado à GPU NVIDIA) ainda não testado.
- O wallpaper fica fora do repositório (link `~/Pictures/Wallpapers/current`).
