# Estrutura do projeto

```
BoLinux/
├── README.md                     Visão geral e início rápido
├── compilar.sh                   Compila tudo e gera BoLinux.img
├── rodar.sh                      Executa BoLinux.img no QEMU
├── gerar-pacotes.sh              Gera os pacotes .bop e o índice assinado
├── BoLinux.img                  Imagem de disco gerada (após compilar)
│
├── bootloader/
│   └── boiniciar/
│       └── boiniciar.conf        Menu e entradas de inicialização do BoIniciar
│
├── BoIniciar/                    Bootloader próprio do BoLinux (UEFI)
│   ├── include/                  Bindings UEFI mínimos e cabeçalhos internos
│   ├── src/                      Código do bootloader (menu, UltraFS, kernel)
│   ├── ferramentas/              Conversão das relocações do ELF para o PE
│   ├── testes/                   Testes de host e de integração
│   └── docs/                     Arquitetura, interface, kernel e testes
│
├── kernel/
│   └── bolinux.fragmento         Configuração mínima do kernel BoLinux
│
├── UltraFS/                      Sistema de arquivos próprio do BoLinux
│   ├── include/                  Formato em disco e API do núcleo
│   ├── src/                      Núcleo portável (ufs_*.c)
│   ├── ferramentas/              mkfs, fsck, ultrafs e ultrafs-expandir
│   ├── kernel/                   Driver do VFS + Kconfig/Makefile
│   ├── scripts/                  Integração com a árvore do kernel
│   ├── testes/                   Testes unitários e de ponta a ponta
│   └── docs/                     Formato, journal, ferramentas, kernel
│
├── ferramentas/
│   └── ajustar-bib.py            Extensão fixa .bib para as bibliotecas upstream
│
├── sistema/                      Código-fonte do sistema BoLinux
│   ├── biblioteca/               Fontes das bibliotecas do sistema (.bib)
│   │   ├── versao.h/.c           libbo: identidade BoLinux v0.2 Build 0.19.2026
│   │   ├── terminal.h/.c         libterminal: modo bruto e leitura de teclas
│   │   ├── grafica.h             libgrafica: tela gráfica (DRM/KMS)
│   │   ├── buffer.h              libbuffer: superfícies de imagem
│   │   ├── render.h              librender: rasterização 2D
│   │   ├── fonte.h               libfonte: fontes de console (PSF1/PSF2)
│   │   ├── texto.h               libtexto: texto UTF-8
│   │   ├── entrada.h             libentrada: teclado, mouse e touchpad (evdev)
│   │   ├── compositor.h          libcompositor: composição de superfícies
│   │   ├── aceleracao.h          libaceleracao: recursos gráficos do sistema
│   │   ├── rede.h/.c            librede: endereço local, DNS e HTTP
│   │   ├── pacote.h/.c          libpacote: pacotes .bop e SHA-256
│   │   └── disco.h/.c            libdisco: discos, GPT e partições
│   ├── init/
│   │   ├── init.c                Processo init (PID 1)
│   │   └── rodamouse.c           Roda do mouse no console de texto (uinput)
│   ├── grafica/                   Bibliotecas gráficas próprias do BoLinux
│   │   ├── Makefile              Compilação dos testes de cada biblioteca
│   │   ├── nucleo/drm-uapi.h      Interface mínima do DRM/KMS do kernel
│   │   ├── drm/grafica.c         libgrafica (DRM/KMS + fbdev)
│   │   ├── buffer/buffer.c       libbuffer
│   │   ├── render/render.c       librender
│   │   ├── fonte/fonte.c         libfonte
│   │   ├── texto/texto.c         libtexto
│   │   ├── entrada/entrada.c     libentrada
│   │   ├── compositor/compositor.c  libcompositor
│   │   └── aceleracao/aceleracao.c  libaceleracao
│   ├── sergra/
│   │   ├── sergra.c              Servidor gráfico (janelas, mouse, teclado, pty)
│   │   ├── arquivos.c / arquivos.h   Gerenciador de arquivos (janela, áreas, navegação)
│   │   ├── janela.c / janela.h   Janela comum: moldura, título, X, mover e redimensionar
│   │   ├── emulador.c / emulador.h   Tela de texto da janela (UTF-8 e sequências ANSI)
│   │   └── fonte.c / fonte.h     Fonte 8x16 do console e mapa unicode
│   ├── arquivos/
│   │   └── main.c                Programa /programas/arquivos (pede a janela ao sergra)
│   ├── boinstall/
│   │   ├── boinstall.c           Instalador no disco (menus e fluxo)
│   │   ├── menu.c / menu.h       Interface de terminal (menus, avisos, progresso)
│   │   └── instalar.c / instalar.h  Cópia do sistema e ajuste da inicialização
│   └── bolsh/
│       ├── bolsh.c               Shell interativo (laço principal)
│       ├── comandos.h            Contrato do shell e dos comandos
│       ├── tabela.c              Tabela de comandos disponíveis
│       └── comandos/             Um arquivo por comando interno
│           ├── ajuda.c           ajuda
│           ├── limpar.c          limpar
│           ├── desligar.c        desligar
│           ├── reiniciar.c       reiniciar
│           ├── sergra.c          sergra (executa /programas/sergra -bolsh)
│           ├── arquivos.c        arquivos (abre o gerenciador; só dentro do sergra)
│           ├── sair.c            sair (encerra a janela do sergra; só dentro dela)
│           ├── boinstall.c       boinstall (executa /programas/boinstall)
│           └── bop.c             bop (lista e instala pacotes)
│
├── raiz/                         Conteúdo do sistema raiz
│   └── configuracoes/
│       ├── usuarios              Usuário super (nome:uid:gid:descrição)
│       └── rede                  Servidor de nomes (DNS) da librede
│
├── wiki/                         Documentação
│   ├── Home.md                   Índice da wiki
│   ├── visao-geral.md
│   ├── dependencias.md
│   ├── instalacao.md
│   ├── compilacao.md
│   ├── execucao.md
│   ├── iniciacao.md
│   ├── modo-ao-vivo.md
│   ├── kernel-minimo.md
│   ├── bibliotecas.md
│   ├── comandos.md
│   ├── interface-grafica.md
│   ├── instalador.md
│   ├── rede-e-pacotes.md
│   ├── estrutura.md
│   ├── arquitetura.md
│   ├── glossario.md
│   ├── perguntas-frequentes.md
│   ├── solucao-de-problemas.md
│   └── desenvolvimento.md
│
├── .vscode/
│   └── tasks.json                Tarefas do VS Code (Ctrl+Shift+B)
│
├── linux-7.3.9/                  Kernel Linux existente (não modificado)
└── build/                        Artefatos intermediários (gerado)
    ├── kernel/                   Build out-of-tree do kernel
    ├── bibliotecas/              Biblioteca do sistema (libbo.bib)
    ├── arvore/                   Sistema raiz em forma natural (copiado para a imagem)
    └── montagem/                 Ponto de montagem temporário
```

## Estrutura do sistema raiz (na imagem)

Esta é a árvore que o `compilar.sh` monta em `build/arvore/` e grava no
volume UltraFS do `BoLinux.img`. O BoIniciar lê o kernel dela e o kernel
monta o UltraFS como raiz, somente leitura, e executa `/iniciar`, que
decide entre o modo ao vivo (raiz em RAM) e o modo instalado (raiz na
partição do disco):

```
/                            raiz do BoLinux (UltraFS; em RAM no modo ao vivo)
├── iniciar                  PID 1 (ELF dinâmico, init=/iniciar; inclui o rodamouse)
├── programas/
│   ├── bolsh                shell interativo (ELF dinâmico)
│   ├── sergra               servidor gráfico com janela (ELF dinâmico)
│   ├── boinstall            instalador no disco (ELF dinâmico)
│   └── ultra               expande o UltraFS instalado (auxiliar)
├── bib/
│   ├── carregador.bib       carregador dinâmico (ld.so)
│   ├── libc.bib             biblioteca C (upstream, com extensão .bib)
│   ├── libbo.bib            identidade da distribuição
│   ├── libterminal.bib      terminal e teclado
│   ├── libgrafica.bib       tela gráfica (framebuffer UEFI)
│   ├── libdisco.bib         discos, GPT e partições
│   ├── libbolsh.bib         tabela e comandos do shell
│   ├── librede.bib          rede: endereço local, DNS, HTTP e HTTPS
│   ├── libpacote.bib        pacotes .bop, SHA-256 e assinaturas
│   ├── libssl.bib           TLS do OpenSSL (upstream, extensão .bib)
│   ├── libcrypto.bib        criptografia do OpenSSL (upstream)
│   ├── libz.bib             compressão (dependência do OpenSSL)
│   └── libzstd.bib          compressão (dependência do OpenSSL)
├── configuracoes/
│   ├── usuarios             super:0:0:Administrador do BoLinux
│   ├── rede                 servidor-nomes = 10.0.2.3
│   ├── catalogo.bop         repositórios de pacotes (URL e chave pública)
│   ├── principal.publica.chave  chave pública do repositório
│   └── ca-certificados.cert  certificados de segurança para HTTPS
├── cache/                    índices e pacotes baixados da internet
├── inicio/
│   ├── vmlinuz              kernel lido pelo BoIniciar (o menu do boinstall
│   │                        procura kernels aqui na raiz)
│   ├── BoIniciar.efi        bootloader (também usado na instalação)
│   └── boiniciar.conf       configuração do menu e da linha de boot
├── dev/                     vazio (exigência do kernel no boot)
├── dis/                     ponto de montagem: devtmpfs (dispositivos)
├── info/                    ponto de montagem: procfs (processos e kernel)
├── memoria/                 (modo ao vivo) tmpfs com a raiz do sistema
└── imagem/                  (modo ao vivo) BoLinux.img original, somente leitura
```

Não há `/bin`, `/etc`, `/tmp`, `/var`, `/run` nem `/sys`, e não há
initramfs: o sistema raiz é o próprio conteúdo da imagem.

## Arquivos gerados

| Arquivo | Tamanho aproximado | Descrição |
| --- | --- | --- |
| `build/kernel/arch/x86/boot/bzImage` | 1,7 MB | Kernel comprimido com a configuração BoLinux (sem initramfs). |
| `build/bibliotecas/lib*.bib` | ~80 KB | Bibliotecas do sistema (extensão própria `.bib`), copiadas para `/bib` na imagem. |
| `BoIniciar/bin/BoIniciar.efi` | ~65 KB | Bootloader UEFI compilado. |
| `UltraFS/bin/*` | ~200 KB | Ferramentas do UltraFS (mkfs, fsck, ultrafs, ultrafs-expandir). |
| `BoLinux.img` | raiz | Um único volume UltraFS com todo o sistema, no tamanho exato. |

## O que é fonte e o que é gerado

- **Fonte (editável):** `sistema/`, `raiz/`, `kernel/`, `bootloader/`,
  `BoIniciar/`, `UltraFS/`, scripts, `.vscode/` e `wiki/`.
- **Gerado (descartável):** `build/`, `UltraFS/build/`, `UltraFS/bin/`,
  `linux-7.3.9/fs/ultrafs/` (integração) e `BoLinux.img`. Podem ser
  removidos; `./compilar.sh` os recria.
