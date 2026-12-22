# Visão geral

O **BoLinux** é uma distribuição Linux independente, mínima e modular,
feita para rodar no QEMU. Ela combina um kernel Linux compilado com uma
configuração mínima própria com um sistema raiz construído do zero - sem
`busybox`, sem initramfs e sem shell embutido no kernel.

Versão atual: **BoLinux v0.2 - Build 0.17.2026**.

## Identidade

| Item | Valor |
| --- | --- |
| Nome | BoLinux |
| Versão | v0.2 |
| Build | 0.17.2026 |
| Kernel | Linux 7.3.9-BoLinux |
| Arquitetura | x86_64 |
| Bootloader | BoIniciar (UEFI) |
| Raiz | UltraFS |

A versão é definida em um único lugar: `sistema/biblioteca/versao.h`
(`BOLINUX_NOME`, `BOLINUX_VERSAO`, `BOLINUX_BUILD` e
`BOLINUX_IDENTIDADE`). Todo componente - init, shell, documentação
gerada, menu do bootloader - usa esses macros. Para trocar a build,
basta alterá-los e recompilar.

## O que o sistema tem

**Inicialização e sistema raiz**

- BoIniciar como bootloader (próprio, UEFI), com menu identificando a
  versão no estilo clássico do SYSLINUX.
- Sistema raiz em `UltraFS`, o sistema de arquivos próprio do BoLinux
  (um único volume na imagem), em diretórios e arquivos comuns, sem
  initramfs.
- `iniciar` (PID 1) que monta `/dis` e `/info` e abre terminais.
- Modo ao vivo: o sistema roda inteiro na RAM e a imagem nunca é
  gravada; instalado no disco, as alterações são salvas.
- Console de vídeo (tty1) e serial (ttyS0).
- Inicialização por UEFI (OVMF no QEMU; VirtualBox em modo EFI e
  emuladores baseados em QEMU), sem BIOS legado.

**Shell e programas**

- `bolsh`: shell interativo em espaço de usuário, separado do kernel,
  com comandos em português (`ajuda`, `limpar`, `desligar`, `reiniciar`,
  `sergra -bolsh`, `sair`, `boinstall`, `bop`).
- `sergra`: servidor gráfico que abre uma janela com o `bolsh` dentro,
  movível e redimensionável.
- `boinstall`: instalador no disco com menus de terminal.

**Bibliotecas e extensões próprias**

- Bibliotecas do sistema em `/bib` com a extensão própria `.bib`,
  carregadas em tempo de execução pelo carregador `carregador.bib`.
- Formato de pacote `.bop` e repositórios online com índice assinado.

**Rede e kernel**

- Rede TCP/IP no kernel, com endereço por DHCP no boot (`ip=dhcp`).
- Kernel mínimo (sem módulos), com placa de rede, disco IDE, UltraFS,
  UEFI (stub EFI e console no framebuffer), teclado, mouse PS/2 e consoles
  serial/vídeo embutidos.

## Peças upstream e peças próprias

O BoLinux não reescreve tudo: ele usa peças maduras do ecossistema Linux
e constrói o que dá identidade ao sistema.

| Peça | Origem |
| --- | --- |
| Kernel | Linux 7.3.9 (código em `linux-7.3.9/`, não modificado) com configuração do BoLinux. |
| Bootloader | BoIniciar, escrito para o BoLinux. |
| libc, OpenSSL, zlib, zstd | Upstream, com a extensão fixa `.bib` aplicada ao SONAME e às referências (`libc.bib`, `libssl.bib`...). |
| Init, shell, comandos, bibliotecas `.bib` | Escritos para o BoLinux, em português. |
| Servidor gráfico, instalador | Escritos para o BoLinux. |
| Formato de pacote `.bop` | Definido pelo BoLinux. |
| Sistema de arquivos UltraFS | Projetado e implementado para o BoLinux (`UltraFS/`). |

## Estado do projeto

A v0.2 é uma primeira versão real e funcional, não um esboço: inicializa
no QEMU, tem shell, janela gráfica, instalador e gerenciador de pacotes
básico. As limitações conhecidas (sem login/multiusuário, sem pipes no
shell, sem UEFI, entre outras) estão em
[perguntas-frequentes.md](perguntas-frequentes.md#limitações) e
[arquitetura.md](arquitetura.md#limitações-conhecidas-da-v01).

## Por onde continuar

- Quer rodar? [compilacao.md](compilacao.md) e [execucao.md](execucao.md).
- Quer entender? [iniciacao.md](iniciacao.md) e [arquitetura.md](arquitetura.md).
- Quer mexer no código? [desenvolvimento.md](desenvolvimento.md).
