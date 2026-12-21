# Bibliotecas do sistema (`/bib`)

O BoLinux separa o sistema em bibliotecas carregadas em tempo de
execução. Todas ficam em `/bib` dentro da imagem, e as bibliotecas do
projeto usam a extensão própria **`.bib`** (`libbo.bib`, `libterminal.bib`
etc.). Por baixo, são objetos compartilhados ELF comuns.

## Por que `.bib`?

- Dá identidade própria às bibliotecas do BoLinux (como `.bop` nos
  pacotes).
- Permite trocar a biblioteca na imagem sem recompilar os programas que a
  usam.
- A `libc.so.6` e as bibliotecas do OpenSSL mantêm os nomes originais do
  upstream - só o que é do BoLinux recebe `.bib`.

## Carregador dinâmico

Os programas (`iniciar`, `bolsh`, `sergra`, `boinstall`) são ligados
dinamicamente:

- o carregador é `/bib/carregador.bib` (o `ld.so` do sistema);
- os programas são ligados com `rpath /bib`;
- o init exporta `LD_LIBRARY_PATH=/bib` para as dependências em cadeia
  (por exemplo `libssl` → `libcrypto` → `libz`).

## Bibliotecas do BoLinux

| Biblioteca | Responsabilidade |
| --- | --- |
| `libbo.bib` | Identidade da distribuição (`versao.c`). |
| `libterminal.bib` | Modo bruto e leitura de teclas (usada pelo `boinstall` e pelo `sergra`). |
| `libgrafica.bib` | Tela gráfica pelo framebuffer da UEFI (`/dev/fb0`), usada pelo `sergra`. |
| `libdisco.bib` | Discos, GPT e partições (usada pelo `boinstall` e pelo init). |
| `libbolsh.bib` | Tabela e comandos internos do shell (compilada de `tabela.c` + `comandos/*.c`). |
| `librede.bib` | Rede em espaço de usuário: IPv4 local, DNS, HTTP e HTTPS (TLS do OpenSSL). |
| `libpacote.bib` | Pacotes `.bop`: manifesto, SHA-256, extração verificada e assinaturas Ed25519. |

Fontes em `sistema/biblioteca/` (cabeçalhos e implementações) e
`sistema/bolsh/` (módulos do shell).

## Bibliotecas upstream

| Biblioteca | Origem |
| --- | --- |
| `libc.so.6` | Biblioteca C do sistema. |
| `libssl.so.3`, `libcrypto.so.3` | TLS e criptografia do OpenSSL. |
| `libz.so.1`, `libzstd.so.1` | Compressão (dependências do OpenSSL). |

## Como as bibliotecas são compiladas

O `compilar.sh` compila cada biblioteca como um objeto compartilhado em
`build/bibliotecas/lib*.bib`, com `-Wl,-soname,lib*.bib`, e as copia para
`/bib` na imagem junto do carregador e da `libc.so.6`.

```bash
gcc ... -Wl,-soname,libbolsh.bib \
    -o build/bibliotecas/libbolsh.bib \
    sistema/bolsh/tabela.c sistema/bolsh/comandos/*.c
```

## Onde isso aparece no sistema

```
/bib/
├── carregador.bib       carregador dinâmico
├── libc.so.6            libc (upstream)
├── libbo.bib
├── libterminal.bib
├── libgrafica.bib
├── libdisco.bib
├── libbolsh.bib
├── librede.bib
├── libpacote.bib
├── libssl.so.3          OpenSSL (upstream)
├── libcrypto.so.3
├── libz.so.1
└── libzstd.so.1
```
