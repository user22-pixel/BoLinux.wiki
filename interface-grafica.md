# Interface gráfica: o `sergra`

O BoLinux não tem servidor X nem DRM/fbdev. A interface gráfica é o
**`sergra`**, um servidor gráfico próprio que desenha uma janela no modo
gráfico VGA e roda o `bolsh` dentro dela, em um pseudo-terminal.

## Como abrir

```
BoLinux:/# sergra -bolsh
```

O comando do shell só aceita essa forma. Dentro da janela, o comando
`sergra` deixa de existir (para não abrir uma janela dentro da outra) e o
comando `sair` passa a existir.

## O que acontece

- O `sergra` é um programa separado, em `/programas/sergra`.
- Ele sai do modo texto e liga o modo gráfico pelo **Bochs VBE** (interface
  programável da placa VGA do QEMU), em 1366×768×32. O QEMU alinha a
  largura em múltiplos de 8, então a tela efetiva fica 1360×768.
- A área gráfica é posicionada depois dos primeiros 256 KB da memória de
  vídeo (`Y_OFFSET`), onde ficam o texto e as fontes do console - o
  console de texto nunca é apagado.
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
  visível sobre qualquer fundo.
- O desenho é incremental: cada célula de texto só é redesenhada quando
  muda; ao mover/redimensionar, só as sobras da área antiga são apagadas.
  Nada pisca.

## Terminal emulado

A saída do `bolsh` é interpretada por `emulador.c`:

- grade com histórico, rolagem, `\n`, `\r`, `\b`, `\t`;
- sequências `ESC [ ...` de posicionamento e apagamento;
- texto UTF-8: decodifica code points Unicode (inclusive quando um
  caractere chega dividido entre duas leituras);
- cada code point vira o glifo da fonte pela tabela do próprio console
  (`GIO_UNIMAP`), desenhado com a fonte 8x16 (`fonte.c`, obtida por
  `KDFONTOP`, com leitura do plano 2 da memória VGA como reserva).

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

No console de texto (tty1), a roda do mouse também rola: o auxiliar
`rodamouse` lê a roda e injeta **Shift + Page Up / Page Down** (a rolagem
nativa do kernel) por um teclado virtual (`uinput`). No console serial
(ttyS0), o histórico fica no terminal do anfitrião.

## Teclado e mouse

- Teclado chega no modo `K_MEDIUMRAW` (keycodes do kernel, bit `0x80` no
  soltar) e é traduzido para ASCII/sequências de terminal (teclado US, com
  Shift, Caps Lock, Ctrl e setas).
- Mouse: o driver do kernel cuida do PS/2 do QEMU e o `sergra` lê os
  pacotes de 3 bytes em `/dis/input/mice` (`mousedev`).
- O laço usa `select()` para atender teclado, mouse e pty ao mesmo tempo.
- Alt Gr é lido como `KEY_RIGHTALT` (keycode 100; a sequência AT `E0 38`
  também é aceita) e fecha a janela.

## Ao sair

O `sergra`:

1. encerra o `bolsh` da janela;
2. desliga o VBE;
3. restaura todos os registradores do controlador VGA (sequenciador,
   CRTC, gráfico e atributos), salvos antes de entrar no modo gráfico,
   devolvendo o console de texto intacto.

## Dependências do kernel

- `/dev/mem` (`CONFIG_DEVMEM`, sem `STRICT_DEVMEM`) para mapear a memória
  de vídeo;
- permissão de portas de I/O (`CONFIG_X86_IOPL_IOPERM`);
- mouse PS/2 (`CONFIG_MOUSE_PS2` + `CONFIG_INPUT_MOUSEDEV`).

Tudo isso está no fragmento do kernel - veja [kernel-minimo.md](kernel-minimo.md).

## Código

| Arquivo | Papel |
| --- | --- |
| `sistema/sergra/sergra.c` | Servidor: modo gráfico, pty, teclado, mouse, laço principal. |
| `sistema/sergra/janela.c/.h` | Janela comum: moldura, título, X, mover e redimensionar. |
| `sistema/sergra/emulador.c/.h` | Tela de texto da janela (UTF-8 e sequências ANSI). |
| `sistema/sergra/fonte.c/.h` | Fonte 8x16 do console. |
| `sistema/biblioteca/grafica.c/.h` | Modo gráfico VGA/Bochs VBE (`libgrafica.bib`). |
| `sistema/biblioteca/terminal.c/.h` | Modo bruto e teclas (`libterminal.bib`). |
