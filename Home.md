Welcome to the BoLinux wiki!

Versão atual: **BoLinux v0.1 - Build 0.6.2026**

Novidade: o `sergra -bolsh` abre uma janela gráfica com o `bolsh` dentro,
em um pseudo-terminal (pty). A janela pode ser movida (barra de título) e
redimensionada (canto inferior direito) com o mouse, e o terminal se ajusta
ao tamanho. As bibliotecas do sistema ficam em `/bib` (`libbo`,
`libterminal`, `libgrafica`, `libdisco` e `libbolsh`, com extensão própria
`.bib`) e são carregadas em tempo de execução pelo carregador
`carregador.bib`; o shell `bolsh` roda em espaço de usuário, totalmente
separado do kernel. Veja [arquitetura.md](arquitetura.md).
