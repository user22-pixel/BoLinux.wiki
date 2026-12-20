# Dependências do BoLinux

Esta página lista tudo o que é necessário para compilar e executar o
BoLinux v0.1 a partir do código-fonte.

## Sistema anfitrião

| Requisito | Por quê |
| --- | --- |
| Linux x86_64 | O kernel é compilado para x86_64. |
| Acesso root (`sudo`) | O `compilar.sh` monta a imagem de disco com `losetup` + `mount`. |
| Dispositivos de loop | Necessários para formatar e popular a imagem de disco. |
| ~3 GB de espaço livre | Kernel 1,8 GB + build ~130 MB + imagem (~16 MiB de boot + raiz) + margem. |
| ~512 MB de RAM para o QEMU | A execução padrão usa 256 MB (`-m 256M`). |

## Ferramentas de compilação

| Ferramenta | Pacote (Debian/Trixie) | Uso no projeto |
| --- | --- | --- |
| `gcc` | `build-essential` | Compila o init e o shell bolsh. |
| `make` | `build-essential` | Compila o kernel. |
| `ld` | `build-essential` (binutils) | Linka os programas e o kernel. |
| Headers da libc | `libc6-dev` | `<stdio.h>`, `<unistd.h>`, etc. |
| Headers do Linux | `linux-libc-dev` | Headers `linux/*` usados pela libc. |
| `flex`, `bison` | `flex`, `bison` | Ferramentas do Kconfig do kernel. |
| `bc`, `perl`, `python3` | `bc`, `perl`, `python3` | Scripts do processo de build do kernel. |
| `libelf-dev` | `libelf-dev` | Construção de objetos ELF do kernel. |
| `dd`, `find` | `coreutils` / `findutils` | Criação da imagem e coleta de arquivos. |

## Ferramentas de disco e bootloader

| Ferramenta | Pacote | Uso no projeto |
| --- | --- | --- |
| `mkfs.vfat` | `dosfstools` | Formata a área FAT de boot. |
| `losetup` | `util-linux` | Associa a imagem a um dispositivo de loop. |
| `mount`, `umount` | `util-linux` | Monta a imagem para instalar o sistema. |
| `syslinux` | `syslinux` | Instala o carregador de boot (BIOS) na imagem. |
| `menu.c32`, `libutil.c32` | `syslinux-common` | Módulos do menu de inicialização. |

## Emulador (execução)

| Ferramenta | Pacote | Uso no projeto |
| --- | --- | --- |
| `qemu-system-x86_64` | `qemu-system-x86` | Executa a imagem `BoLinux.img`. |
| `qemu-img` (opcional) | `qemu-utils` | Conversão/inspção da imagem, se necessário. |

## Observações

- O kernel do BoLinux é compilado com uma configuração mínima e **sem
  módulos**, por isso `libssl-dev`, `dwarves`/`pahole` e `nasm` não são
  necessários.
- Neste ambiente de desenvolvimento (Puppy 2606 com repositórios Debian
  Trixie) foi necessário reinstalar os headers de desenvolvimento, que
  estavam registrados no dpkg mas ausentes do sistema. Veja
  [instalacao.md](instalacao.md).
