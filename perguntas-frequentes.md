# Perguntas frequentes

## O que é o BoLinux?

Uma distribuição Linux independente, mínima e modular, em português,
com kernel Linux de configuração própria e sistema raiz feito do zero
(init, shell, comandos, bibliotecas, servidor gráfico e instalador).
Veja [visao-geral.md](visao-geral.md).

## Qual é a versão atual?

**BoLinux v0.2 - Build 0.15.2026**. A versão fica em
`sistema/biblioteca/versao.h` e aparece no menu do bootloader, na tela do
init, no shell e na documentação.

## O BoLinux usa FAT?

Não. A raiz do sistema e a inicialização são UltraFS: o BoIniciar, o
bootloader próprio do BoLinux, localiza o volume UltraFS pelos protocolos
de bloco da UEFI e lê o kernel diretamente dele. Nenhuma partição FAT é
necessária. Veja [ultrafs.md](ultrafs.md) e `BoIniciar/docs/`.

## Por que não há initramfs?

A raiz é a própria imagem (ou a partição instalada), montada direto pelo
kernel. Sem initramfs não há nada para descompactar ou embutir
(`CONFIG_BLK_DEV_INITRD=n`), e o boot fica mais simples de entender.

## Por que um bootloader próprio (BoIniciar)?

Porque o BoLinux tem o seu próprio sistema de arquivos: o BoIniciar fala
UltraFS nativamente, mantém a aparência do menu clássico do SYSLINUX e
elimina a necessidade de FAT e de BIOS legado - ele é um aplicativo UEFI.

## Por que um shell próprio em vez de BusyBox?

Modularidade didática: cada comando em seu próprio arquivo, tudo em
português, sem herdar um utilitário monolítico.

## Por que os comandos são em português?

O projeto tem identidade própria em português brasileiro: mensagens,
prompt, comandos, saídas e nomes de componentes (`/iniciar`,
`/programas`, `/configuracoes`, `/dis`, `/info`). Mensagens do kernel e do
firmware UEFI continuam em inglês por serem upstream.

## O que é a extensão `.bib`?

A extensão própria das bibliotecas do BoLinux em `/bib`. Por baixo são
objetos compartilhados ELF comuns, carregados em tempo de execução pelo
`carregador.bib`. Veja [bibliotecas.md](bibliotecas.md).

## O que é a extensão `.bop`?

O formato de pacote do BoLinux (manifesto + corpo de arquivos), usado
pelos repositórios online. Veja [rede-e-pacotes.md](rede-e-pacotes.md).

## O kernel é modificado?

Não. O código em `linux-7.3.9/` fica intacto; só a configuração é do
BoLinux, compilada fora da árvore (`make O=build/kernel`).

## Por que o kernel não tem módulos?

Menos partes móveis: tudo o que o sistema precisa está embutido no
`bzImage`, sem `/lib/modules`.

## Por que preciso de root para compilar?

O `compilar.sh` cria e monta a imagem de disco (`losetup` + `mount`).
Depois de gerada, a imagem roda no QEMU como usuário comum.

## As alterações que faço somem ao reiniciar. É bug?

Não: no modo ao vivo o sistema roda na RAM e o `BoLinux.img` nunca é
gravado. Para persistir, instale no disco com o `boinstall`. Veja
[modo-ao-vivo.md](modo-ao-vivo.md).

## Como instalo o BoLinux em um disco?

No sistema ao vivo: `boinstall`. Ele particiona, copia o sistema, expande o
UltraFS para todo o disco e deixa tudo inicializável. Usa GPT (padrão
UEFI), sem BIOS legado. Veja [instalador.md](instalador.md).

## Como saio do QEMU?

Para desligar corretamente, digite `desligar` no shell. Para forçar a
saída: `Ctrl+A` e depois `X`. Para o monitor do QEMU: `Ctrl+A` e `C`.

## Tem interface gráfica?

Só a janela do `sergra`, que roda o `bolsh` dentro: `sergra -bolsh`.
Ela pode ser movida e redimensionada, e fecha com o X, com `sair` ou com
Alt Gr. Não há servidor X. Veja [interface-grafica.md](interface-grafica.md).

## Como vejo o que passou na tela (rolagem)?

- Na janela do `sergra`: roda do mouse, Page Up / Page Down ou a barra de
  rolagem, que aparece só quando o conteúdo passa da área visível.
- No console de texto: roda do mouse ou Shift + Page Up / Page Down
  (rolagem nativa do kernel).
- No console serial: rolagem do terminal do seu computador.

## Tem rede?

Sim: pilha TCP/IP no kernel, endereço por DHCP no boot, DNS configurado
em `/configuracoes/rede` e HTTP/HTTPS em espaço de usuário. É o que o
`bop` usa para acessar os repositórios.

## Roda em outros emuladores além do QEMU?

Sim, em qualquer ambiente que emule um PC com firmware **UEFI**:

- **QEMU** com OVMF - o ambiente padrão do projeto;
- **VirtualBox** com firmware EFI, disco IDE ou SATA/AHCI - testado;
- **Limbo PC Emulator** e outros emuladores baseados em QEMU com UEFI;
- **hardware real**: pendrive ou disco interno SATA/USB/NVMe. O
  `boinstall` grava a ESP com `/EFI/BOOT/BOOTX64.EFI` (BoIniciar) e a raiz
  é encontrada por `PARTUUID`.

O firmware precisa ser UEFI - o BoIniciar é um aplicativo EFI e BIOS
legado não é suportado. A raiz é encontrada por `PARTUUID`, então o
BoLinux funciona em qualquer disco (SATA, USB, NVMe) e ordem de boot.
Passos detalhados em
[execucao.md](execucao.md#outros-emuladores-e-hipervisores).

## Tem login/multiusuário?

Não. O init abre o shell direto; o usuário `super` (uid 0) já está no
controle. Não há senha, `su` ou múltiplos usuários.

## O que são `/dis` e `/info`?

Os equivalentes em português de `/dev` e `/proc`: `devtmpfs` montado em
`/dis` e `procfs` em `/info`. O `/dev` vazio continua na imagem porque o
kernel o exige no boot.

## Posso apagar `build/` e `BoLinux.img`?

Sim. São artefatos gerados e descartáveis: `./compilar.sh` os recria.
O mesmo **não** vale para `disco-instalacao.img`, que guarda o sistema
instalado entre execuções do QEMU.

## Limitações

Resumo da v0.2 (lista completa em
[arquitetura.md](arquitetura.md#limitações-conhecidas-da-v02)):

- sem login/multiusuário;
- sem pipes, redirecionamento ou variáveis no shell;
- sem interface gráfica além da janela do `sergra`;
- raiz UltraFS com permissões e links, mas o driver da v0.2 não tem mmap
  de escrita, ACLs nem xattrs (`/dis` é `devtmpfs` em memória);
- instalador grava GPT com ESP (16 MiB) + UltraFS (expandido na
  instalação); boot UEFI por `/EFI/BOOT/BOOTX64.EFI` e raiz por
  `PARTUUID`;
- alterações no modo ao vivo somem ao reiniciar (por projeto).

## Como contribuir ou mexer no código?

Leia [desenvolvimento.md](desenvolvimento.md). Os testes rápidos:
`sudo ./compilar.sh` e `./rodar.sh`.
