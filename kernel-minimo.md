# Kernel mínimo: Linux 7.3.9-BoLinux

O BoLinux usa o kernel Linux presente em `linux-7.3.9/`, **sem modificar o
código-fonte**, compilado com uma configuração mínima própria. O
resultado é um `bzImage` pequeno (cerca de 1,7 MB) com tudo o que o
sistema precisa embutido.

## Como a configuração é montada

1. `make tinyconfig` - configuração mínima do próprio kernel.
2. `kernel/bolinux.fragmento` é mesclado com
   `scripts/kconfig/merge_config.sh`.
3. `make olddefconfig` resolve as dependências.

A compilação é **fora da árvore** (`make O=build/kernel`), então
`linux-7.3.9/` permanece intacto.

## O que o fragmento habilita

| Grupo | Opções principais | Para quê |
| --- | --- | --- |
| Plataforma | `64BIT`, `SMP`, `NR_CPUS=4`, `MULTIUSER` | x86_64 com mais de um processador. |
| Consoles | `TTY`, `VT`, `VT_CONSOLE`, `SERIAL_8250`, `SERIAL_8250_CONSOLE` | Console de vídeo (tty1) e serial (ttyS0). |
| Gráfico | `FB`, `FB_EFI`, `FRAMEBUFFER_CONSOLE`, `FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`, `FB_DEVICE` | Console gráfico e tela do `sergra` pelo framebuffer da UEFI (`/dev/fb0`); o takeover adiado preserva a tela do BoIniciar (mensagem de boot, sem cursor piscando) até o shell escrever nela. |
| Teclado | `INPUT`, `INPUT_KEYBOARD`, `KEYBOARD_ATKBD` | Teclado do console. |
| Mouse e touchpad | `INPUT_MOUSE`, `MOUSE_PS2`, `INPUT_MOUSEDEV`, `X86_INTEL_LPSS`, `I2C`, `I2C_DESIGNWARE_PLATFORM`, `PINCTRL_TIGERLAKE`, `I2C_HID`, `I2C_HID_ACPI`, `HID_MULTITOUCH` | Mouse PS/2 do QEMU e touchpad I2C-HID de notebooks Intel entregues em `/dev/input/mice`. |
| Execução | `BINFMT_ELF`, `BINFMT_SCRIPT` | Rodar os programas ELF do BoLinux. |
| Disco e UltraFS | `BLOCK`, `ATA`, `ATA_PIIX`, `SATA_AHCI`, `SCSI`, `BLK_DEV_SD`, `NVME_CORE`, `BLK_DEV_NVME`, `ULTRAFS_FS` | Discos IDE, SATA e NVMe (QEMU, VirtualBox, notebooks) e raiz UltraFS. |
| UEFI | `EFI`, `EFI_STUB`, `FB`, `FB_EFI`, `FRAMEBUFFER_CONSOLE` | Boot pelo BoIniciar e console no framebuffer da UEFI. |
| USB | `USB`, `XHCI/EHCI/OHCI/UHCI_HCD`, `USB_STORAGE`, `USB_UAS`, `HID`, `USB_HID`, `PCI_MSI` | Boot de pendrive em máquinas reais (inclui pendrives USB 3.0 com UAS); o xHCI moderno precisa de MSI/MSI-X. |
| Sistemas de arquivos | `PROC_FS`, `DEVTMPFS`, `DEVTMPFS_MOUNT`, `SYSFS`, `SHMEM`, `TMPFS` | `/info`, `/dis` e a raiz em RAM no modo ao vivo. |
| Desligar/reiniciar | `ACPI`, `PCI` | `desligar` e `reiniciar`. |
| Rede | `NET`, `INET`, `PACKET`, `UNIX`, `IP_PNP`, `IP_PNP_DHCP`, `E1000`, `E1000E`, `8139TOO`, `PCNET32`, `NE2K_PCI`, `VIRTIO_NET` | Pilha TCP/IP com endereço por DHCP; placas de QEMU, VirtualBox (e1000/PCnet) e Limbo (NE2000/PCnet/RTL8139). |
| Chamadas de sistema | `FUTEX`, `EPOLL`, `SIGNALFD`, `EVENTFD`, `TIMERFD`, `POSIX_TIMERS` | Usadas pela libc e pelos programas. |
| Identidade | `LOCALVERSION="-BoLinux"`, `DEFAULT_HOSTNAME="BoLinux"` | `uname -r` → `7.3.9-BoLinux`. |

## Decisões que moldam o kernel

- **Sem módulos:** tudo o que é necessário está embutido no `bzImage`;
  não há `/lib/modules` no sistema.
- **Sem initramfs** (`CONFIG_BLK_DEV_INITRD=n`): a raiz é a própria
  raiz UltraFS (na imagem ou na partição instalada), montada direto
  pelo kernel.
- **`sysfs` habilitado mas não montado:** é exigido pela enumeração de
  dispositivos USB. O BoLinux monta apenas `proc`, `devtmpfs`, `devpts` e
  `tmpfs`.
- **`/dev` montado pelo kernel:** `DEVTMPFS_MOUNT` faz o kernel montar o
  `devtmpfs` em `/dev`; o init move essa montagem para `/dis` para manter
  os nomes em português.
- **DHCP só com cabo conectado:** `carrier_timeout=10` na linha de comando
  do kernel; se não houver portadora (cabo fora), o `ipconfig.c` do kernel
  pula a configuração de rede em vez de esperar os tempos de repetição do
  DHCP antes de montar a raiz.

## O kernel na imagem

- O binário comprimido fica em `build/kernel/arch/x86/boot/bzImage` e é
  copiado para `/inicio/vmlinuz` dentro da imagem.
- O menu do BoIniciar carrega `/inicio/vmlinuz`.
- O `boinstall` pode selecionar entre kernels existentes em `/inicio`.

## Ver ou alterar a configuração

```bash
make -C linux-7.3.9 O=build/kernel menuconfig   # ou nconfig, xconfig
./compilar.sh                                   # recompila a imagem
```

Para mudanças permanentes, edite `kernel/bolinux.fragmento` - assim a
configuração é reproduzível do zero.
