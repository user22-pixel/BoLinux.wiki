# UltraFS

O UltraFS é o sistema de arquivos próprio do BoLinux, projetado e
implementado do zero - sem EXT4, FAT32, NTFS, SquashFS ou qualquer formato
existente como base. Ele guarda o sistema raiz do BoLinux dentro de
`BoLinux.img` e na partição instalada.

## Visão geral

- Blocos de 4096 bytes, organização Little-endian.
- Assinatura de identificação `ULTRAFS` no superbloco (com cópia de
  segurança no segundo bloco).
- CRC32C (Castagnoli) em todos os blocos de metadados.
- Superbloco com geometria do volume, tabela de inodes, bitmap de alocação e
  journal.
- Inodes de 256 bytes (16 por bloco) com permissões POSIX, dono, tempos e
  quatro extensões diretas.
- Extensões contíguas + blocos de índice encadeados para arquivos grandes.
- Diretórios como arquivos de blocos `UDIR` com entradas variáveis
  reaproveitáveis.
- Journal próprio (write-ahead log) com recuperação após queda.
- Expansão do volume para ocupar todo o dispositivo.

O projeto completo fica em `UltraFS/` na raiz do repositório, com núcleo,
ferramentas, driver do kernel, testes e documentação detalhada
(`UltraFS/docs/`).

## Como o BoLinux usa

A imagem `BoLinux.img` é um disco UEFI (MBR): ESP FAT na primeira
partição e um volume UltraFS com todo o sistema na segunda. O BoIniciar,
o bootloader próprio do BoLinux, lê o kernel diretamente do UltraFS.

O kernel monta o UltraFS com `rootfstype=ultrafs` (o `offset=` existe
para volumes que não começam no início do dispositivo). No sistema
instalado a raiz é a segunda partição do disco, encontrada por
`PARTUUID`, e o `boinstall` expande o UltraFS até o fim dela. A primeira
partição é a ESP (FAT), usada apenas pelo firmware para carregar o
BoIniciar.

A imagem é gerada no tamanho exato do conteúdo (sem espaço vazio no fim).
O `disco-instalacao.img` não é alterado - o instalador grava no destino
escolhido.

## Ferramentas

| Ferramenta | Papel |
| --- | --- |
| `mkfs.ultrafs` | formata um arquivo ou dispositivo |
| `ultrafs` | lista, lê, grava, copia árvores, permissões |
| `fsck.ultrafs` | verifica e repara |
| `ultrafs-expandir` | cresce até o tamanho do dispositivo ou recorta |

```bash
make -C UltraFS            # compila
make -C UltraFS testes     # roda os testes
UltraFS/bin/ultrafs info BoLinux.img
```

## Driver no kernel

O driver fica em `UltraFS/kernel` e é integrado à árvore `linux-7.3.9/`
por `UltraFS/scripts/integrar-kernel.sh` (feito automaticamente pelo
`compilar.sh` quando necessário). Ele registra o UltraFS no VFS e reutiliza
o mesmo núcleo portável das ferramentas.

## Documentação detalhada

- `UltraFS/docs/formato.md` - formato em disco.
- `UltraFS/docs/journal.md` - journal e recuperação.
- `UltraFS/docs/arquitetura.md` - camadas do núcleo.
- `UltraFS/docs/ferramentas.md` - uso das ferramentas.
- `UltraFS/docs/kernel.md` - driver do kernel.
