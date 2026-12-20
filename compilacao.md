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

1. **Verificação de dependências** - confere as ferramentas, a pasta do
   kernel e o acesso root.
2. **Montagem do sistema raiz** - cria `build/arvore/` em forma natural
   (`iniciar`, `programas/bolsh`, `bib/lib*.bib`, `configuracoes/usuarios`,
   `dev/`) e compila `iniciar`, `bolsh`, `sergra` e `boinstall` com ligação
   dinâmica (carregador `/bib/carregador.bib`, `rpath /bib`). As
   bibliotecas do sistema (`sistema/biblioteca/` e módulos do `bolsh`) são
   compiladas como objetos compartilhados em `build/bibliotecas/lib*.bib`
   (extensão própria `.bib`), copiadas para `/bib` na imagem junto do
   carregador (`carregador.bib`) e da `libc.so.6`. Antes, o código MBR do
   SYSLINUX é convertido em `build/gerado/mbr_bin.h` e embutido no
   `boinstall`/`libdisco`.
3. **Compilação do kernel** - configura e compila `linux-7.3.9/` fora da
   árvore, com saída em `build/kernel/`.
4. **Geração da imagem** - monta uma área FAT16 mínima de boot (kernel em
   `/inicio/vmlinuz`, `syslinux.cfg`, módulos do menu e SYSLINUX), grava o
   sistema raiz inteiro no UltraFS e junta as duas áreas. O UltraFS é
   recortado para o tamanho exato do conteúdo (`ultrafs-expandir --exato`),
   sem espaço vazio. Nenhum pacote é embutido: o repositório é acessado
   pela internet.

## Configuração do kernel

O kernel parte de `make tinyconfig` e recebe o fragmento
`kernel/bolinux.fragmento`, mesclado por `scripts/kconfig/merge_config.sh`.
Em seguida, `make olddefconfig` resolve as dependências.

O fragmento habilita apenas o essencial:

- x86_64, SMP e multiusuário;
- console serial (8250) e console de vídeo (VT/VGA);
- rede TCP/IP (`CONFIG_NET`, `CONFIG_INET`, `CONFIG_PACKET`) com
  endereço por DHCP (`CONFIG_IP_PNP`, `CONFIG_IP_PNP_DHCP`) e placas
  e1000/e1000e/8139too/virtio-net;
- disco IDE do QEMU e raiz UltraFS (`CONFIG_ATA`, `CONFIG_ATA_PIIX`,
  `CONFIG_BLK_DEV_SD`, `CONFIG_ULTRAFS_FS`) - o FAT continua habilitado
  (`CONFIG_VFAT_FS`, `CONFIG_NLS_*`) apenas para a área de boot;
- sem initramfs (`CONFIG_BLK_DEV_INITRD=n`);
- `procfs`, `devtmpfs` (montados em `/info` e `/dis`) e `tmpfs` (raiz em
  RAM no modo ao vivo) - e `sysfs` habilitado no kernel (exigido pelo
  USB), mas não montado;
- ACPI (desligar/reiniciar) e PCI;
- `CONFIG_DEVMEM` (sem `STRICT_DEVMEM`) e `CONFIG_X86_IOPL_IOPERM`, usados
  pelo `sergra` para acessar a memória de vídeo e as portas do VGA;
- `CONFIG_MOUSE_PS2` + `CONFIG_INPUT_MOUSEDEV`: o mouse PS/2 do QEMU,
  entregue ao `sergra` em `/dev/input/mice`;
- chamadas de sistema usadas pela libc (futex, epoll, signalfd etc.);
- identidade `CONFIG_LOCALVERSION="-BoLinux"` e hostname `BoLinux`.

O `syslinux.cfg` passa ao kernel:

```
console=tty0 console=ttyS0,115200 quiet root=/dev/sda rootfstype=ultrafs rootflags=offset=16777216 ro rootwait=15 ip=dhcp init=/iniciar
```

Ou seja: o UltraFS é montado como sistema raiz (começando depois da área
FAT de boot, em `offset=16777216`), somente leitura, e o PID 1 é o
`/iniciar` que está nele. No modo ao vivo o init
copia o sistema para a RAM; no sistema instalado ele remonta a partição
em leitura e escrita. O `quiet` suprime as mensagens informativas do
kernel (como a calibração do TSC); avisos e erros continuam aparecendo.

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
| `Ferramentas ausentes: ...` | Pacote não instalado | Veja [instalacao.md](instalacao.md). |
| `precisa ser executado como root` | Falta `sudo` | `sudo ./compilar.sh`. |
| `losetup: cannot find an unused loop device` | Sem loop livre | Libere dispositivos ou reinicie o ambiente. |
| Erro de headers (`stdio.h` não encontrado) | `libc6-dev` ausente/quebrado | Reinstale os headers (veja [instalacao.md](instalacao.md)). |
| Erro ao montar a imagem | Partição ainda montada | `umount build/montagem` e `losetup -a` para conferir. |
