# Bibliotecas do sistema (`/bib`)

O BoLinux separa o sistema em bibliotecas carregadas em tempo de
execução. Todas ficam em `/bib` dentro da imagem, e **todas** usam a
extensão própria **`.bib`** (`libbo.bib`, `libc.bib`, `libssl.bib` etc.) -
nunca `.so.N`. Por baixo, são objetos compartilhados ELF comuns.

## Por que `.bib`?

- Dá identidade própria às bibliotecas do BoLinux (como `.bop` nos
  pacotes).
- Permite trocar a biblioteca na imagem sem recompilar os programas que a
  usam.
- É regra fixa: vale para tudo em `/bib`, inclusive as bibliotecas
  upstream (`libc`, OpenSSL, zlib, zstd). O SONAME e as referências
  internas (`NEEDED`) também são reescritos para `.bib` por
  `ferramentas/ajustar-bib.py` durante a compilação.

## Carregador dinâmico

Os programas (`iniciar`, `bolsh`, `sergra`, `boinstall`) são ligados
dinamicamente:

- o carregador é `/bib/carregador.bib` (o `ld.so` do sistema);
- os programas são ligados com `rpath /bib`;
- o init exporta `LD_LIBRARY_PATH=/bib` para as dependências em cadeia
  (por exemplo `libssl.bib` → `libcrypto.bib` → `libz.bib`).

## Bibliotecas do BoLinux

| Biblioteca | Responsabilidade |
| --- | --- |
| `libbo.bib` | Identidade da distribuição (`versao.c`). |
| `libterminal.bib` | Modo bruto e leitura de teclas (usada pelo `boinstall` e pelo `sergra`). |
| `libgrafica.bib` | Tela gráfica por DRM/KMS (`/dev/dri/card0`), com fbdev de compatibilidade, usada pelo `sergra`. |
| `libbuffer.bib` | Superfícies de imagem ARGB8888 (memória, recorte, cópia, transparência). |
| `librender.bib` | Rasterização 2D: linhas, formas, gradientes e imagens. |
| `libfonte.bib` | Carregamento e interpretação de fontes (PSF1/PSF2 e fonte do console). |
| `libtexto.bib` | Medida e desenho de texto UTF-8, quebra e alinhamento. |
| `libentrada.bib` | Teclado, mouse e touchpad por evdev, com mousedev de reserva. |
| `libcompositor.bib` | Composição de superfícies em camadas por região danificada. |
| `libaceleracao.bib` | Recursos gráficos do sistema (DRM, GPU, scanout, software). |
| `libdisco.bib` | Discos, GPT e partições (usada pelo `boinstall` e pelo init). |
| `libbolsh.bib` | Tabela e comandos internos do shell (compilada de `tabela.c` + `comandos/*.c`). |
| `librede.bib` | Rede em espaço de usuário: IPv4 local, DNS, HTTP e HTTPS (TLS do OpenSSL). |
| `libpacote.bib` | Pacotes `.bop`: manifesto, SHA-256, extração verificada e assinaturas Ed25519. |

Fontes em `sistema/biblioteca/` (cabeçalhos e implementações) e
`sistema/bolsh/` (módulos do shell).

## Bibliotecas upstream

Também instaladas em `/bib` com a extensão fixa `.bib`:

| Biblioteca | Origem |
| --- | --- |
| `libc.bib` | Biblioteca C do sistema. |
| `libssl.bib`, `libcrypto.bib` | TLS e criptografia do OpenSSL. |
| `libz.bib`, `libzstd.bib` | Compressão (dependências do OpenSSL). |

## Como as bibliotecas são compiladas

O `compilar.sh` compila cada biblioteca do projeto como um objeto
compartilhado em `build/bibliotecas/lib*.bib`, com
`-Wl,-soname,lib*.bib`, e as copia para `/bib` na imagem junto do
carregador e das bibliotecas upstream. No fim, `ferramentas/ajustar-bib.py`
reescreve os nomes upstream (`libc.so.6`, `libssl.so.3`, `libz.so.1`...) no
SONAME e nas referências `NEEDED` de todos os ELFs, para que tudo em `/bib`
se chame `.bib`.

```bash
gcc ... -Wl,-soname,libbolsh.bib \
    -o build/bibliotecas/libbolsh.bib \
    sistema/bolsh/tabela.c sistema/bolsh/comandos/*.c
```

## Onde isso aparece no sistema

```
/bib/
├── carregador.bib       carregador dinâmico
├── libc.bib             libc
├── libbo.bib
├── libterminal.bib
├── libgrafica.bib
├── libbuffer.bib
├── librender.bib
├── libfonte.bib
├── libtexto.bib
├── libentrada.bib
├── libcompositor.bib
├── libaceleracao.bib
├── libdisco.bib
├── libbolsh.bib
├── librede.bib
├── libpacote.bib
├── libssl.bib           OpenSSL
├── libcrypto.bib
├── libz.bib
└── libzstd.bib
```
