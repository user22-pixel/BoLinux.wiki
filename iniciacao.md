# Iniciação: do firmware ao shell

Esta página segue o caminho completo de um boot do BoLinux, etapa por
etapa, indicando onde cada peça está no projeto.

```
 Firmware (SeaBIOS)
        │
        ▼
 SYSLINUX (BIOS) ──────── menu "BoLinux v0.1 Build 0.9.2026"
        │                 lê /inicio/vmlinuz
        ▼
 Kernel Linux 7.3.9-BoLinux
        │  monta o UltraFS como raiz, somente leitura
        │  configura a rede por DHCP (ip=dhcp)
        │  executa init=/iniciar
        ▼
 /iniciar  (PID 1)
        │  monta /dis e /info
        │  escolhe o modo: ao vivo (RAM) ou instalado (disco)
        │  abre terminais em tty1 e ttyS0
        ▼
 /programas/bolsh  (shell interativo, um por terminal)
```

## 1. Bootloader: SYSLINUX

Configuração em `bootloader/syslinux/syslinux.cfg`.

- O firmware carrega o SYSLINUX da área FAT de boot da imagem (modo
  BIOS).
- O menu (`menu.c32`) exibe o título `BoLinux` e uma única entrada
  visível: `BoLinux v0.1 Build 0.9.2026`, que é apenas informativa e
  desabilitada (`MENU DISABLE`).
- A entrada real de boot fica escondida (`MENU HIDE`) e é iniciada pelo
  `ONTIMEOUT` após 3 segundos fixos (`TIMEOUT 30` + `TOTALTIMEOUT 30`).
- `NOESCAPE 1` e `ALLOWOPTIONS 0`: ESC não abre prompt e Tab não edita a
  linha de boot.
- O menu aparece no console de vídeo e na serial (`SERIAL 0 115200`).

Detalhes de cada diretiva: [arquitetura.md](arquitetura.md#bootloader-syslinux).

## 2. Kernel

O kernel é carregado de `/inicio/vmlinuz` com a linha de comando:

```
console=tty0 console=ttyS0,115200 quiet root=/dev/sda rootfstype=ultrafs rootflags=offset=16777216 ro rootwait=15 ip=dhcp init=/iniciar
```

| Parâmetro | Efeito |
| --- | --- |
| `console=tty0 console=ttyS0,115200` | Mensagens no vídeo e na serial; o último console vira o principal. |
| `quiet` | Suprime mensagens informativas (avisos e erros continuam). |
| `root=/dev/sda rootfstype=ultrafs rootflags=offset=16777216 ro` | A raiz é o UltraFS que começa depois da área FAT de boot, montada somente leitura. |
| `rootwait=15` | Espera o disco aparecer antes de montar a raiz. |
| `ip=dhcp` | O kernel configura a rede por DHCP. |
| `init=/iniciar` | O PID 1 é o programa `/iniciar` da imagem. |

O sistema instalado no disco usa `root=/dev/sda1` (o `boinstall` ajusta
o `syslinux.cfg` na instalação). A configuração do kernel está em
[kernel-minimo.md](kernel-minimo.md).

## 3. Init: `/iniciar` (PID 1)

Código em `sistema/init/init.c`. Ao assumir:

1. Define `LD_LIBRARY_PATH=/bib` (para as dependências em cadeia das
   bibliotecas).
2. Ignora `SIGINT`, `SIGTERM`, `SIGHUP` e `SIGQUIT` - o PID 1 não deve
   ser interrompido pelo terminal.
3. Define o nome da máquina como `BoLinux`.
4. Exibe a identificação da distribuição.
5. Prepara os sistemas de arquivos:
   - cria `/dis` e `/info`;
   - move o `devtmpfs` montado pelo kernel em `/dev` para `/dis`
     (o `/dev` fica vazio porque o kernel o exige no próximo boot);
   - monta `proc` em `/info`;
   - decide o modo de execução - veja [modo-ao-vivo.md](modo-ao-vivo.md);
   - monta `devpts` em `/dis/pts` (necessário para o pty da janela do
     `sergra`).
6. Abre um shell em cada terminal disponível (`/dis/tty1` e
   `/dis/ttyS0`): `fork` → `setsid` → abre o terminal → `dup2` dos
   descritores → descarta teclas pendentes (`tcflush`) → `execve`
   `/programas/bolsh`.
7. Entra no laço principal: recolhe filhos encerrados e reabre o
   terminal correspondente (comportamento de getty). Se nenhum terminal
   dedicado existir, usa o console herdado do kernel como fallback.

## 4. Shell: `bolsh`

Código em `sistema/bolsh/`. O shell é um programa ELF comum de espaço de
usuário: o kernel só o vê como um processo iniciado por `execve`.

- Limpa a tela e reexibe a identificação.
- Prompt `BoLinux:<diretório>#`.
- Lê uma linha, separa os argumentos por espaços/tabulações e procura o
  comando na tabela (`tabela.c`).
- Comando desconhecido → mensagem e código de retorno 127.
- Sem pipes, redirecionamento ou expansão de variáveis nesta versão.

Lista completa em [comandos.md](comandos.md).

## Onde cada etapa mora no projeto

| Etapa | Arquivo |
| --- | --- |
| Menu de boot | `bootloader/syslinux/syslinux.cfg` |
| Configuração do kernel | `kernel/bolinux.fragmento` |
| Init (PID 1) | `sistema/init/init.c` |
| Shell | `sistema/bolsh/bolsh.c`, `tabela.c`, `comandos/` |
| Montagem da imagem | `compilar.sh` |
| Execução no QEMU | `rodar.sh` |
