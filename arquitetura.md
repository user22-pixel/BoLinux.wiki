# Arquitetura do BoLinux v0.1

## Visão geral

O BoLinux é uma distribuição Linux independente, mínima e modular. Ela
usa um kernel Linux compilado especificamente para o projeto e um
sistema raiz que fica diretamente na imagem FAT, em diretórios e
arquivos comuns.

```
 Firmware (SeaBIOS)
        │
        ▼
 SYSLINUX (BIOS) ──────── menu "BoLinux v0.1 Build 0.1.2026"
        │                 lê /inicio/vmlinuz
        ▼
 Kernel Linux 7.3.9-BoLinux
        │  monta a imagem FAT (/dev/sda) como raiz
        │  executa init=/iniciar
        ▼
 /iniciar  (PID 1)
        │  monta /dis e /info
        │  exibe "BoLinux v0.1 Build 0.1.2026"
        │  abre terminais em tty1 e ttyS0
        ▼
 /programas/bolsh  (shell interativo, um por terminal)
```

## Componentes

### Bootloader: SYSLINUX

- Instalado no modo BIOS na imagem com `syslinux --install`.
- A imagem é um FAT puro, sem tabela de partições. Isso permite que ela
  seja montada diretamente por gerenciadores de arquivos - o udevil do
  Puppy, por exemplo, monta imagens com as opções `uid=`/`gid=`, aceitas
  pelo FAT mas rejeitadas por ext2/ext4/btrfs.
- O menu (`menu.c32`) exibe o título `BoLinux` e a entrada
  `BoLinux v0.1 Build 0.1.2026`.
- O teclado é ignorado no menu: a entrada visível é apenas informativa
  (`MENU DISABLE`) e a entrada real de boot fica oculta (`MENU HIDE`),
  sendo iniciada exclusivamente por `ONTIMEOUT` após 3 segundos. O
  `TOTALTIMEOUT` garante os 3 segundos mesmo se alguma tecla cancelar o
  `TIMEOUT`.
- O menu não permite editar as opções de inicialização
  (`ALLOWOPTIONS 0`): a tecla Tab não faz nada.
- A contagem regressiva não é exibida (`MENU AUTOBOOT` vazio).
- A saída do menu é enviada ao console de vídeo e à serial
  (`SERIAL 0 115200`), funcionando tanto no QEMU gráfico quanto no modo
  `-nographic`.

### Kernel: Linux 7.3.9-BoLinux

- Compilado a partir de `linux-7.3.9/`, sem modificar o código-fonte.
- Configuração mínima (`tinyconfig` + `kernel/bolinux.fragmento`).
- Sem módulos: tudo o que é necessário está embutido no `bzImage`.
- `CONFIG_LOCALVERSION="-BoLinux"` adiciona a identidade ao nome do
  kernel (`uname -r` → `7.3.9-BoLinux`).
- Console serial 8250 e console de vídeo VT/VGA habilitados.
- ACPI habilitado para desligar e reiniciar.

### Sistema raiz: diretamente na imagem FAT

- Árvore montada em `build/arvore/` e copiada para o `BoLinux.img`,
  diretamente acessível e editável, sem empacotamento ou compactação.
- O kernel monta a própria imagem como raiz
  (`root=/dev/sda rootfstype=vfat rw`), sem initramfs.
- Alterações feitas nos arquivos da imagem persistem entre reinicializações.
- Estrutura:

  ```
  /iniciar
  /programas/bolsh
  /configuracoes/usuarios
  /inicio/vmlinuz
  ```

### Init: `/iniciar` (PID 1)

Implementado em `sistema/init/init.c` e executado com `init=/iniciar`:

- monta `devtmpfs` e `proc` em `/dis` e `/info` (o `/dev` criado pelo kernel
  no boot é movido para `/dis`);
- define o hostname como `BoLinux`;
- exibe a identificação da distribuição;
- abre um shell em cada terminal disponível (`/dis/tty1` e `/dis/ttyS0`);
- descarta teclas digitadas antes do shell iniciar (`tcflush`), para o
  teclado só responder dentro do `bolsh`;
- recolhe processos encerrados e reabre o terminal (comportamento de
  getty);
- usa o console herdado como fallback se nenhum terminal dedicado
  existir.

### Shell: `bolsh`

Implementado em `sistema/bolsh/`:

- laço de leitura de linha com prompt `BoLinux:<diretório>#`;
- 4 comandos internos (`ajuda`, `limpar`, `desligar`, `reiniciar`), cada
  um em seu próprio arquivo em `comandos/`;
- apenas nomes em português, sem atalhos em inglês;
- não há pipes, redirecionamento nem expansão de variáveis nesta versão.

## Decisões de projeto

| Decisão | Motivo |
| --- | --- |
| Sistema raiz na própria imagem FAT | Diretórios comuns, editáveis, sem initramfs ou empacotamento. |
| Sem initramfs (`CONFIG_BLK_DEV_INITRD=n`) | Nada para descompactar ou embutir; o disco é a raiz. |
| Nomes em português no sistema (`/iniciar`, `/programas`, `/configuracoes`, `/dis`, `/info`) | Identidade própria; o `/dev` vazio permanece na imagem só porque o kernel o exige no boot. |
| SYSLINUX em vez de bootloader próprio | Simples, maduro, BIOS-compatível e nativo em FAT. |
| Kernel sem módulos | Menos partes móveis; tudo embutido. |
| Programas estáticos | Não exigem bibliotecas compartilhadas no sistema raiz. |
| Shell próprio em vez de BusyBox | Modularidade didática, cada comando em um arquivo, tudo em português. |
| FAT direto na imagem (sem tabela de partições) | Permite montar a imagem diretamente no gerenciador de arquivos (aceita `uid=`/`gid=`). |
| Build fora da árvore do kernel | Mantém `linux-7.3.9/` intacto. |

## Idioma

Tudo o que foi escrito para o BoLinux é em português brasileiro:
mensagens do init, prompt, comandos, saídas, identidade, nomes dos
componentes do sistema (`/iniciar`, `/programas`, `/configuracoes`) e
documentação. As mensagens vindas de componentes upstream permanecem em
inglês:

- logs do kernel Linux;
- mensagens e instruções do SYSLINUX (o título do menu é BoLinux).

## Limitações conhecidas da v0.1

- Sem rede, gerenciador de pacotes ou instalador.
- Sem login/multiusuário: o usuário `super` entra direto no shell.
- Sem pipes, redirecionamento ou variáveis de ambiente no shell.
- Sem bibliotecas dinâmicas no sistema raiz.
- Sem interface gráfica (apenas consoles de texto).
- A raiz é FAT: não há permissões Unix, links simbólicos nem nós de
  dispositivo no disco (o `/dis` é devtmpfs em memória).
- Alterações feitas no sistema em execução gravam na imagem; use
  `desligar` para encerrar com segurança.
- O init reabre o terminal quando o shell termina.
