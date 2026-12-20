# Dependências do BoLinux

Esta página lista tudo o que é necessário para compilar e executar o
BoLinux v0.2 a partir do código-fonte.

## Sistema anfitrião

| Requisito | Por quê |
| --- | --- |
| Linux x86_64 | O kernel é compilado para x86_64. |
| ~3 GB de espaço livre | Kernel 1,8 GB + build ~130 MB + imagem + margem. |
| ~512 MB de RAM para o QEMU | A execução padrão usa 256 MB (`-m 256M`). |

## Ferramentas de compilação

| Ferramenta | Pacote (Debian/Trixie) | Uso no projeto |
| --- | --- | --- |
| `gcc` | `build-essential` | Compila o init, o shell bolsh e o BoIniciar. |
| `make` | `build-essential` | Compila o kernel e o BoIniciar. |
| `ld`, `objcopy` | `build-essential` (binutils) | Linka os programas, o kernel e o bootloader UEFI. |
| Headers da libc | `libc6-dev` | `<stdio.h>`, `<unistd.h>`, etc. |
| Headers do Linux | `linux-libc-dev` | Headers `linux/*` usados pela libc. |
| `flex`, `bison` | `flex`, `bison` | Ferramentas do Kconfig do kernel. |
| `bc`, `perl`, `python3` | `bc`, `perl`, `python3` | Scripts do processo de build do kernel. |
| `libelf-dev` | `libelf-dev` | Construção de objetos ELF do kernel. |
| `truncate`, `dd`, `find` | `coreutils` / `findutils` | Criação da imagem e coleta de arquivos. |
| `mkfs.vfat` | `dosfstools` | Formata a ESP (16 MiB) embutida na imagem. |
| `mmd`, `mcopy` | `mtools` | Copia `/EFI/BOOT/BOOTX64.EFI` para a ESP sem montá-la. |
| `sfdisk` | `fdisk` (util-linux) | Cria a MBR da imagem de pendrive (`BoLinux-uefi.img`). |

## Emulador (execução)

| Ferramenta | Pacote | Uso no projeto |
| --- | --- | --- |
| `qemu-system-x86_64` | `qemu-system-x86` | Executa a imagem `BoLinux.img`. |
| `qemu-img` (opcional) | `qemu-utils` | Conversão/inspeção da imagem, se necessário. |
| Firmware OVMF | `ovmf` | Firmware UEFI usado pelo QEMU (`/usr/share/OVMF`). |

## Observações

- O kernel do BoLinux é compilado com uma configuração mínima e **sem
  módulos**, por isso `libssl-dev`, `dwarves`/`pahole` e `nasm` não são
  necessários.
- Neste ambiente de desenvolvimento (Puppy 2606 com repositórios Debian
  Trixie) foi necessário reinstalar os headers de desenvolvimento, que
  estavam registrados no dpkg mas ausentes do sistema. Veja
  [instalacao.md](instalacao.md).
