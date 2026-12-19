# Execução

## No QEMU (terminal)

```bash
./rodar.sh
```

O script executa:

```bash
qemu-system-x86_64 \
    -m 256M \
    -drive file=BoLinux.img,format=raw,if=ide \
    -boot c \
    -nographic
```

| Opção | Significado |
| --- | --- |
| `-m 256M` | 256 MB de memória RAM para o BoLinux. |
| `-drive file=...` | Usa a imagem de disco crua como disco IDE. |
| `-boot c` | Inicializa pelo disco rígido. |
| `-nographic` | Console serial no terminal atual (sem janela gráfica). |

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
`/programas/bolsh`, `/configuracoes/usuarios`, `/inicio/vmlinuz` etc.
Alterações feitas nos arquivos da imagem valem para o próximo boot.

O FAT foi escolhido justamente porque aceita as opções `uid=`/`gid=`
que o udevil do Puppy passa ao montar imagens - sistemas de arquivos
Linux como ext2/ext4/btrfs rejeitam essas opções.

> **Atenção:** não monte a imagem enquanto o QEMU estiver rodando com ela,
> para evitar corrupção do sistema de arquivos.

## Primeiro contato

Ao iniciar você verá (o `bolsh` limpa a tela do init e reexibe a
identificação):

```
BoLinux v0.1 Build 0.2.2026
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
| `sergra` | Abre o servidor gráfico: tela preta em modo gráfico 1366×768 (o QEMU alinha para 1360×768). Saia apertando Alt Gr. |

Os demais comandos (`listar`, `ler`, `cd`, `memoria` etc.) serão
introduzidos em builds futuras.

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
