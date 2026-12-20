# Instalação das dependências

## Instalação padrão (Debian, Ubuntu ou derivados)

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential flex bison bc perl python3 libelf-dev \
    dosfstools mtools \
    qemu-system-x86 qemu-utils ovmf
```

> Em distribuições que não usam apt, instale os pacotes equivalentes
> descritos em [dependencias.md](dependencias.md).

## Verificação rápida

```bash
for t in gcc make ld objcopy truncate du find mkfs.vfat mmd mcopy sfdisk qemu-system-x86_64; do
    command -v "$t" >/dev/null && echo "OK   $t" || echo "FALTA $t"
done
[[ -f /usr/share/OVMF/OVMF_CODE_4M.fd ]] && echo "OK   OVMF" || echo "FALTA OVMF (pacote ovmf)"
```

Se todas as linhas começarem com `OK`, o ambiente está pronto.

## Observações deste ambiente (Puppy 2606)

O ambiente de desenvolvimento deste projeto é um Puppy Linux com
repositórios Debian Trixie. Dois ajustes foram necessários:

1. O `libc6-dev` e o `linux-libc-dev` estavam registrados no `dpkg`, mas os
   arquivos em `/usr/include` não existiam. A correção foi reinstalar os
   pacotes na mesma versão:

   ```bash
   apt-get install --reinstall -y libc6-dev=2.41-12+deb13u5
   apt-get install --reinstall -y --allow-change-held-packages linux-libc-dev=6.12.118-1
   ```

2. O `libssl-dev` tinha conflito de versão com a `libssl3t64` do sistema.
   Ele **não é necessário** para este kernel mínimo (sem módulos e sem
   assinatura de módulos), então foi deixado de fora.

## Diretório do kernel

O código-fonte do kernel já está no projeto em `linux-7.3.9/`. Ele não é
modificado: a compilação é feita fora da árvore (`make O=build/kernel`).
