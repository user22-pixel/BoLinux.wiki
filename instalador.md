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
| **Gerenciador de inicialização** | Seleciona o BoIniciar (UEFI), o bootloader do BoLinux. |
| **Kernel** | Seleciona um kernel existente em `/inicio`. |
| **Instalar** | Mostra o resumo, pede confirmação e executa. |
| **Sair** | Sai do instalador. |

## O que a instalação faz

1. **Particiona** gravando uma MBR com uma partição Linux a partir de
   1 MiB (sem código de boot: a inicialização é do firmware UEFI).
2. **Clona o disco do sistema ao vivo** (`BoLinux.img`, montado somente
   leitura em `/imagem`) para a partição: o disco recebe o sistema
   padrão (volume UltraFS), sem as alterações feitas na RAM.
3. **Ajusta a inicialização:** o `/inicio/boiniciar.conf` instalado passa
   a usar `root=/dev/sda1` e `rw`.
4. **Expande o UltraFS** para toda a partição (`ultrafs-expandir`), para o
   sistema usar todo o espaço do disco em vez de ficar no tamanho exato
   da imagem.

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

- Uma única partição UltraFS (UEFI).
- O firmware UEFI precisa carregar o `BoIniciar.efi` (no QEMU, pelo
  mecanismo `-kernel`; em hardware real, pela ESP do firmware).
- O instalador não grava o bootloader em uma ESP: o disco instalado é
  lido pelo BoIniciar quando o firmware o carrega.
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
