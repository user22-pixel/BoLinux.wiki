# Instalador: `boinstall`

O `boinstall` instala o BoLinux em um disco de verdade. É o programa
`/programas/boinstall` (código em `sistema/boinstall/`), aberto pelo
comando `boinstall` do shell.

> **Só funciona no sistema ao vivo (`BoLinux.img`).** Com o BoLinux já
> instalado no disco, o comando se recusa a abrir.

## Interface

Menu de terminal monocromático (sem cores), no estilo do archinstall:

- duas colunas: as opções à esquerda e a configuração da opção
  selecionada à direita;
- menus navegáveis com as setas, Enter seleciona;
- `s` volta ao menu anterior (ou sai, no menu principal);
- confirmações e barra de progresso.

### Opções do menu principal

| Opção | O que faz |
| --- | --- |
| **Configuração de disco** | Escolhe o disco de destino e o tamanho da partição (todo o disco ou um tamanho fixo). Fica marcado `[x]` quando configurado. |
| **Gerenciador de inicialização** | Seleciona o SYSLINUX (BIOS/MBR), o único suportado. |
| **Kernel** | Seleciona um kernel existente em `/inicio`. |
| **Instalar** | Mostra o resumo, pede confirmação e executa. |
| **Sair** | Sai do instalador. |

## O que a instalação faz

1. **Particiona** gravando uma MBR com uma partição ativa a partir de
   1 MiB. O código MBR do SYSLINUX é embutido na compilação do BoLinux
   (`build/gerado/mbr_bin.h`, gerado pelo `compilar.sh`).
2. **Clona o disco do sistema ao vivo** (`BoLinux.img`, montado somente
   leitura em `/imagem`) para a partição: o disco recebe o sistema
   padrão (área FAT de boot + raiz UltraFS), sem as alterações feitas na
   RAM.
3. **Ajusta a inicialização:** o `syslinux.cfg` instalado passa a usar
   `root=/dev/sda1` e `rw`; a VBR FAT recebe o início real da partição no
   campo de setores ocultos do BPB.
4. **Expande o UltraFS** para toda a partição
   (`ultrafs-expandir --deslocamento 16777216`), para o sistema usar todo
   o espaço do disco em vez de ficar no tamanho exato da imagem.
5. Deixa o disco inicializável (SYSLINUX).

## Segurança

- Pede confirmação antes de qualquer escrita.
- Nunca aceita o disco em uso como destino.
- Todo o conteúdo do disco escolhido é apagado.

## Modo automático

Para testes no QEMU, sem menus:

```bash
boinstall --automatico /dev/sdb
```

## Limitações desta versão

- Só BIOS/MBR (sem UEFI).
- Uma única partição (área FAT de boot + raiz UltraFS).
- Sem LVM, criptografia ou outros sistemas de arquivos.
- O disco instalado deve ser o primeiro no boot (`/dev/sda`), pois a
  configuração aponta para `/dev/sda1`.

## Testando a instalação no QEMU

O `rodar.sh` anexa um segundo disco (`disco-instalacao.img`, 64 MiB) justamente para isso:

- o arquivo é criado **apenas uma vez** - se já existir, nunca é apagado,
  recriado ou redimensionado;
- o sistema instalado nele sobrevive entre execuções.

No shell ao vivo, use `boinstall` (ou `boinstall --automatico /dev/sdb`)
e depois reinicie escolhendo o disco instalado no QEMU.

## Código

| Arquivo | Papel |
| --- | --- |
| `sistema/boinstall/boinstall.c` | Menus e fluxo da instalação. |
| `sistema/boinstall/menu.c/.h` | Interface de terminal (menus, avisos, progresso). |
| `sistema/boinstall/instalar.c/.h` | Cópia do sistema e ajuste da inicialização. |
| `sistema/biblioteca/disco.c/.h` | Discos, MBR e partições (`libdisco.bib`). |
| `sistema/biblioteca/terminal.c/.h` | Modo bruto e teclas (`libterminal.bib`). |

Veja também [execucao.md](execucao.md#instalando-no-disco-boinstall).
