# Compilação

## Comando

```bash
sudo ./compilar.sh
```

O script precisa de root porque cria e monta a imagem de disco
(`losetup` + `mount`). Ele pode ser executado de qualquer diretório: as
caminhos são resolvidos a partir da localização do próprio script.

Ao final, a imagem `BoLinux.img` é criada na raiz do projeto.

## Etapas executadas

O `compilar.sh` executa as seguintes etapas:

1. **Verificação de dependências** - confere as ferramentas e a pasta do
   kernel.
2. **Montagem do sistema raiz** - cria `build/arvore/` em forma natural
   (`iniciar`, `programas/bolsh`, `bib/lib*.bib`, `configuracoes/usuarios`,
   `dev/`) e compila `iniciar`, `bolsh`, `sergra` e `boinstall` com ligação
   dinâmica (carregador `/bib/carregador.bib`, `rpath /bib`). As
   bibliotecas do sistema (`sistema/biblioteca/` e módulos do `bolsh`) são
   compiladas como objetos compartilhados em `build/bibliotecas/lib*.bib`
   (extensão própria `.bib`), copiadas para `/bib` na imagem junto do
   carregador (`carregador.bib`) e da `libc.bib`.
3. **Compilação do kernel** - configura e compila `linux-7.3.9/` fora da
   árvore, com saída em `build/kernel/`.
4. **Compilação do bootloader** - compila o `BoIniciar` (`BoIniciar/`)
   para `BoIniciar.efi`, o bootloader próprio do BoLinux.
5. **Geração da imagem** - grava o sistema raiz inteiro em um volume
   UltraFS, com o kernel em `/inicio/vmlinuz`, o bootloader em
   `/inicio/BoIniciar.efi`, o menu em `/inicio/boiniciar.conf` e o
   marcador do modo ao vivo em `/inicio/ao-vivo`. O UltraFS é recortado
   para o tamanho exato do conteúdo (`ultrafs-expandir --exato`), sem
   espaço vazio. Uma ESP FAT16 de 16 MiB (com
   `/EFI/BOOT/BOOTX64.EFI` = BoIniciar.efi, via `mkfs.vfat` +
   `mmd`/`mcopy`) é gravada na primeira partição, e o UltraFS na segunda:
   `BoLinux.img` é um disco UEFI completo (GPT), usado tanto pelo QEMU
   quanto por `dd` em pendrive/hardware real. Nenhum pacote é embutido:
   o repositório é acessado pela internet.
6. **Geração dos pacotes** - ao final, o `gerar-pacotes.sh` é executado
   automaticamente: empacota o sistema em `bolinux-<versão>-<build>.bop`,
   atualiza o índice assinado do repositório e publica os artefatos em
   `BoLinux-Gerenciador-de-Pacotes/releases/`. Se esse diretório não
   existir, a etapa é pulada com um aviso e o build do sistema continua.

## Garantia de conteúdo atualizado

Ao terminar com sucesso, o `compilar.sh` grava `build/.compilado` com a data
da compilação (e o remove no início de cada execução). Com isso:

- `gerar-pacotes.sh` **se recusa a empacotar** se qualquer fonte do sistema
  for mais nova que a última compilação, e confere que o pacote contém
  exatamente todos os arquivos de `build/arvore`;
- `rodar.sh` **avisa** quando a imagem pode estar desatualizada em relação às
  fontes.

A verificação fica em `verificar-atualizado.sh`, que lista as fontes que
influenciam o sistema compilado (`sistema/`, `raiz/`, `bootloader/`,
fragmento do kernel, `BoIniciar/`, `UltraFS/` e `linux-7.3.9/`). Assim nenhum
pacote ou imagem antiga é usado por engano: sempre execute `./compilar.sh`
antes de gerar pacotes ou de testar o sistema.

## Configuração do kernel

O kernel parte de `make tinyconfig` e recebe o fragmento
`kernel/bolinux.fragmento`, mesclado por `scripts/kconfig/merge_config.sh`.
Em seguida, `make olddefconfig` resolve as dependências.

O fragmento habilita apenas o essencial:

- x86_64, SMP e multiusuário;
- console serial (8250) e console de vídeo (VT/framebuffer);
- rede TCP/IP (`CONFIG_NET`, `CONFIG_INET`, `CONFIG_PACKET`) com
  endereço por DHCP (`CONFIG_IP_PNP`, `CONFIG_IP_PNP_DHCP`) e placas
  e1000/e1000e/8139too/virtio-net;
- disco IDE do QEMU e raiz UltraFS (`CONFIG_ATA`, `CONFIG_ATA_PIIX`,
  `CONFIG_BLK_DEV_SD`, `CONFIG_ULTRAFS_FS`) e NVMe (`CONFIG_NVME_CORE`,
  `CONFIG_BLK_DEV_NVME`) para o disco interno de notebooks;
- inicialização UEFI (`CONFIG_EFI`, `CONFIG_EFI_STUB`) e console no
  framebuffer da UEFI (`CONFIG_FB`, `CONFIG_FB_EFI`,
  `CONFIG_FRAMEBUFFER_CONSOLE`);
- sem initramfs (`CONFIG_BLK_DEV_INITRD=n`);
- `procfs`, `devtmpfs` (montados em `/info` e `/dis`) e `tmpfs` (raiz em
  RAM no modo ao vivo) - e `sysfs` habilitado no kernel (exigido pelo
  USB), mas não montado;
- ACPI (desligar/reiniciar) e PCI;
- `CONFIG_MOUSE_PS2` + `CONFIG_INPUT_MOUSEDEV`: o mouse PS/2 do QEMU,
  entregue ao `sergra` em `/dev/input/mice`;
- chamadas de sistema usadas pela libc (futex, epoll, signalfd etc.);
- identidade `CONFIG_LOCALVERSION="-BoLinux"` e hostname `BoLinux`.

O `/inicio/boiniciar.conf` passa ao kernel:

```
console=tty0 console=ttyS0,115200 quiet loglevel=0 vt.global_cursor_default=0 root=/dev/sda rootfstype=ultrafs ro rootwait=15 ip=dhcp carrier_timeout=10 init=/iniciar
```

Ou seja: o UltraFS é montado como sistema raiz, somente leitura, e o
PID 1 é o `/iniciar` que está nele. No modo ao vivo o init
copia o sistema para a RAM; no sistema instalado ele remonta a partição
em leitura e escrita. O `quiet loglevel=0` silencia o kernel por completo:
nada aparece na tela; avisos e erros (ACPI etc.) ficam no `dmesg`. O
`vt.global_cursor_default=0` desliga o cursor piscante dos consoles de
texto. Com `CONFIG_FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER=y`, o console de
vídeo não redesenha a tela ao assumir o framebuffer: a mensagem
`Configurando o 7.3.9-BoLinux`, desenhada pelo BoIniciar antes de iniciar
o kernel, permanece visível até o shell começar - sem instante de tela
preta com cursor piscando.

Para ver ou alterar a configuração final:

```bash
make -C linux-7.3.9 O=build/kernel menuconfig   # ou nconfig, xconfig
```

Depois basta rodar `./compilar.sh` novamente.

## Recompilação incremental

- O kernel é recompilado apenas o necessário (o diretório `build/kernel`
  é preservado).
- Os programas e a árvore raiz são refeitos sempre.
- A imagem é recriada sempre (o conteúdo anterior da imagem é descartado).

## Limpeza completa

```bash
rm -rf build BoLinux.img
```

A próxima compilação parte do zero (pode levar alguns minutos a mais por
causa da configuração inicial do kernel).

## Solução de problemas

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `Ferramentas ausentes: ...` | Pacote não instalado |
| `precisa ser executado como root` | Falta `sudo` | `sudo ./compilar.sh`. |
| `losetup: cannot find an unused loop device` | Sem loop livre | Libere dispositivos ou reinicie o ambiente. |
| Erro de headers (`stdio.h` não encontrado) | `libc6-dev` ausente/quebrado | Reinstale os headers |
| Erro ao montar a imagem | Partição ainda montada | `umount build/montagem` e `losetup -a` para conferir. |
