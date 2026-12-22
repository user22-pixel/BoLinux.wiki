# Rede e pacotes

O BoLinux tem rede TCP/IP e um gerenciador de pacotes básico. Os pacotes
existem **somente na internet**: nada fica embutido na imagem.

## Rede

### Kernel

- A pilha TCP/IP é embutida no kernel (`CONFIG_NET`, `CONFIG_INET`).
- O endereço vem por DHCP no boot (`ip=dhcp`, `CONFIG_IP_PNP_DHCP`).
- No QEMU (`-nic user,model=e1000`), o guest costuma receber
  `10.0.2.15`, com o host em `10.0.2.2` e o DNS em `10.0.2.3`.

### Espaço de usuário (`librede.bib`)

- Descobre o IPv4 local.
- Resolve nomes pelo servidor de nomes, nesta ordem:
  1. o entregue pelo **DHCP** (o kernel o grava em `/info/net/pnp`) - em
     máquina real é o DNS do roteador;
  2. o de `/configuracoes/rede`:

     ```
     servidor-nomes = 10.0.2.3
     ```

     (o padrão é o da rede do QEMU em modo usuário);
  3. o padrão `10.0.2.3`.
- Faz GET HTTP e HTTPS, com verificação de certificado (OpenSSL, com os
  certificados de `/configuracoes/ca-certificados.cert`).

## Repositórios

O catálogo de repositórios fica em `/configuracoes/catalogo.bop`:

```
formato = 1

[repositorio]
nome = principal
url = https://github.com/user22-pixel/BoLinux-Gerenciador-de-Pacotes/releases/download/BoLinux
chave = /configuracoes/principal.publica.chave
```

- `url`: endereço base do repositório (índice e pacotes).
- `chave`: chave pública Ed25519 usada para validar o índice.

## Formato do pacote (`.bop`)

Contêiner próprio do BoLinux, sem tar nem compressão nesta versão:

```
"BOPAC1\n"                       7 bytes de identificação
4 bytes                          tamanho do manifesto (big-endian)
manifesto                        texto com seções (formato BoLinux)
corpo                            conteúdo dos arquivos, na ordem
```

### Manifesto

```
formato = 1

[pacote]
nome = bolsh
versao = 0.2.0
build = 0.17.2026
arquitetura = x86_64
descricao = Shell interativo do BoLinux
dependencia = libbo >= 0.2.0
fornece = shell

[arquivo]
caminho = programas/bolsh
modo = 0755
tamanho = 14832
sha256 = ...

[arquivo]
caminho = bib/libbolsh.bib
modo = 0644
tamanho = 8192
sha256 = ...
```

- `[pacote]`: metadados do pacote.
- `[arquivo]`: um por arquivo, na mesma ordem do corpo; `caminho` é
  relativo e não pode ser absoluto nem conter `..`.

### Leitura e extração

- `pacote_ler_manifesto()` devolve só o manifesto.
- `pacote_extrair()` confere tamanho e SHA-256 de cada arquivo antes de
  gravar, respeita o modo e recusa caminhos inválidos.

## Pacotes do sistema

O sistema é empacotado como um **único pacote geral** (`bolinux`), gerado
por `./gerar-pacotes.sh` a partir de `build/arvore`:

| Pacote | Conteúdo |
| --- | --- |
| `bolinux` | Sistema BoLinux completo: kernel, bootloader, init, bibliotecas, shell, servidor gráfico, instalador, rede e configurações. |

O pacote tem o seu manifesto em `[pacote]`/`[arquivo]` (um `[arquivo]` por
arquivo do sistema) e é listado pelo `bop listar`. Ele fornece os antigos
nomes de componente (`kernel`, `bootloader`, `sistema-base`, `shell`,
`grafico`, `instalador`, `rede` e `pacotes`), sem depender de nenhum outro.

O índice lista **todos** os pacotes do repositório, sem limite fixo - inclusive
builds anteriores, como os pacotes completos `0.7`, `0.8` e `0.9.2026`. Nenhum
pacote é embutido em `BoLinux.img`: o `bop` baixa tudo exclusivamente pela
internet (o disco guarda apenas o cache dos downloads já feitos).

## Índice do repositório (`indice.bop`)

Arquivo de texto com seções, no formato comum de metadados do BoLinux.
É **assinado como está**: qualquer byte alterado invalida a assinatura.
A assinatura fica ao lado, em `indice.bop.assinatura` (Ed25519).

Campos de cada `[pacote]` no índice:

| Campo | Obrigatório | Significado |
| --- | --- | --- |
| `nome` | sim | Nome do pacote. |
| `versao` | sim | Versão (comparável por partes: `0.2 < 0.10`). |
| `build` | não | Identidade da compilação (ex.: `0.17.2026`). |
| `arquitetura` | sim | `x86_64`, `qualquer` etc. |
| `descricao` | não | Descrição curta. |
| `data` | não | Data de publicação (ISO 8601, UTC). |
| `dependencia` | não | Pode repetir: `nome` ou `nome >= 1.0`. |
| `conflito` | não | Pode repetir. |
| `fornece` | não | Pode repetir: nome virtual oferecido. |
| `tamanho` | sim | Tamanho do `.bop` em bytes. |
| `sha256` | sim | Hash do arquivo `.bop`. |
| `caminho` | sim | Caminho relativo à raiz do repositório. |

Restrições aceitas em `dependencia`/`conflito`: `>=`, `>`, `<=`, `<`,
`=`, `!=` ou nenhum operador (versão exata); várias podem aparecer
separadas por espaço (`>= 1.2 < 2.0`).

## O comando `bop`

O fluxo do `bop listar` / `bop instalar <n>`:

1. Lê o catálogo (`/configuracoes/catalogo.bop`).
2. Baixa `indice.bop` do repositório para `/cache/<repositorio>/`.
   Sem conexão, usa o índice já guardado no cache (se existir).
3. Baixa `indice.bop.assinatura` (guardada junto do índice no cache) e
   valida a assinatura Ed25519 com a chave pública. Assinatura inválida →
   índice e assinatura descartados.
4. Percorre o índice e ordena do mais novo para o mais velho (por nome,
   versão e build): **o número 1 é sempre o pacote mais novo**, os mais
   velhos ficam abaixo. A mesma ordem vale para o `bop instalar <n>`.
5. Na instalação:
   - se o `.bop` já está no cache com o SHA-256 do índice, usa o arquivo
     local sem baixar de novo;
   - senão baixa o `.bop` para o cache;
   - confere o SHA-256 do arquivo contra o índice (em caso de hash
     errado, descarta e tenta mais uma vez);
   - pede confirmação (`s`/`n`);
   - extrai em `/` com verificação de cada arquivo;
   - avisa que as alterações só aparecem após reiniciar e pergunta se
     deseja reiniciar agora.

### Cache e downloads retomáveis

O `/cache` guarda o índice assinado e os pacotes baixados. No modo ao vivo
ele fica na RAM (some ao reiniciar); no sistema instalado ele é gravado no
disco e reaproveitado entre execuções, permitindo `bop listar` e
`bop instalar` sem rede quando os arquivos já foram baixados.

O que foi baixado fica em `<arquivo>.parte`. A próxima tentativa pede só
o restante (`Range`) e há novas tentativas em caso de queda de conexão.

## Cadeia de confiança

```
HTTPS (certificado)  →  índice assinado (Ed25519)
                     →  SHA-256 do pacote no índice
                     →  SHA-256 de cada arquivo na extração
```

Cada etapa protege a seguinte: o TLS protege o transporte, a assinatura
garante que o índice é do repositório, o hash do índice garante o pacote
e os hashes internos garantem cada arquivo.

## Código-fonte

| Peça | Onde |
| --- | --- |
| Rede em espaço de usuário | `sistema/biblioteca/rede.c/.h` → `librede.bib` |
| Pacotes `.bop` e assinaturas | `sistema/biblioteca/pacote.c/.h` → `libpacote.bib` |
| Comando `bop` | `sistema/bolsh/comandos/bop.c` |
| Catálogo e chave pública | `raiz/configuracoes/catalogo.bop`, `principal.publica.chave` |
| Ferramentas do repositório | `BoLinux-Gerenciador-de-Pacotes/` |
| Formato detalhado | `BoLinux-Gerenciador-de-Pacotes/docs/formato-pacote.md` e `formato-indice.md` |
