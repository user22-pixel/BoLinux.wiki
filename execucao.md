# Execução

## No QEMU (terminal)

```bash
./rodar.sh
```

O script executa (firmware UEFI OVMF):

```bash
qemu-system-x86_64 \
    -m 256M \
    -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
    -drive if=pflash,format=raw,file=build/OVMF_VARS.fd \
    -kernel BoIniciar/bin/BoIniciar.efi \
    -drive file=BoLinux.img,format=raw,if=ide,index=0 \
    -drive file=disco-instalacao.img,format=raw,if=ide,index=1 \
    -nic user,model=e1000 \
    -nographic
```

| Opção | Significado |
| --- | --- |
| `-m 256M` | 256 MB de memória RAM para o BoLinux. |
| `-drive if=pflash,...OVMF_CODE...` | Firmware UEFI (OVMF), somente leitura. |
| `-drive if=pflash,...OVMF_VARS...` | NVRAM do firmware; `rodar.sh` copia o arquivo padrão para `build/OVMF_VARS.fd` na primeira execução. |
| `-kernel BoIniciar/bin/BoIniciar.efi` | Entrega o bootloader ao firmware pelo mecanismo de kernel do QEMU (fw_cfg) - sem nenhuma partição FAT. |
| `-drive file=BoLinux.img,...` | Usa a imagem UltraFS crua como disco IDE principal. |
| `-drive file=disco-instalacao.img,...` | Segundo disco, para instalar o BoLinux com o `boinstall`. |
| `-nic user,model=e1000` | Placa de rede virtual; o kernel recebe endereço por DHCP (10.0.2.15 na rede do QEMU). |
| `-nographic` | Console serial no terminal atual (sem janela gráfica). |

O `disco-instalacao.img` (1 GiB) é criado apenas uma vez: se já existir,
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

## Outros emuladores e hipervisores

A imagem é um disco UEFI: GPT com uma **ESP FAT mínima** (o BoIniciar em
`/EFI/BOOT/BOOTX64.EFI`) e o volume UltraFS com o sistema. O firmware
precisa ser **UEFI** e carrega o `BoIniciar.efi` da ESP (o bootloader
entende o UltraFS). O BoIniciar localiza o UltraFS na segunda partição e
passa ao kernel o `root=PARTUUID=`, então qualquer disco serve (SATA,
USB, NVMe) e ele não precisa ser o primeiro.

### VirtualBox

Testado com controlador IDE e SATA (AHCI):

1. Converta a imagem crua para o formato da VirtualBox:

   ```bash
   VBoxManage convertfromraw BoLinux.img BoLinux.vdi --format VDI
   ```

   A conversão copia a imagem: o que acontece na máquina virtual não
   altera o `BoLinux.img`.

2. Crie uma máquina Linux x86_64 com pelo menos 256 MB de RAM.
3. Em **Sistema**, escolha o firmware **EFI** (UEFI).
4. Em **Armazenamento**, anexe o `BoLinux.vdi` a um controlador **IDE**
   ou **SATA (AHCI)** como disco rígido.
5. O firmware precisa carregar o `BoIniciar.efi`: copie-o para a ESP da
   máquina virtual (ou use o shell UEFI para executá-lo do disco).
6. Opcional: habilite a **porta serial** (saída para arquivo) para
   acompanhar o console.
7. Inicie a máquina.

Dicas:

- O console de texto funciona na janela da VirtualBox; a janela do
  `sergra` usa o framebuffer UEFI (GOP) e abre quando o firmware oferece
  um console gráfico (GOP).
- Para testar o `boinstall`, anexe um segundo disco à máquina virtual.

### Limbo PC Emulator (Android)

O Limbo é baseado no QEMU, então usa as mesmas peças que ele:

- CPU x86_64;
- disco IDE apontando para o `BoLinux.img` (imagem crua);
- console gráfico UEFI (GOP) para a janela do `sergra`;
- placa de rede NE2000, PCnet, RTL8139, e1000 ou virtio-net (todas
  suportadas pelo kernel).

### Pendrive ou hardware real

A `BoLinux.img` é um disco com tabela GPT, uma **ESP FAT mínima**
(16 MiB, com `/EFI/BOOT/BOOTX64.EFI` = BoIniciar) e o volume UltraFS com o
sistema - a mesma imagem do QEMU serve para pendrive/hardware real:

```bash
# troque /dev/sdX pelo pendrive certo - todo o conteúdo será apagado
sudo dd if=BoLinux.img of=/dev/sdX bs=4M conv=fsync status=progress
```

> **Atenção:** troque `/dev/sdX` pelo dispositivo certo. Prefira um
> pendrive.

A inicialização em hardware real é por **UEFI**: o firmware carrega o
aplicativo de boot da ESP (o caminho padrão `\EFI\BOOT\BOOTX64.EFI` não
precisa de entrada na NVRAM). O BoIniciar localiza o UltraFS na segunda
partição e o kernel a monta por `PARTUUID` - o disco não precisa ser o
primeiro e pode ser USB, SATA ou NVMe. Para instalar no disco interno,
use o `boinstall` ([instalador.md](instalador.md)); ele grava a mesma
estrutura (ESP + UltraFS) no destino.

### Hardware real testado

O BoLinux foi iniciado por pendrive UEFI em um **notebook Samsung
750XGK** (Intel Raptor Lake-P, disco NVMe, 8 GB de RAM). Funciona: boot
pelo firmware, menu do BoIniciar, kernel, console de vídeo UEFI e shell.

Limitações observadas nesse hardware:

| Item | Situação |
| --- | --- |
| `sergra` (interface gráfica) | Usa o framebuffer da UEFI (GOP); abre quando o firmware oferece console gráfico - se não abrir, use o console de texto. |
| Rede cabeada | Requer o driver da placa - RTL8111/8168 usa `r8169` (habilitado no kernel). |
| Wi-Fi | Não suportado (sem firmware/módulos). |
| `reiniciar` / `desligar` | Dependem do reset ACPI/EFI do firmware; podem demorar. Em investigação. |

Se o firmware travar antes do menu, o BoIniciar grava um diagnóstico em
`BOINICIAR.LOG` na ESP do pendrive.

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

O `BoLinux.img` é um disco GPT: ESP FAT na primeira partição e o volume
UltraFS na segunda, a partir de 17 MiB (`17825792` bytes). Use as
ferramentas do projeto com `--deslocamento`:

```bash
UltraFS/bin/ultrafs --deslocamento 17825792 ls -l BoLinux.img /
UltraFS/bin/ultrafs --deslocamento 17825792 ls -l BoLinux.img /inicio
UltraFS/bin/ultrafs --deslocamento 17825792 cat BoLinux.img /configuracoes/usuarios
UltraFS/bin/fsck.ultrafs --deslocamento 17825792 BoLinux.img
```

Também é possível montá-lo com o kernel do BoLinux (driver UltraFS):

```bash
sudo mount -t ultrafs -o loop,offset=17825792 BoLinux.img /mnt/BoLinux
sudo umount /mnt/BoLinux
```

> **Atenção:** não monte a imagem enquanto o QEMU estiver rodando com ela,
> para evitar corrupção do sistema de arquivos.

## Primeiro contato

Ao iniciar você verá (o `bolsh` limpa a tela do init e reexibe a
identificação):

```
BoLinux v0.2 Build 0.15.2026
Digite "ajuda" para ver os comandos disponíveis.

BoLinux:/#
```

Digite `ajuda` para ver os comandos. As setas ↑/↓ percorrem o
histórico de comandos e ←/→ movem o cursor de texto na linha (Home/End,
Delete e Backspace também funcionam).

| Comando | Função |
| --- | --- |
| `ajuda` | Lista todos os comandos disponíveis. |
| `limpar` | Limpa a tela e reexibe a identificação. |
| `desligar` | Desliga o sistema. |
| `reiniciar` | Reinicia o sistema. |
| `sergra -bolsh` | Abre a janela gráfica com o `bolsh` dentro, em modo gráfico 1366×768 (o QEMU alinha para 1360×768). A janela pode ser movida arrastando a barra de título e redimensionada arrastando o canto inferior direito. O X da barra de título (ou o comando `sair`, ou Alt Gr) fecha a janela e volta ao texto. |
| `sair` | Sai da janela do `sergra -bolsh`. Só existe dentro dela. |
| `boinstall` | Instala o BoLinux em um disco: particiona, copia o sistema e deixa o disco inicializável (menus de terminal). |
| `bop listar` | Consulta o repositório do catálogo pela internet (HTTPS), valida o índice assinado e lista os pacotes numerados. |
| `bop instalar <n>` | Baixa e instala o pacote de número n (o mesmo número do `bop listar`), pedindo confirmação (`s` = sim, `n` = não); ao final, avisa que as alterações só aparecem após reiniciar e pergunta se deseja reiniciar agora. |

Os demais comandos (`listar`, `ler`, `cd`, `memoria` etc.) serão
introduzidos em builds futuras.

## Rolando a tela

- **Console de texto (tty1):** a roda do mouse rola (auxiliar `rodamouse`,
  que injeta Shift+Page Up/Down); Shift + Page Up / Page Down também rolam
  o histórico do console (implementado pelo kernel).
- **Console serial (ttyS0):** use a rolagem do terminal do seu computador.
- **Janela do `sergra`:** roda do mouse, Page Up / Page Down e barra de
  rolagem automática - veja [interface-grafica.md](interface-grafica.md).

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
- **[ ] Gerenciador de inicialização**: seleciona o BoIniciar (UEFI),
  o bootloader do BoLinux.
- **[ ] Kernel**: seleciona um kernel existente em `/inicio`.
- **Instalar**: mostra o resumo e pede confirmação. Depois:
  1. grava a GPT com a ESP (16 MiB) e a partição Linux;
  2. grava a ESP com o BoIniciar (`/EFI/BOOT/BOOTX64.EFI`);
  3. clona o disco do sistema ao vivo para a segunda partição (sistema
     padrão, sem as alterações feitas na RAM);
  4. ajusta o `/inicio/boiniciar.conf` instalado para `root=/dev/sdX2`
     e `rw` (o BoIniciar troca por `PARTUUID` no boot).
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
- O disco instalado não precisa ser o primeiro no boot: a raiz é
  encontrada por `PARTUUID`.
- Nesta versão: UEFI, ESP + uma partição UltraFS, sem LVM ou criptografia.

## Teste automatizado (sem interação)

Exemplo que inicializa, executa comandos e desliga:

```bash
{ sleep 8
  printf 'ajuda\n'; sleep 1
  printf 'limpar\n'; sleep 1
  printf 'desligar\n'
} | timeout 60 qemu-system-x86_64 -m 256M \
      -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
      -drive if=pflash,format=raw,file=build/OVMF_VARS.fd \
      -kernel BoIniciar/bin/BoIniciar.efi \
      -drive file=BoLinux.img,format=raw,if=ide \
      -nographic -no-reboot
```

`-no-reboot` faz o QEMU encerrar em vez de reiniciar quando o guest pede
reboot.
