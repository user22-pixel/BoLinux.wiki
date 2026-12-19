# Estrutura do projeto

```
BoLinux/
├── README.md                     Visão geral e início rápido
├── compilar.sh                   Compila tudo e gera BoLinux.img
├── rodar.sh                      Executa BoLinux.img no QEMU
├── BoLinux.img                  Imagem de disco gerada (após compilar)
│
├── bootloader/
│   └── syslinux/
│       └── syslinux.cfg          Menu e entradas de inicialização do SYSLINUX
│
├── kernel/
│   └── bolinux.fragmento         Configuração mínima do kernel BoLinux
│
├── sistema/                      Código-fonte do sistema BoLinux
│   ├── biblioteca/               Fontes das bibliotecas do sistema (.bib)
│   │   ├── versao.h/.c           libbo: identidade BoLinux v0.1 Build 0.6.2026
│   │   ├── terminal.h/.c         libterminal: modo bruto e leitura de teclas
│   │   ├── grafica.h/.c          libgrafica: modo gráfico VGA/Bochs VBE
│   │   └── disco.h/.c            libdisco: discos, MBR e partições
│   ├── init/
│   │   └── init.c                Processo init (PID 1)
│   ├── sergra/
│   │   ├── sergra.c              Servidor gráfico (terminal do bolsh, mouse, teclado, pty)
│   │   ├── janela.c / janela.h   Janela comum: moldura, título, X, mover e redimensionar
│   │   ├── emulador.c / emulador.h   Tela de texto da janela (UTF-8 e sequências ANSI)
│   │   └── fonte.c / fonte.h     Fonte 8x16 do console desenhada na janela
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
│           ├── sair.c            sair (encerra a janela do sergra; só dentro dela)
│           └── boinstall.c       boinstall (executa /programas/boinstall)
│
├── raiz/                         Conteúdo do sistema raiz
│   └── configuracoes/
│       └── usuarios              Usuário super (nome:uid:gid:descrição)
│
├── wiki/                         Documentação
│   ├── dependencias.md
│   ├── instalacao.md
│   ├── estrutura.md
│   ├── compilacao.md
│   ├── execucao.md
│   └── arquitetura.md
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

Esta é a árvore que o `compilar.sh` monta em `build/arvore/` e copia para
o `BoLinux.img`. O kernel monta a própria imagem FAT como raiz e executa
`/iniciar`:

```
/                            raiz do BoLinux (FAT, disco rígido virtual)
├── iniciar                  PID 1 (ELF dinâmico, init=/iniciar)
├── programas/
│   ├── bolsh                shell interativo (ELF dinâmico)
│   ├── sergra               servidor gráfico com janela (ELF dinâmico)
│   └── boinstall            instalador no disco (ELF dinâmico)
├── bib/
│   ├── carregador.bib       carregador dinâmico (ld.so)
│   ├── libc.so.6            biblioteca C (upstream, mantém o nome)
│   ├── libbo.bib            identidade da distribuição
│   ├── libterminal.bib      terminal e teclado
│   ├── libgrafica.bib       modo gráfico VGA/Bochs VBE
│   ├── libdisco.bib         discos, MBR e partições
│   └── libbolsh.bib         tabela e comandos do shell
├── configuracoes/
│   └── usuarios             super:0:0:Administrador do BoLinux
├── inicio/
│   └── vmlinuz              kernel
├── syslinux/                menu, módulos e configuração do bootloader
├── dev/                     vazio (exigência do kernel no boot)
├── dis/                     devtmpfs: dispositivos (tty, disco...)
└── info/                    procfs: processos e dados do kernel
```

Não há `/bin`, `/etc`, `/tmp`, `/var`, `/run` nem `/sys`, e não há
initramfs: o sistema raiz é o próprio conteúdo da imagem.

## Arquivos gerados

| Arquivo | Tamanho aproximado | Descrição |
| --- | --- | --- |
| `build/kernel/arch/x86/boot/bzImage` | 1,7 MB | Kernel comprimido com a configuração BoLinux (sem initramfs). |
| `build/bibliotecas/lib*.bib` | ~80 KB | Bibliotecas do sistema (extensão própria `.bib`), copiadas para `/bib` na imagem. |
| `build/gerado/mbr_bin.h` | ~4 KB | Código MBR do SYSLINUX embutido no `boinstall` (gerado na compilação). |
| `BoLinux.img` | ~7 MB | Imagem FAT com o sistema raiz completo, SYSLINUX e o kernel. |

## O que é fonte e o que é gerado

- **Fonte (editável):** `sistema/`, `raiz/`, `kernel/`, `bootloader/`,
  scripts, `.vscode/` e `wiki/`.
- **Gerado (descartável):** `build/` e `BoLinux.img`. Podem ser removidos
  a qualquer momento; `./compilar.sh` os recria.
