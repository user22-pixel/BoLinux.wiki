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

1. **Particiona** gravando uma tabela GPT com duas partições a partir de
   1 MiB (sem código de boot: a inicialização é do firmware UEFI):
   - **ESP** (tipo EFI System, 16 MiB) para o bootloader;
   - **Linux** (tipo Linux filesystem) para o sistema UltraFS.
2. **Grava a ESP** com o conteúdo da ESP do sistema em execução (FAT com
   `/EFI/BOOT/BOOTX64.EFI`, que é o BoIniciar): o firmware UEFI inicia o
   disco pelo caminho padrão, sem precisar de entrada na NVRAM.
3. **Clona o disco do sistema ao vivo** (`BoLinux.img`, montado somente
   leitura em `/imagem`) para a segunda partição: o disco recebe o
   sistema padrão (volume UltraFS), sem as alterações feitas na RAM.
4. **Ajusta a inicialização:** o `/inicio/boiniciar.conf` instalado passa
   a usar `root=/dev/sdX2` (a segunda partição) e `rw`. No boot, o
   BoIniciar troca o `root=` pelo `PARTUUID` da partição onde achou o
   UltraFS.
5. **Expande o UltraFS** para toda a partição (`ultrafs-expandir`), para o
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

- Duas partições no disco instalado: ESP (16 MiB, FAT) + UltraFS (UEFI).
- O firmware UEFI carrega `/EFI/BOOT/BOOTX64.EFI` da ESP gravada pelo
  instalador (no QEMU, também funciona pelo mecanismo `-kernel`).
- Sem LVM, criptografia ou outros sistemas de arquivos.
- O disco instalado não precisa ser o primeiro no boot: o BoIniciar passa
  ao kernel o `root=PARTUUID=`, então a posição/disco (SATA, USB, NVMe)
  não importa.

## Testando a instalação no QEMU

O `rodar.sh` anexa um segundo disco (`disco-instalacao.img`, 1 GiB) justamente para isso:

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
| `sistema/biblioteca/disco.c/.h` | Discos, GPT e partições (`libdisco.bib`). |
| `sistema/biblioteca/terminal.c/.h` | Modo bruto e teclas (`libterminal.bib`). |

Veja também [execucao.md](execucao.md#instalando-no-disco-boinstall).
