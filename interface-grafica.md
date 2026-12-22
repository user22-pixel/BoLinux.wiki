# Interface gráfica: o `sergra`

O BoLinux não tem servidor X: a interface gráfica é o **`sergra`**, um
servidor gráfico e compositor próprio que desenha janelas na tela pelo
**DRM/KMS** do kernel Linux e roda o `bolsh` dentro de uma delas, em um
pseudo-terminal. O framebuffer (`/dev/fb0`) continua existindo apenas como
alternativa de compatibilidade.

## Como abrir

```
BoLinux:/# sergra -bolsh
```

O comando do shell só aceita essa forma. Dentro da janela, o comando
`sergra` deixa de existir (para não abrir uma janela dentro da outra) e o
comando `sair` passa a existir.

## O que acontece

- O `sergra` é um programa separado, em `/programas/sergra`.
- Ele pede a tela à `libgrafica.bib`, que usa **DRM/KMS**
  (`/dev/dri/card0`): o kernel detecta a GPU, carrega o driver compatível
  (i915, amdgpu, nouveau, bochs-drm, virtio_gpu...), inicializa o
  controlador gráfico e configura a resolução do monitor. A GOP da UEFI só
  entrega a tela ao kernel no início: o `simpledrm` herda esse framebuffer
  e o driver real assume em seguida. A `libgrafica` escolhe o monitor
  conectado, aplica o modo preferido com buffers próprios e apresenta por
  troca de página. Sem DRM, cai para o framebuffer `/dev/fb0`.
- O desenho não vai direto ao vídeo: a `libgrafica` mantém uma sombra da
  tela em RAM comum e, ao fim de cada lote de eventos, copia só o
  retângulo alterado para o buffer do KMS e o apresenta por troca de
  página (vblank), com buffer duplo. Em hardware real o framebuffer é
  memória não cacheada - ler ou escrever pixel a pixel direto nele deixa o
  arrasto da janela lentíssimo; com a sombra o comportamento é o mesmo do
  QEMU.
- Enquanto desenha, o terminal fica em `KD_GRAPHICS`: o console não
  escreve no framebuffer (sem texto nem cursor piscando por cima da
  janela).
- Uma janela com moldura, barra de título, botão X e área de texto é
  desenhada, e o `bolsh` roda dentro dela via pty:
  - o `sergra` abre `/dis/ptmx`;
  - o init montou o `devpts` em `/dis/pts`;
  - a ponta escrava é aberta com `TIOCGPTPEER`;
  - o `bolsh` é iniciado com `setsid` + `TIOCSCTTY`, como em um terminal
    de verdade (eco, backspace, Ctrl+C, setas).

## A janela

O módulo `janela.c` é comum e reutilizável por futuros programas
gráficos: o dono informa título, conteúdo (callback de desenho) e o que
fazer ao fechar.

- **Mover:** arraste a barra de título.
- **Redimensionar:** arraste a alça do canto inferior direito; ao
  redimensionar, o emulador e o tamanho do pty (`TIOCSWINSZ`) acompanham.
- A janela é sempre mantida **dentro da tela**: nem o movimento nem o
  redimensionamento deixam a moldura passar dos limites.
- **Fechar:** o botão X pergunta antes de sair - abre um diálogo (janela
  padrão do sistema, caixa branca) com os botões **Sim** e **Não**;
  `s` confirma; `n`, ESC ou Alt Gr cancelam. O comando `sair` e a tecla
  Alt Gr fecham direto. O console de texto volta intacto.
- O ponteiro do mouse é uma bolinha branca com contorno preto, para ser
  visível sobre qualquer fundo. O fundo sob ele é salvo e restaurado uma
  única vez por lote de pacotes (restaurar a cada pacote deixava o
  arrasto da janela tremido).
- O desenho é incremental: cada célula de texto só é redesenhada quando
  muda; ao mover/redimensionar, só as sobras da área antiga são apagadas.
  Nada pisca.

## Duas janelas: o gerenciador de arquivos

Dentro do `bolsh` da janela, o comando `arquivos` abre a segunda janela do
ambiente: o **Arquivos**, gerenciador de arquivos do BoLinux. O programa
nativo `/programas/arquivos` pede a janela ao `sergra` pelo canal
`/memoria/sergra-comando`. São no máximo duas janelas:

- a janela fixa do BoLSh;
- a janela do Arquivos, independente.

Clicar numa janela a traz para primeiro plano; **F1** foca o BoLSh e
**F2** foca o Arquivos. Fechar o Arquivos (X, `q` ou o comando) não fecha o
BoLSh, e o BoLSh continua rodando enquanto o Arquivos está na frente.

### Áreas

A barra lateral tem três áreas, todas diretórios reais:

| Área | Diretório | Acesso |
| --- | --- | --- |
| Sistema | `/` | Protegida: navegar pelas pastas e ver detalhes. |
| Usuário | `/usuario` | Arquivos pessoais (0700), independentes do sistema. |
| Atualizações | `/cache` | Pacotes baixados pelo `bop`; permite excluir arquivos. |

- **Sistema** é protegido: nenhum arquivo da área é aberto - a navegação
  usa apenas `opendir`/`lstat` (listar e entrar em pastas), sem nenhum
  caminho de escrita, exclusão, renomeação ou criação.
- **Usuário** fica em `/usuario`, criado pelo init com permissão `0700`.
  Nenhum pacote do `bop` contém esse diretório, então atualizações do
  sistema nunca o substituem nem apagam seus arquivos. No modo ao vivo a
  área vive na RAM (como todo o sistema); no sistema instalado fica no
  disco.
- **Atualizações** mostra o cache de downloads do `bop`
  (`/cache/<repositório>/*.bop`) com nome, formato e tamanho. A exclusão
  é feita pelos botões da tela (**Excluir** e depois **Sim**/**Não**),
  nunca pelo teclado, e só aceita arquivos comuns dentro de `/cache`,
  validados por `realpath` e removidos com `unlinkat` a partir do
  descritor da pasta - nunca apaga diretórios nem afeta os programas já
  instalados.

### Navegação

- **Setas** movem a seleção; **Enter** abre a pasta; **Backspace** volta;
  **Page Up/Down** e **Home/End** atalham; **Tab** troca de área (ou
  `1`/`2`/`3`).
- **Mouse:** clique seleciona; clicar de novo numa pasta a abre; a barra
  lateral e o botão Excluir também respondem ao mouse.
- O painel inferior mostra nome, tipo, tamanho, data e formato do item
  selecionado.

## Terminal emulado

A saída do `bolsh` é interpretada por `emulador.c`:

- grade com histórico, rolagem, `\n`, `\r`, `\b`, `\t`;
- quebra de linha na largura visível da janela, com a quebra pendente na
  última coluna (como nos terminais de verdade);
- sequências `ESC [ ...` de posicionamento e apagamento;
- texto UTF-8: decodifica code points Unicode (inclusive quando um
  caractere chega dividido entre duas leituras);
- cada code point vira o glifo da fonte pela tabela do próprio console
  (`GIO_UNIMAP`), desenhado com a fonte 8x16 (`fonte.c`, obtida por
  `KDFONTOP`).

## Rolagem e barra de rolagem

O emulador guarda histórico (até 200 linhas) e a janela permite voltar nele:

- **Roda do mouse** - cada dente rola 1 linha (o `sergra` liga o modo
  IMPS/2 do `mousedev`, que passa a entregar a roda nos pacotes do mouse).
- **Page Up / Page Down** - rolam uma tela (menos uma linha de
  sobreposição).
- **Barra de rolagem** - aparece no canto direito da área de texto apenas
  quando o histórico passa da área visível: trilho escuro e alça
  proporcional ao conteúdo. Some quando tudo cabe na tela.
- Enquanto você rola para cima, a saída nova não puxa a tela de volta; ao
  descer até o fim, a janela volta a acompanhar a saída automaticamente.

No console de texto (tty1), a roda do mouse também rola: o `rodamouse`
(parte do `/iniciar`) lê a roda e injeta **Shift + Page Up / Page Down** (a
rolagem nativa do kernel) por um teclado virtual (`uinput`). No console
serial (ttyS0), o histórico fica no terminal do anfitrião.

## Teclado e mouse

- Teclado chega no modo `K_MEDIUMRAW` (keycodes do kernel, bit `0x80` no
  soltar) e é traduzido para ASCII/sequências de terminal (teclado US, com
  Shift, Caps Lock, Ctrl e setas).
- Mouse: o driver do kernel cuida do PS/2 do QEMU e do touchpad I2C-HID do
  notebook, e o `sergra` lê os pacotes em `/dis/input/mice` (`mousedev`).
- O ponteiro tem aceleração: deslocamentos pequenos (touchpad) são
  multiplicados por 2, médios por 3 e grandes por 4.
- A fila do mouse é drenada antes de desenhar: um redesenho por lote de
  pacotes, com o ponteiro na posição final.
- Arrastar a janela não redesenha o conteúdo: os pixels já desenhados são
  deslocados com um blit na sombra em RAM (`grafica_copiar`), só a moldura
  e as sobras são repintadas, e o resultado chega ao framebuffer de uma vez.
- O laço usa `select()` para atender teclado, mouse e pty ao mesmo tempo.
- Alt Gr é lido como `KEY_RIGHTALT` (keycode 100; a sequência AT `E0 38`
  também é aceita) e fecha a janela.

## Ao sair

O `sergra`:

1. encerra o `bolsh` da janela;
2. devolve o terminal a `KD_TEXT` - o console se redesenha sozinho do
   próprio buffer, então o texto volta intacto sem precisar salvar a tela.

## Dependências do kernel

- vídeo DRM/KMS (`CONFIG_DRM`, `CONFIG_DRM_FBDEV_EMULATION`) com os
  drivers do kernel (`CONFIG_DRM_I915`, `CONFIG_DRM_AMDGPU`,
  `CONFIG_DRM_NOUVEAU`, `CONFIG_DRM_BOCHS`, `CONFIG_DRM_VIRTIO_GPU`,
  `CONFIG_DRM_QXL`, `CONFIG_DRM_CIRRUS_QEMU`) e o `simpledrm` para o
  handoff da GOP;
- framebuffer de compatibilidade (`CONFIG_FB`, `CONFIG_FB_EFI`,
  `CONFIG_FRAMEBUFFER_CONSOLE` e `CONFIG_FB_DEVICE`, que cria `/dev/fb0`);
- mouse PS/2 (`CONFIG_MOUSE_PS2` + `CONFIG_INPUT_MOUSEDEV`).

Tudo isso está no fragmento do kernel

## Código

| Arquivo | Papel |
| --- | --- |
| `sistema/sergra/sergra.c` | Servidor: modo gráfico, pty, teclado, mouse, janelas, laço principal. |
| `sistema/sergra/janela.c/.h` | Janela comum: moldura, título, X, mover e redimensionar. |
| `sistema/sergra/arquivos.c/.h` | Gerenciador de arquivos: áreas, navegação, visualizador e proteções. |
| `sistema/sergra/emulador.c/.h` | Tela de texto da janela (UTF-8 e sequências ANSI). |
| `sistema/sergra/fonte.c/.h` | Fonte 8x16 do console e mapa unicode. |
| `sistema/arquivos/main.c` | Programa `/programas/arquivos`: pede a janela ao sergra. |
| `sistema/bolsh/comandos/arquivos.c` | Comando `arquivos` do bolsh (só dentro do sergra). |
| `sistema/grafica/drm/grafica.c` | Tela gráfica por DRM/KMS, com fbdev de compatibilidade (`libgrafica.bib`). |
| `sistema/grafica/` | Bibliotecas gráficas próprias: buffer, render, fonte, texto, entrada, compositor, aceleração e drm. |
| `sistema/biblioteca/terminal.c/.h` | Modo bruto e teclas (`libterminal.bib`). |
