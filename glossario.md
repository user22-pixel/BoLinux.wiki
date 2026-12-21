# Glossário

Termos usados na documentação e no sistema BoLinux.

## Do BoLinux

| Termo | Significado |
| --- | --- |
| **BoLinux** | A distribuição: kernel Linux com configuração própria + sistema raiz construído do zero. |
| **bolsh** | Shell interativo do BoLinux, em espaço de usuário, com histórico (↑/↓) e edição de linha (←/→, Home/End, Delete). |
| **Histórico de comandos** | Últimos comandos executados, acessíveis com as setas ↑/↓ no `bolsh`. |
| **sergra** | Servidor gráfico do BoLinux; abre a janela com o `bolsh` dentro. |
| **boinstall** | Instalador do BoLinux no disco. |
| **bop** | Comando do shell para listar e instalar pacotes. |
| **`.bib`** | Extensão própria das bibliotecas do BoLinux (objetos ELF compartilhados). |
| **`.bop`** | Formato de pacote do BoLinux. |
| **`/bib`** | Diretório das bibliotecas do sistema na imagem. |
| **`/dis`** | Ponto de montagem do `devtmpfs` (dispositivos), no lugar de `/dev`. |
| **`/info`** | Ponto de montagem do `procfs` (processos e kernel), no lugar de `/proc`. |
| **`/iniciar`** | O init (PID 1) do BoLinux. |
| **`/programas`** | Diretório dos executáveis (`bolsh`, `sergra`, `boinstall`). |
| **`/configuracoes`** | Diretório das configurações do sistema (usuários, rede, catálogo...). |
| **`/inicio/vmlinuz`** | O kernel dentro da imagem. |
| **carregador.bib** | O carregador dinâmico do sistema (`ld.so`). |
| **Bolsh** vs **bolsh** | O nome do shell é sempre grafado minúsculo na documentação. |

## De Linux em geral

| Termo | Significado |
| --- | --- |
| **Kernel** | O núcleo do sistema operacional; no BoLinux, o Linux 7.3.9 com configuração própria. |
| **PID 1** | O primeiro processo do sistema (init); no BoLinux, o `/iniciar`. |
| **Init** | Programa que inicializa o sistema e abre os terminais. |
| **Initramfs** | Sistema de arquivos temporário carregado antes da raiz real; o BoLinux não usa. |
| **Raiz (`/`)** | Sistema de arquivos principal montado pelo kernel no boot. |
| **rootfs** | A raiz inicial; no BoLinux é o UltraFS da imagem (ou da partição instalada). |
| **Montar (`mount`)** | Anexar um sistema de arquivos a um diretório. |
| **`devtmpfs`** | Sistema de arquivos com os dispositivos criados pelo kernel (`/dis`). |
| **`devpts`** | Sistema de arquivos dos pseudo-terminais (`/dis/pts`). |
| **`procfs`** | Sistema de arquivos com informações de processos e kernel (`/info`). |
| **`sysfs`** | Sistema de arquivos de dispositivos do kernel; habilitado (USB) mas não montado. |
| **`tmpfs`** | Sistema de arquivos em memória RAM; usado como raiz no modo ao vivo. |
| **Rolagem (scrollback)** | Voltar no texto já exibido: roda do mouse ou Shift+Page Up no console de texto, roda/Page Up/barra na janela do `sergra`. |
| **uinput** | Dispositivo do kernel para criar dispositivos de entrada virtuais (o `rodamouse` injeta teclas por ele). |
| **`pivot_root`** | Chamada de sistema que troca a raiz em execução; usada ao copiar o sistema para a RAM. |
| **Modo ao vivo** | Rodar a partir da imagem, com o sistema na RAM e a imagem intocada. |
| **Sistema instalado** | Rodar a partir da partição do disco, com alterações persistentes. |
| **FAT** | Sistema de arquivos convencional; o BoLinux não o usa - nem o bootloader. |
| **AHCI / SATA** | Controlador de disco SATA; o AHCI é o modo padrão da VirtualBox. |
| **GPT** | Tabela de partições usada pelo BoLinux (padrão UEFI), com cópia de reserva no fim do disco. |
| **MBR protetora** | Primeiro setor do disco na GPT: uma entrada 0xEE cobrindo o disco, exigida pela especificação (sem código de boot). |
| **ESP** | Partição EFI System (FAT) onde o firmware procura o bootloader (`/EFI/BOOT/BOOTX64.EFI`). |
| **UEFI** | Firmware de inicialização usado pelo BoLinux (via OVMF no QEMU). |
| **SYSLINUX** | Bootloader clássico cuja aparência de menu o BoIniciar reproduz; não é usado pelo BoLinux. |
| **BoIniciar** | Bootloader próprio do BoLinux, UEFI, que lê o kernel do UltraFS. |
| **`bzImage`** | Kernel comprimido gerado pela compilação do Linux. |
| **`vmlinuz`** | Nome do arquivo do kernel na imagem (`/inicio/vmlinuz`). |
| **Fragmento do kernel** | Arquivo com pedaços de configuração mesclados sobre o `tinyconfig`. |
| **`tinyconfig`** | Configuração mínima do kernel (`make tinyconfig`). |
| **`menuconfig`** | Interface interativa para editar a configuração do kernel. |
| **Módulo do kernel** | Driver carregável em tempo de execução; o BoLinux não tem (tudo embutido). |
| **`uname -r`** | Mostra a versão do kernel em execução (`7.3.9-BoLinux`). |
| **ELF** | Formato dos executáveis e bibliotecas; os programas do BoLinux são ELF dinâmicos. |
| **rpath** | Caminho de bibliotecas gravado no executável (`/bib` no BoLinux). |
| **`LD_LIBRARY_PATH`** | Variável de ambiente com caminhos extras de bibliotecas. |
| **`ld.so` / carregador dinâmico** | Programa que carrega bibliotecas em tempo de execução. |
| **`soname`** | Nome interno de uma biblioteca compartilhada. |
| **ABI** | Interface binária entre programas e bibliotecas. |

## Gráfico e terminal

| Termo | Significado |
| --- | --- |
| **GOP** | Protocolo gráfico do firmware UEFI: a tela do console e do `sergra` (`/dev/fb0`). |
| **Framebuffer** | Área de memória que representa a tela; o `sergra` desenha nela via `/dev/fb0`. |
| **`KD_GRAPHICS` / `KD_TEXT`** | Modos do console: gráfico (o kernel não desenha na tela) e texto (o kernel redesenha do buffer). |
| **Pty** | Par de pseudo-terminais (mestre/escravo) que simula um terminal para o `bolsh` da janela. |
| **`ptmx` / `pts`** | Mestre dos pseudo-terminais (`/dis/ptmx`) e diretório das escravas (`/dis/pts`). |
| **`TIOCSCTTY` / `setsid`** | Torna o pty o terminal de controle da sessão do shell. |
| **`TIOCSWINSZ`** | Ajusta o tamanho do terminal quando a janela muda. |
| **Modo bruto** | Terminal sem processamento de linha: cada tecla chega direto ao programa. |
| **`K_MEDIUMRAW`** | Modo de teclado que entrega keycodes do kernel. |
| **UTF-8** | Codificação do console do BoLinux. |
| **`GIO_UNIMAP`** | Tabela Unicode → glifo do console, usada pelo `sergra`. |
| **`KDFONTOP`** | Interface do kernel para obter a fonte do console. |

## Rede e pacotes

| Termo | Significado |
| --- | --- |
| **DHCP** | Protocolo que entrega endereço IP automaticamente no boot. |
| **DNS** | Serviço que traduz nomes em endereços IP (`/configuracoes/rede`). |
| **HTTP / HTTPS** | Protocolo da web; HTTPS usa TLS (OpenSSL no BoLinux). |
| **TLS** | Camada de criptografia do HTTPS. |
| **Repositório** | Endereço com índice e pacotes (catálogo em `/configuracoes/catalogo.bop`). |
| **Índice (`indice.bop`)** | Lista assinada dos pacotes do repositório. |
| **Ed25519** | Algoritmo de assinatura digital usado no índice. |
| **SHA-256** | Hash criptográfico usado para verificar pacotes e arquivos. |
| `Range` | Cabeçalho HTTP usado para retomar downloads interrompidos (`.parte`). |

## Ferramentas e ambiente

| Termo | Significado |
| --- | --- |
| **QEMU** | Emulador usado para rodar o BoLinux (`qemu-system-x86_64`). |
| **VirtualBox** | Hipervisor da Oracle; roda o BoLinux com disco IDE ou SATA (AHCI) e firmware UEFI. |
| **Limbo PC Emulator** | Emulador de PC para Android baseado no QEMU. |
| **VDI** | Formato de disco virtual da VirtualBox (`VBoxManage convertfromraw ... --format VDI`). |
| **SeaBIOS** | Firmware BIOS padrão do QEMU; o BoLinux usa o OVMF (UEFI). |
| **`rodar.sh`** | Script que executa a imagem no QEMU. |
| **`compilar.sh`** | Script que compila tudo e gera o `BoLinux.img`. |
| **`UltraFS`** | Sistema de arquivos próprio do BoLinux (assinatura `ULTRAFS`, journal, CRC32C, extensões). |
| **`BoLinux.img`** | Imagem ao vivo gerada na compilação: um único volume UltraFS no tamanho exato. |
| **`disco-instalacao.img`** | Segundo disco do QEMU (1 GiB), persistente, para testar o instalador. |
| **`objcopy`** | Converte o ELF ligado do BoIniciar em imagem PE/COFF da UEFI. |

