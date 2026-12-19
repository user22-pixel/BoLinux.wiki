# Execução

## No QEMU (terminal)

```bash
./rodar.sh
```

O script executa:

```bash
qemu-system-x86_64 \
    -m 256M \
    -drive file=BoLinux.img,format=raw,if=ide,index=0 \
    -drive file=disco-instalacao.img,format=raw,if=ide,index=1 \
    -nic user,model=e1000 \
    -boot c \
    -nographic
```

| Opção | Significado |
| --- | --- |
| `-m 256M` | 256 MB de memória RAM para o BoLinux. |
| `-drive file=BoLinux.img,...` | Usa a imagem de disco crua como disco IDE principal. |
| `-drive file=disco-instalacao.img,...` | Segundo disco, para instalar o BoLinux com o `boinstall`. |
| `-nic user,model=e1000` | Placa de rede virtual; o kernel recebe endereço por DHCP (10.0.2.15 na rede do QEMU). |
| `-boot c` | Inicializa pelo disco rígido. |
| `-nographic` | Console serial no terminal atual (sem janela gráfica). |

O `disco-instalacao.img` (64 MiB) é criado apenas uma vez: se já existir,
o `rodar.sh` nunca o apaga, recria ou redimensiona - o sistema instalado
nele sobrevive entre execuções.

### Modos de execução

- **Ao vivo (`BoLinux.img`):** na inicialização o sistema inteiro é
  copiado para a memória RAM. O `BoLinux.img` é montado somente leitura e
  nunca é gravado: as alterações feitas no shell ficam só na RAM e somem
  ao reiniciar. A imagem original continua acessível em `/imagem`.
- **Instalado no disco:** iniciando pela partição instalada, as
  alterações são gravadas no disco e sobrevivem ao reiniciar.

### Sair do QEMU

- **Desligar o BoLinux:** digite `desligar` no terminal. O QEMU encerra
  sozinho (ACPI).
- **Forçar saída:** pressione `Ctrl+A` e depois `X`.
- **Monitor do QEMU:** `Ctrl+A` e depois `C`.

## No QEMU (janela gráfica)

```bash
./rodar.sh --janela
```

Requer o backend gráfico do QEMU (pacote `qemu-system-gui` no Debian) e
um ambiente gráfico ativo (`DISPLAY` ou `WAYLAND_DISPLAY`). O BoLinux abre
terminais independentes no console de vídeo (tty1) e no console serial
(ttyS0). Na janela gráfica, use o terminal de vídeo.

## Pelo VS Code

O arquivo `.vscode/tasks.json` define:

| Tarefa | Atalho | Ação |
| --- | --- | --- |
| BoLinux: compilar e executar | `Ctrl+Shift+B` | Roda `./compilar.sh` e, se der certo, abre a janela do QEMU com `./rodar.sh --janela`. |
| BoLinux: compilar | - | Roda apenas `./compilar.sh`. |
| BoLinux: executar no QEMU (terminal) | - | Roda apenas `./rodar.sh`. |
| BoLinux: executar no QEMU (janela) | - | Roda apenas `./rodar.sh --janela`. |

A tarefa padrão de build (executada por `Ctrl+Shift+B`) é
"BoLinux: compilar e executar" e abre o QEMU em janela.

## Abrir a imagem no gerenciador de arquivos

O `BoLinux.img` é uma imagem FAT pura, sem tabela de partições, e contém
o sistema raiz completo em diretórios e arquivos comuns. Ela pode ser
montada diretamente:

```bash
sudo mount -o loop BoLinux.img /mnt/BoLinux
find /mnt/BoLinux
echo "texto" > /mnt/BoLinux/novo-arquivo.txt   # persiste no sistema
sudo umount /mnt/BoLinux
```

No Puppy, abrir a imagem pelo gerenciador de arquivos monta o conteúdo em
`/media/...` (via udevil) e mostra o sistema inteiro: `/iniciar`,
`/programas/bolsh`, `/bib` (bibliotecas `.bib` e carregador),
`/configuracoes/usuarios`, `/inicio/vmlinuz` etc. Alterações feitas nos
arquivos da imagem valem para o próximo boot.

O FAT foi escolhido justamente porque aceita as opções `uid=`/`gid=`
que o udevil do Puppy passa ao montar imagens - sistemas de arquivos
Linux como ext2/ext4/btrfs rejeitam essas opções.

> **Atenção:** não monte a imagem enquanto o QEMU estiver rodando com ela,
> para evitar corrupção do sistema de arquivos.

## Primeiro contato

Ao iniciar você verá (o `bolsh` limpa a tela do init e reexibe a
identificação):

```
BoLinux v0.1 Build 0.7.2026
Digite "ajuda" para ver os comandos disponíveis.

BoLinux:/#
```

Digite `ajuda` para ver os comandos:

| Comando | Função |
| --- | --- |
| `ajuda` | Lista comandos ou detalha um comando. |
| `limpar` | Limpa a tela e reexibe a identificação. |
| `desligar` | Desliga o sistema. |
| `reiniciar` | Reinicia o sistema. |
| `sergra -bolsh` | Abre a janela gráfica com o `bolsh` dentro, em modo gráfico 1366×768 (o QEMU alinha para 1360×768). A janela pode ser movida arrastando a barra de título e redimensionada arrastando o canto inferior direito. O X da barra de título (ou o comando `sair`, ou Alt Gr) fecha a janela e volta ao texto. |
| `sair` | Sai da janela do `sergra -bolsh`. Só existe dentro dela. |
| `boinstall` | Instala o BoLinux em um disco: particiona, copia o sistema e deixa o disco inicializável (menus de terminal). |
| `bop buscar [texto]` | Consulta o repositório do catálogo pela internet (HTTPS), valida o índice assinado e lista os pacotes numerados. `bop listar` lista todos. |
| `bop instalar <n>` | Baixa e instala o pacote de número n (o mesmo número do `bop buscar`), pedindo confirmação (`s` = sim, `n` = não); ao final, avisa que as alterações só aparecem após reiniciar e pergunta se deseja reiniciar agora. |

Os demais comandos (`listar`, `ler`, `cd`, `memoria` etc.) serão
introduzidos em builds futuras.

## Instalando no disco (`boinstall`)

O `boinstall` instala o sistema em um disco de verdade, com menus de
terminal no estilo do archinstall:

```
BoLinux:/# boinstall
```

Menu principal (duas colunas, como no archinstall: as opções ficam à
esquerda e a configuração da opção selecionada à direita, sem cores):

- **[ ] Configuração de disco**: escolhe o disco de destino e o tamanho
  da partição (todo o disco ou um tamanho fixo). Fica marcado `[x]`
  quando configurado.
- **[ ] Gerenciador de inicialização**: seleciona o SYSLINUX
  (BIOS/MBR), o único suportado.
- **[ ] Kernel**: seleciona um kernel existente em `/inicio`.
- **Instalar**: mostra o resumo e pede confirmação. Depois:
  1. grava a MBR com uma partição FAT16 ativa (a partir de 1 MiB);
  2. clona o disco do sistema ao vivo para a partição (sistema padrão,
     sem as alterações feitas na RAM);
  3. ajusta o `syslinux.cfg` instalado para `root=/dev/sda1`.
- **Sair**.

Teclas: as setas navegam, Enter seleciona e `s` volta ao menu anterior
(ou sai, no menu principal).

O `boinstall` só funciona no sistema ao vivo (`BoLinux.img`): com o
BoLinux já instalado no disco, o comando se recusa a abrir (mostra uma
mensagem e volta ao shell).

Também há o modo automático, usado em testes:

```bash
boinstall --automatico /dev/sdb
```

Avisos:

- Todo o conteúdo do disco escolhido é apagado; o instalador se recusa a
  usar o disco em execução.
- O disco instalado deve ser o primeiro no boot (`/dev/sda`), pois a
  configuração aponta para `/dev/sda1`.
- Nesta versão: BIOS/MBR, uma única partição FAT16, sem UEFI, LVM ou
  criptografia.

## Teste automatizado (sem interação)

Exemplo que inicializa, executa comandos e desliga:

```bash
{ sleep 8
  printf 'ajuda\n'; sleep 1
  printf 'limpar\n'; sleep 1
  printf 'desligar\n'
} | timeout 60 qemu-system-x86_64 -m 256M \
      -drive file=BoLinux.img,format=raw,if=ide \
      -nographic -no-reboot
```

`-no-reboot` faz o QEMU encerrar em vez de reiniciar quando o guest pede
reboot.
