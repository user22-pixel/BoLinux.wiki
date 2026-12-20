# Arquitetura do BoLinux v0.2

## Visão geral

O BoLinux é uma distribuição Linux independente, mínima e modular. Ela
usa um kernel Linux compilado especificamente para o projeto e um
sistema raiz no UltraFS (o sistema de arquivos próprio do BoLinux),
armazenado diretamente em `BoLinux.img` em diretórios e arquivos comuns.

```
 Firmware (UEFI/OVMF)
        │
        ▼
 BoIniciar (UEFI) ─────── menu "BoLinux v0.2 Build 0.11.2026"
        │                 lê /inicio/vmlinuz do UltraFS
        ▼
 Kernel Linux 7.3.9-BoLinux
        │  monta o UltraFS (ao vivo: /dev/sda; instalado: PARTUUID) como raiz
        │  configura a rede por DHCP (ip=dhcp)
        │  executa init=/iniciar
        ▼
 /iniciar  (PID 1)
        │  monta /dis e /info
        │  exibe "BoLinux v0.2 Build 0.11.2026"
        │  abre terminais em tty1 e ttyS0
        ▼
 /programas/bolsh  (shell interativo, um por terminal)
```

## Componentes

### Bootloader: BoIniciar

- Bootloader próprio do BoLinux (`BoIniciar/`), escrito do zero em C sobre
  UEFI x86-64 - sem SYSLINUX e sem outro bootloader.
- O firmware UEFI (OVMF no QEMU) carrega `BoIniciar.efi`; no QEMU ele é
  entregue pelo mecanismo de kernel (`-kernel`, via fw_cfg). Em hardware
  real, ou no disco instalado, é carregado da ESP como
  `/EFI/BOOT/BOOTX64.EFI` (o instalador grava a ESP; sem entrada NVRAM).
- O BoIniciar localiza o volume UltraFS pelos protocolos de bloco da UEFI,
  monta-o somente para leitura e lê o kernel diretamente dele.
- Quando o UltraFS está numa partição, o BoIniciar lê o número/GUID do
  caminho de dispositivo UEFI e troca o `root=` da linha de comando por
  `root=PARTUUID=...`: o kernel acha a raiz em qualquer disco (SATA, USB,
  NVMe) e em qualquer ordem de enumeração.
- O menu reproduz a aparência do menu clássico do SYSLINUX (caixa azul,
  título em ciano, barra de seleção branca e contagem regressiva) e exibe o
  título `BoLinux` e a entrada visível `BoLinux v0.2 Build 0.11.2026`.
- A entrada visível é apenas informativa e desativada: Enter não inicia
  nada. A entrada real é oculta e iniciada ao fim da contagem de 3
  segundos, que é absoluta: nenhuma tecla a cancela.
- Esc e Tab não têm efeito (sem prompt de boot e sem edição da linha).
- A saída do menu usa o framebuffer da UEFI (GOP) e, quando não há saída
  gráfica, a serial em modo texto ANSI (`tela = texto` na configuração).
- A configuração fica em `/inicio/boiniciar.conf`, dentro do UltraFS:
  `bootloader/boiniciar/boiniciar.conf` é copiado para lá na compilação.

### Kernel: Linux 7.3.9-BoLinux

- Compilado a partir de `linux-7.3.9/`, sem modificar o código-fonte.
- Configuração mínima (`tinyconfig` + `kernel/bolinux.fragmento`).
- Sem módulos: tudo o que é necessário está embutido no `bzImage`.
- `CONFIG_LOCALVERSION="-BoLinux"` adiciona a identidade ao nome do
  kernel (`uname -r` → `7.3.9-BoLinux`).
- Console serial 8250 e console de vídeo VT/VGA habilitados.
- ACPI habilitado para desligar e reiniciar.
- Rede TCP/IP embutida (`CONFIG_NET`, `CONFIG_INET`), com endereço
  configurado no boot por DHCP (`ip=dhcp`, `CONFIG_IP_PNP_DHCP`), placas
  comuns (e1000, e1000e, 8139too, virtio-net) e sem módulos.

### Sistema raiz: UltraFS (ao vivo) ou disco instalado

- Árvore montada em `build/arvore/` e gravada no UltraFS dentro do
  `BoLinux.img`, diretamente acessível e editável, sem empacotamento ou
  compactação.
- O kernel monta o UltraFS como raiz (`root=/dev/sda` ao vivo ou
  `root=PARTUUID=...` instalado, `rootfstype=ultrafs`), sem initramfs.
- **Modo ao vivo (`BoLinux.img`):** o `/iniciar` copia toda a árvore para
  um `tmpfs` e troca a raiz para a memória RAM (`pivot_root`). A imagem
  original fica montada somente leitura em `/imagem`. Nada é gravado no
  disco e as alterações somem ao reiniciar.
- **Sistema instalado:** a raiz é a segunda partição do disco (a primeira é
  a ESP), localizada por `PARTUUID`; o `/iniciar` remonta a partição em
  leitura e escrita e as alterações persistem entre reinicializações.
- Estrutura:

  ```
  /iniciar
  /programas/bolsh
  /programas/sergra
  /programas/boinstall
  /bib/carregador.bib
  /bib/libc.so.6
  /bib/libbo.bib
  /bib/libterminal.bib
  /bib/libgrafica.bib
  /bib/libdisco.bib
  /bib/libbolsh.bib
  /bib/librede.bib
  /bib/libpacote.bib
  /configuracoes/usuarios
  /configuracoes/rede
  /inicio/vmlinuz
  ```

### Init: `/iniciar` (PID 1)

Implementado em `sistema/init/init.c` e executado com `init=/iniciar`:

- escolhe o modo de execução pela raiz: se é uma partição do disco, o
  sistema está instalado (remonta em leitura e escrita); se é o disco
  inteiro, está ao vivo e é copiado para a RAM;
- monta `devtmpfs` e `proc` em `/dis` e `/info` (o `/dev` criado pelo kernel
  no boot é movido para `/dis`);
- no modo ao vivo, monta o `tmpfs` em `/memoria`, copia a árvore do
  sistema, troca a raiz com `pivot_root` e deixa a imagem original em
  `/imagem` somente leitura;
- define o hostname como `BoLinux`;
- exibe a identificação da distribuição;
- abre um shell em cada terminal disponível (`/dis/tty1` e `/dis/ttyS0`);
- descarta teclas digitadas antes do shell iniciar (`tcflush`), para o
  teclado só responder dentro do `bolsh`;
- recolhe processos encerrados e reabre o terminal (comportamento de
  getty);
- usa o console herdado como fallback se nenhum terminal dedicado
  existir.

### Auxiliar: `rodamouse`

Implementado em `sistema/rodamouse/` e iniciado pelo init em segundo plano:

- lê a roda do mouse em `/dis/input/mice` (modo IMPS/2 do `mousedev`),
  limitada a uma rolagem a cada 200 ms;
- cria um teclado virtual em `/dis/uinput` e injeta `Shift+Page Up/Down`,
  acionando o scrollback nativo do console de texto;
- fica inativo quando o `sergra` está aberto (teclado em modo bruto), pois
  a janela trata a roda diretamente.

### Shell: `bolsh`

Implementado em `sistema/bolsh/` e executado em espaço de usuário,
totalmente separado do kernel: o init o inicia pela chamada de sistema
`execve` e toda a comunicação com o kernel acontece por chamadas de
sistema (`read`, `write`, `fork`, `execve`, `waitpid`...).

- laço de leitura de linha com prompt `BoLinux:<diretório>#`, histórico
  (setas ↑/↓) e edição com cursor de texto (setas ←/→, Home/End, Delete);
- limpa a tela ao iniciar e reexibe a identificação da distribuição;
- 7 comandos internos (`ajuda`, `limpar`, `desligar`, `reiniciar`,
  `sergra`, `boinstall`, `bop`), cada um em seu próprio arquivo em
  `comandos/`;
- apenas nomes em português, sem atalhos em inglês;
- a tabela e os comandos internos ficam em `/bib/libbolsh.bib`;
- não há pipes, redirecionamento nem expansão de variáveis nesta versão.

### Biblioteca do sistema: `/bib`

- `libbo.bib`: identidade da distribuição (`versao.c`).
- `libterminal.bib`: modo bruto e leitura de teclas (usada pelo
  `boinstall` e pelo `sergra`).
- `libgrafica.bib`: modo gráfico VGA/Bochs VBE (usada pelo `sergra`).
- `libdisco.bib`: discos, MBR e partições (usada pelo `boinstall` e pelo
  comando `boinstall` do shell).
- `libbolsh.bib`: tabela e comandos internos do shell.
- `librede.bib`: rede em espaço de usuário - endereço local, resolução de
  nomes (DNS pelo servidor de `/configuracoes/rede`), cliente HTTP e HTTPS
  (TLS do OpenSSL, com os certificados de `/configuracoes`).
- `libpacote.bib`: suporte ao formato de pacote `.bop` - leitura do
  manifesto, SHA-256, extração com verificação de integridade e validação
  de assinaturas Ed25519.
- A extensão `.bib` é própria do BoLinux (biblioteca).
- Os programas são ligados dinamicamente: o carregador `/bib/carregador.bib`
  carrega as bibliotecas `.bib` em tempo de execução (a `libc.so.6` é a
  biblioteca C do upstream e mantém o nome original).

### Rede e pacotes

- O kernel sobe com a pilha TCP/IP e recebe endereço por DHCP
  (`ip=dhcp` na linha de comando), usando a placa de rede do QEMU
  (`-nic user,model=e1000`).
- `librede.bib` usa essa pilha em espaço de usuário: descobre o IPv4
  local, resolve nomes pelo DNS de `/configuracoes/rede` e faz GET HTTP e
  HTTPS (com verificação de certificado).
- `libpacote.bib` dá ao sistema o suporte a `.bop`: lê o manifesto,
  calcula SHA-256, confere assinaturas Ed25519 e extrai o conteúdo
  conferindo cada arquivo.
- O comando `bop` do shell usa essas bibliotecas e os repositórios do
  catálogo (`/configuracoes/catalogo.bop`): `bop listar` baixa o
  índice assinado pela internet para `/cache`, confere a assinatura com a
  chave pública e lista os pacotes; `bop instalar <n>` baixa o pacote,
  confere o hash contra o índice e instala (com confirmação s/n).
- Download retomável: o que foi baixado fica em `<arquivo>.parte` e a
  próxima tentativa pede só o restante (`Range`), com novas tentativas em
  caso de queda de conexão.
- Nenhum pacote fica embutido na imagem: tudo vem do repositório online.

### Servidor gráfico: `sergra`

O comando `sergra` do `bolsh` (`comandos/sergra.c`) inicia o programa
separado `/programas/sergra` (`fork` + `exec` + `waitpid`) e só aceita a
forma `sergra -bolsh`; sem o argumento ele mostra o uso. Dentro da própria
janela o comando deixa de existir: o `sergra` define `SERGRA_ATIVO` no
ambiente do `bolsh` da janela, o comando recusa abrir outro e o `ajuda`
nem o lista. O contrário vale para o comando `sair`: ele só existe dentro
da janela, onde pede ao `sergra` (processo pai) que encerre - o `sergra`
trata o sinal, fecha o pty e restaura o console de texto.

O programa é implementado em `sistema/sergra/` (`sergra.c`, `emulador.c`
e `fonte.c`):

- sai do modo texto e liga o modo gráfico pelo Bochs VBE (interface
  programável da placa VGA do QEMU), em 1366×768×32;
- o QEMU alinha a largura em múltiplos de 8, então a tela efetiva fica
  1360×768;
- a área gráfica é posicionada depois dos primeiros 256 KB da memória de
  vídeo (`Y_OFFSET`), onde ficam o texto e as fontes do console - assim o
  console de texto nunca é apagado;
- desenha uma janela (moldura, barra de título com botão de fechar X e
  área de texto) com o `bolsh` rodando dentro, em um pseudo-terminal
  (pty): o `sergra` abre `/dis/ptmx`, o init monta o devpts em `/dis/pts`
  e a escrava é aberta por `TIOCGPTPEER`; o `bolsh` é iniciado com
  `setsid` + `TIOCSCTTY`, como em um terminal de verdade (eco, backspace,
  Ctrl+C, setas);
- a janela é o módulo comum `janela.c`, reutilizável por futuros programas
  gráficos: o dono informa título, conteúdo (callback de desenho) e o que
  fazer ao fechar. O botão X da janela do bolsh pergunta antes de
  encerrar (diálogo de confirmação Sim/Não) e o console de texto volta
  intacto;
- a saída do `bolsh` é interpretada por um emulador de terminal
  (`emulador.c`: grade com histórico, rolagem, `\n`, `\r`, `\b`, `\t` e
  sequências `ESC [ ...` de posicionamento e apagamento); o texto é
  UTF-8 (o console do BoLinux é UTF-8), então o emulador decodifica os
  code points Unicode - inclusive quando um caractere chega dividido
  entre duas leituras - e o `sergra` converte cada code point no glifo da
  fonte pela tabela do próprio console (`GIO_UNIMAP`), desenhado com a
  fonte 8x16 (`fonte.c`, obtida por `KDFONTOP`, com leitura do plano 2 da
  memória VGA como reserva);
- o teclado chega no modo `K_MEDIUMRAW` (keycodes do kernel, com o bit
  `0x80` no soltar), é traduzido para ASCII e sequências de terminal
  (teclado US, com Shift, Caps Lock, Ctrl e setas) e escrito no pty;
- a janela é desenhada de forma incremental: cada célula de texto é
  redesenhada apenas quando muda, as margens em volta da grade são
  limpas em vez da área interna inteira e, ao mover/redimensionar, só as
  sobras da área antiga são apagadas e o redesenho é agrupado por lote de
  pacotes do mouse - nada pisca;
- a janela pode ser movida arrastando a barra de título e redimensionada
  arrastando a alça do canto inferior direito; ao redimensionar, o
  emulador e o tamanho do pty (`TIOCSWINSZ`) acompanham;
- barra de rolagem automática no canto direito do terminal: aparece só
  quando o histórico passa da área visível, com a alça proporcional ao
  conteúdo; a roda do mouse (modo IMPS/2 do `mousedev`) e Page Up/Page
  Down rolam o histórico, e a janela volta a acompanhar a saída ao
  descer até o fim;
- o mouse é o PS/2 do QEMU: o driver do kernel cuida do hardware e o
  `sergra` lê os pacotes de 3 bytes em `/dis/input/mice` (`mousedev`),
  oferecido pelo `CONFIG_INPUT_MOUSEDEV` do fragmento do kernel; o laço
  usa `select()` para atender teclado, mouse e pty ao mesmo tempo;
- espera a tecla Alt Gr;
- na saída, encerra o `bolsh` da janela, desliga o VBE e restaura todos os
  registradores do controlador VGA (sequenciador, CRTC, gráfico e
  atributos), salvos antes de entrar no modo gráfico, devolvendo o console
  de texto intacto;
- a tecla Alt Gr é lida no modo bruto pelo keycode `KEY_RIGHTALT` (100;
  a sequência AT `E0 38` também é aceita), com o terminal em modo bruto;
- depende de `/dev/mem` (mapa da memória de vídeo) e das permissões de
  porta de I/O (`CONFIG_X86_IOPL_IOPERM`);
- o modo gráfico fica em `/bib/libgrafica.bib` e o tratamento do
  terminal em `/bib/libterminal.bib`; o `sergra` cuida do teclado, do
  mouse, da janela e do pty.

### Instalador: `boinstall`

O comando `boinstall` do `bolsh` (`comandos/boinstall.c`) executa o
programa separado `/programas/boinstall`, implementado em
`sistema/boinstall/`:

- interface de terminal própria (`menu.c`), monocromática (sem cores),
  no estilo do archinstall: menu principal em duas colunas - as opções à
  esquerda e a configuração da opção selecionada à direita -, menus
  navegáveis com as setas, confirmações e barra de progresso;
- opções do menu principal: Configuração de disco, Gerenciador de
  inicialização (BoIniciar, o bootloader UEFI do BoLinux), Kernel (um
  kernel existente em `/inicio`) e Instalar;
- particiona gravando uma MBR com a ESP (16 MiB, tipo `0xEF`) e a
  partição Linux a partir de 17 MiB, sem código de boot (a inicialização
  é do firmware UEFI);
- grava a ESP com o conteúdo da ESP do sistema em execução (FAT com
  `/EFI/BOOT/BOOTX64.EFI`) e
  clona o disco do sistema ao vivo (`BoLinux.img`, montado somente
  leitura em `/imagem`) para a segunda partição: o disco recebe o sistema
  padrão, sem as alterações feitas na RAM pelo usuário, e ajusta o
  `/inicio/boiniciar.conf` instalado para `root=/dev/sdX2` e `rw`;
- depois da cópia, executa `ultrafs-expandir` na partição: o UltraFS
  cresce até ocupar todo o espaço real do disco (na imagem ele tem o
  tamanho exato do conteúdo);
- pede confirmação antes de qualquer escrita e nunca aceita o disco em
  uso como destino;
- só funciona no sistema ao vivo (`BoLinux.img`): quando a raiz está em
  uma partição (sistema já instalado), o comando e o programa se recusam
  a abrir;
- `--automatico <disco>` instala sem menus (usado nos testes no QEMU);
- usa `/bib/libdisco.bib` (discos, MBR, partições) e
  `/bib/libterminal.bib` (modo bruto e teclas).

## Decisões de projeto

| Decisão | Motivo |
| --- | --- |
| Sistema raiz no UltraFS | Sistema de arquivos próprio do BoLinux: permissões, links, journal e expansão; diretórios comuns, sem initramfs ou empacotamento. |
| Bootloader próprio que entende o UltraFS | O BoIniciar lê o kernel direto do sistema de arquivos do BoLinux; nenhuma partição FAT é necessária. |
| Modo ao vivo em tmpfs com `pivot_root` | O `BoLinux.img` nunca é gravado: o sistema roda na RAM e as alterações somem ao reiniciar. |
| Instalador clona a imagem padrão | O disco instalado recebe o sistema padrão, sem as alterações feitas na RAM. |
| Rede com DHCP no kernel (`ip=dhcp`) | Endereço pronto no boot, sem cliente DHCP em espaço de usuário. |
| Suporte a `.bop` em biblioteca do sistema | O formato é do BoLinux; comandos de usuário ficam para depois. |
| HTTPS com OpenSSL trazido do compilador | O BoLinux não tem pilha TLS própria; as bibliotecas ficam em `/bib` como a libc. |
| Pacotes só na internet | A imagem não engorda com pacotes e o mesmo repositório serve para todas as instalações. |
| Sem initramfs (`CONFIG_BLK_DEV_INITRD=n`) | Nada para descompactar ou embutir; o disco é a raiz. |
| Nomes em português no sistema (`/iniciar`, `/programas`, `/configuracoes`, `/dis`, `/info`) | Identidade própria; o `/dev` vazio permanece na imagem só porque o kernel o exige no boot. |
| BoIniciar em vez de SYSLINUX | Bootloader próprio do BoLinux: entende o UltraFS, não exige FAT e mantém a identidade visual do menu clássico. |
| Roda no console de texto via uinput | O kernel não entrega a roda ao console; injetar Shift+Page Up reusa o scrollback nativo. |
| Kernel sem módulos | Menos partes móveis; tudo embutido. |
| Programas dinâmicos com bibliotecas próprias `.bib` | O carregador e as bibliotecas ficam em `/bib`; a extensão `.bib` identifica as bibliotecas do BoLinux e permite trocá-las sem recompilar os programas. |
| Bibliotecas com extensão própria `.bib` em `/bib` | Identidade própria do sistema; a biblioteca fica armazenada na imagem, além de ser ligada aos programas. |
| Shell separado do kernel, em espaço de usuário | O kernel não contém shell; o `bolsh` é um processo ELF comum, iniciado por `execve` e limitado às chamadas de sistema. |
| Shell próprio em vez de BusyBox | Modularidade didática, cada comando em um arquivo, tudo em português. |
| Servidor gráfico direto no Bochs VBE | Programa separado do shell; mantém o kernel mínimo (sem DRM/fbdev) e o console de texto continua sendo o vgacon. |
| Instalação clonando o sistema em execução | Copia o sistema padrão para o disco sem reinstalar programas; o `boiniciar.conf` é ajustado para a partição instalada. |
| Sem tabela de partições na imagem | O volume UltraFS ocupa a imagem inteira; o BoIniciar o encontra diretamente pelos protocolos de bloco. |
| Build fora da árvore do kernel | Mantém `linux-7.3.9/` intacto. |

## Idioma

Tudo o que foi escrito para o BoLinux é em português brasileiro:
mensagens do init, prompt, comandos, saídas, identidade, nomes dos
componentes do sistema (`/iniciar`, `/programas`, `/configuracoes`) e
documentação. As mensagens vindas de componentes upstream permanecem em
inglês:

- logs do kernel Linux;
- mensagens do firmware UEFI.

## Limitações conhecidas da v0.2

- Sem rede ou gerenciador de pacotes.
- Sem login/multiusuário: o usuário `super` entra direto no shell.
- Sem pipes, redirecionamento ou variáveis de ambiente no shell.
- As bibliotecas usam o formato ELF do glibc: o carregador e a
  `libc.so.6` ficam em `/bib` junto das bibliotecas `.bib`.
- Sem interface gráfica (apenas consoles de texto).
- O UltraFS guarda permissões Unix e links simbólicos; o driver da v0.2
  não oferece mmap de escrita, ACLs nem xattrs (o `/dis` é devtmpfs em
  memória).
- Alterações feitas no sistema em execução: no modo ao vivo ficam só na
  RAM e somem ao reiniciar; no sistema instalado gravam no disco (use
  `desligar` para encerrar com segurança).
- O init reabre o terminal quando o shell termina.
- O `boinstall` grava a ESP (16 MiB) e uma partição UltraFS expandida na
  instalação; o BoIniciar passa `root=PARTUUID=`, então o disco instalado
  pode ser SATA, USB ou NVMe, em qualquer ordem de boot.
- O firmware UEFI precisa carregar o `BoIniciar.efi`: no QEMU isso é feito
  pelo mecanismo `-kernel`; em hardware real, pela ESP (gravada pelo
  instalador como `/EFI/BOOT/BOOTX64.EFI`) ou com o bootloader embutido no
  firmware.
