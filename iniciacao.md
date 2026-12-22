# Iniciação: do firmware ao shell

Esta página segue o caminho completo de um boot do BoLinux, etapa por
etapa, indicando onde cada peça está no projeto.

```
 Firmware (UEFI/OVMF)
        │
        ▼
 BoIniciar (UEFI) ─────── menu "BoLinux v0.2 Build 0.17.2026"
        │                 lê /inicio/vmlinuz do UltraFS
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

## 1. Bootloader: BoIniciar

Configuração em `bootloader/boiniciar/boiniciar.conf` (copiada para
`/inicio/boiniciar.conf` dentro do UltraFS).

- O firmware UEFI carrega o `BoIniciar.efi`. No QEMU ele é entregue pelo
  mecanismo `-kernel` (fw_cfg); em hardware real, o firmware o carrega da
  ESP como `/EFI/BOOT/BOOTX64.EFI` (o instalador grava a ESP).
- O BoIniciar procura o volume UltraFS, monta-o somente para leitura e lê
  o kernel e a configuração diretamente dele.
- O menu reproduz o menu clássico do SYSLINUX e exibe o título `BoLinux`
  e uma única entrada visível: `BoLinux v0.2 Build 0.17.2026`, que é
  apenas informativa e desativada.
- A entrada real de boot fica oculta e é iniciada após 3 segundos fixos.
  A contagem é absoluta e não aparece na tela: nenhuma tecla a cancela.
- Esc e Tab não têm efeito (sem prompt e sem edição da linha de boot).
- Na tela aparece somente o menu azul. O diagnóstico fica na serial e no
  `BOINICIAR.LOG` da ESP; só uma falha exibe mensagem na tela, com o
  código de erro.

Detalhes: [arquitetura.md](arquitetura.md#bootloader-boiniciar) e
`BoIniciar/docs/`.

## 2. Kernel

O kernel é carregado de `/inicio/vmlinuz` com a linha de comando:

```
console=tty0 console=ttyS0,115200 quiet loglevel=3 root=/dev/sda rootfstype=ultrafs ro rootwait=15 ip=dhcp init=/iniciar
```

| Parâmetro | Efeito |
| --- | --- |
| `console=tty0 console=ttyS0,115200` | Mensagens no vídeo e na serial; o último console vira o principal. |
| `quiet loglevel=3` | Silencia o kernel: só emergências (panic) aparecem na tela. Avisos e erros de hardware (ACPI etc.) ficam apenas no `dmesg`. |
| `root=/dev/sda rootfstype=ultrafs ro` | A raiz é o UltraFS, montada somente leitura. O BoIniciar substitui `root=` por `PARTUUID=` da partição onde achou o UltraFS (o texto do conf é só o padrão). |
| `rootwait=15` | Espera o disco aparecer antes de montar a raiz. |
| `ip=dhcp` | O kernel configura a rede por DHCP. |
| `init=/iniciar` | O PID 1 é o programa `/iniciar` da imagem. |

O sistema instalado no disco usa `root=/dev/sdX2` no conf (o `boinstall`
ajusta), mas o BoIniciar troca o `root=` por `root=PARTUUID=` da partição
onde encontrou o UltraFS antes de iniciar o kernel. A configuração do
kernel está em [kernel-minimo.md](kernel-minimo.md).

## 3. Init: `/iniciar` (PID 1)

Código em `sistema/init/init.c`. Ao assumir:

1. Define `LD_LIBRARY_PATH=/bib` (para as dependências em cadeia das
   bibliotecas).
2. Ignora `SIGINT`, `SIGTERM`, `SIGHUP` e `SIGQUIT` - o PID 1 não deve
   ser interrompido pelo terminal.
3. Define o nome da máquina como `BoLinux`.
4. Exibe a única mensagem do boot: `Configurando o 7.3.9-BoLinux`.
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
| Menu de boot | `bootloader/boiniciar/boiniciar.conf` |
| Configuração do kernel | `kernel/bolinux.fragmento` |
| Init (PID 1) | `sistema/init/init.c` |
| Shell | `sistema/bolsh/bolsh.c`, `tabela.c`, `comandos/` |
| Montagem da imagem | `compilar.sh` |
| Execução no QEMU | `rodar.sh` |
