# Solução de problemas

Problemas conhecidos e o que fazer. Se o sintoma não estiver aqui, veja a
página do assunto ([compilacao.md](compilacao.md),
[execucao.md](execucao.md), [instalador.md](instalador.md),
[rede-e-pacotes.md](rede-e-pacotes.md), [interface-grafica.md](interface-grafica.md)).

## Compilação

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `Ferramentas ausentes: ...` | Pacote não instalado | Instale as dependências ([instalacao.md](instalacao.md)). |
| `precisa ser executado como root` | Falta `sudo` | `sudo ./compilar.sh`. |
| `losetup: cannot find an unused loop device` | Sem dispositivo de loop livre | Libere loops (`losetup -a` mostra os ocupados) ou reinicie o ambiente. |
| Erro de headers (`stdio.h` não encontrado) | `libc6-dev` ausente/quebrado | Reinstale os headers ([instalacao.md](instalacao.md)). |
| Erro ao montar a imagem | Imagem ainda montada | `umount build/montagem` e confira com `losetup -a`. |
| Compilação muito lenta ou estranha | Configuração antiga do kernel | `rm -rf build BoLinux.img` e recompile do zero. |

> O ambiente de desenvolvimento de referência é um Puppy 2606 com
> repositórios Debian Trixie, onde foi preciso reinstalar `libc6-dev` e
> `linux-libc-dev` (veja [instalacao.md](instalacao.md)).

## QEMU / Execução

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `./rodar.sh --janela` não abre janela | Falta `qemu-system-gui` ou ambiente gráfico | Instale o backend gráfico; use `./rodar.sh` (console serial) ou configure `DISPLAY`/`WAYLAND_DISPLAY`. |
| Não sei sair do QEMU | - | Digite `desligar` no shell; ou `Ctrl+A` e `X`. |
| A tecla não inicia o boot imediatamente | Comportamento esperado | O menu espera 3 segundos fixos; teclas não desfazem o timeout. |
| A tela do menu não aparece na serial | - | O menu sai em `tty0` e `ttyS0`; use `-nographic` ou a janela. |
| QEMU reinicia em vez de encerrar | O cliente pediu reboot | Em testes, use `-no-reboot`. |
| A imagem não monta no gerenciador de arquivos | Imagem em uso | Feche o QEMU antes de montar; nunca monte com o QEMU rodando. |

## Modo ao vivo

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| Arquivos criados somem ao reiniciar | Modo ao vivo (por projeto) | É esperado: a imagem nunca é gravada. Instale no disco para persistir ([modo-ao-vivo.md](modo-ao-vivo.md)). |
| `não foi possível usar a RAM como raiz` | RAM insuficiente no QEMU | Aumente `-m` no `rodar.sh` (ex.: `-m 512M`). O sistema continua da imagem, somente leitura. |
| Pacote instalado não aparece | Instalado no tmpfs | As alterações só valem até reiniciar; o `bop` avisa. |

## Instalador

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `boinstall` se recusa a abrir | BoLinux já instalado no disco | Use o sistema ao vivo (`BoLinux.img`) ([instalador.md](instalador.md)). |
| Disco de destino não aparece | Disco em uso | O instalador recusa o disco em execução; escolha outro. |
| Sistema instalado não inicia | Firmware não encontrou o bootloader | A ESP precisa ter `/EFI/BOOT/BOOTX64.EFI`: reinstale com o `boinstall` ou copie o `BoIniciar.efi` para a ESP ([instalador.md](instalador.md)). |
| `disco-instalacao.img` foi apagado | - | Ele é recriado no próximo `rodar.sh`, mas o sistema instalado se perdeu. Nunca o apague manualmente. |

## Rede e pacotes (`bop`)

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `catálogo de repositórios não encontrado` | `/configuracoes/catalogo.bop` ausente | Recompile a imagem (o catálogo vem de `raiz/configuracoes/`). |
| `assinatura inválida para o índice` | Índice corrompido ou chave errada | Confira `chave` no catálogo e a chave pública; o índice é descartado e baixado de novo. |
| `assinatura não encontrada no repositório` | `indice.bop.assinatura` ausente na URL | Verifique o repositório configurado. |
| `o hash do pacote não confere com o índice` | Download corrompido | O `bop` descarta e tenta mais uma vez; repita o comando. |
| `número inválido` | Pacote fora da listagem | Rode `bop listar` e use um número da lista. |
| DNS não resolve | Servidor de nomes errado | O `bop` usa primeiro o DNS do DHCP (`/info/net/pnp`); em máquina real confira o roteador. O de `/configuracoes/rede` é a alternativa. |
| Download interrompido | Queda de conexão | Rode de novo: o `.parte` é retomado com `Range`. |

## Interface gráfica

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `sergra: use "sergra -bolsh"` | Argumento errado/ausente | Use exatamente `sergra -bolsh`. |
| `já está ativo nesta janela` | Tentativa de abrir janela dentro da janela | Use `sair` (ou Alt Gr) para fechar a atual primeiro. |
| Tela embaralhada ao voltar ao texto | - | O `sergra` devolve o console ao modo texto (`KD_TEXT`), que redesenha a tela; se persistir, reinicie o sistema. |
| Mouse não responde | Kernel sem `mousedev` | Use a configuração do projeto (`kernel/bolinux.fragmento`) e recompile. |

## Outros emuladores (VirtualBox, Limbo)

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| A VirtualBox não abre a imagem crua | Formato não aceito | Converta: `VBoxManage convertfromraw BoLinux.img BoLinux.vdi --format VDI` ([execucao.md](execucao.md#outros-emuladores-e-hipervisores)). |
| Tela preta ou "FATAL: No bootable medium found" | Firmware sem o BoIniciar ou disco não anexado | Use firmware UEFI com o `BoIniciar.efi` carregado e anexe o disco como IDE ou SATA. |
| Kernel não encontra a raiz | Imagem crua usada sem instalar, com outro disco à frente | Ao vivo, a raiz é `/dev/sda`: remova outros discos ou deixe o BoLinux como primeiro. Instalado, a raiz vem do `PARTUUID` e qualquer disco serve. |
| Sem rede na VirtualBox | Modelo de placa não suportado | Use Intel PRO/1000 (e1000), PCnet, RTL8139 ou virtio-net. |
| Sem rede no Limbo | Modelo de placa não suportado | Use NE2000, PCnet, RTL8139, e1000 ou virtio-net. |
| A janela do `sergra` não abre | Falta framebuffer de console (`/dev/fb0`) | O console de texto continua funcionando; rode em UEFI com console gráfico (GOP). |

## Hardware real (notebook)

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| `sergra` diz que não pode entrar no modo de vídeo | Sem framebuffer de console (`/dev/fb0`) | Use o console de texto ou um firmware que ofereça console gráfico (GOP). |
| Rede cabeada sem conexão (`bop listar` falha) | Driver da placa ausente no kernel | Identifique a placa (`lspci`) e habilite o driver no fragmento (RTL8111/8168 = `r8169`). |
| `reiniciar` não reinicia ou demora | Reset ACPI/EFI do firmware | Desligue pelo botão; em investigação. |
| Letras piscando ao digitar | Redesenho da linha inteira no framebuffer lento | Corrigido: o shell ecoa só o caractere digitado no fim da linha. |
| Boot trava antes do menu | Firmware/driver UEFI | Leia `BOINICIAR.LOG` na ESP do pendrive: ele mostra a última etapa. |

## Diagnóstico rápido

```bash
# Ambiente de compilação
command -v gcc make ld objcopy qemu-system-x86_64

# Dispositivos de loop em uso
losetup -a

# Montagens do BoLinux
mount | grep -i bolinux
```
