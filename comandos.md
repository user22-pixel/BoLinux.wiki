# Comandos do shell `bolsh`

O `bolsh` é o shell interativo do BoLinux, um programa de espaço de
usuário separado do kernel. Esta página é a referência dos comandos.

## Prompt e linha de comando

```
BoLinux:/#
```

- O prompt mostra o diretório atual: `BoLinux:<diretório>#`.
- A linha é lida inteira; os argumentos são separados por espaços ou
  tabulações (até 64 argumentos).
- Não há pipes (`|`), redirecionamento (`>`, `<`) nem expansão de
  variáveis nesta versão.
- Comando desconhecido:

  ```
  bolsh: comando não encontrado: <nome>
  Digite "ajuda" para ver os comandos disponíveis.
  ```

  e o código de retorno é 127.

## Edição de linha

A linha é editada no próprio shell (não depende do terminal):

| Tecla | Ação |
| --- | --- |
| Setas ↑ / ↓ | Navegam pelo histórico de comandos (o último fica no topo da pilha). |
| Setas ← / → | Movem o cursor de texto dentro da linha. |
| Home / End | Vão ao início ou ao fim da linha. |
| Backspace / Delete | Apagam antes ou depois do cursor. |
| Ctrl+D | Sai do shell quando a linha está vazia. |

O histórico guarda os últimos 32 comandos, sem repetir o mesmo comando
seguido, e é só da sessão (cada terminal tem o seu).

## Tabela de comandos

Definida em `sistema/bolsh/tabela.c`:

| Comando | Descrição |
| --- | --- |
| `ajuda` | Mostra a lista de comandos disponíveis. |
| `limpar` | Limpa a tela do terminal. |
| `desligar` | Desliga o sistema. |
| `reiniciar` | Reinicia o sistema. |
| `sergra -bolsh` | Abre o `bolsh` em uma janela do servidor gráfico. |
| `arquivos` | Abre o gerenciador de arquivos (só existe dentro da janela do `sergra`). |
| `sair` | Sai da janela do `sergra` (só existe dentro dela). |
| `boinstall` | Instalador do BoLinux no disco (menu de terminal). |
| `bop` | Lista e instala pacotes dos repositórios. |

## Detalhes

### `ajuda`

Mostra a lista completa de comandos disponíveis. O `bop` aparece com os
subcomandos completos (`bop listar`, `bop instalar`), em vez
de uma linha só. Não há `ajuda <comando>`: a ajuda é sempre a lista.

Dentro da janela do `sergra`, o comando `sergra` não aparece na lista;
fora dela, `sair` e `arquivos` não aparecem. Cada comando só existe onde
faz sentido.

### `limpar`

Limpa a tela e reexibe a identificação da distribuição
(`BoLinux v0.2 Build 0.17.2026`).

### `desligar` / `reiniciar`

Sincronizam o disco (`sync`) e pedem ao kernel para desligar
(`RB_POWER_OFF`) ou reiniciar. No QEMU, o desligar encerra a máquina
virtual. Se o desligamento falhar (por exemplo, sem ACPI), o QEMU pode ser
encerrado com `Ctrl+A` e depois `X`.

### `sergra -bolsh`

- Só aceita a forma exata `sergra -bolsh`; sem o argumento, mostra o uso.
- Inicia o programa separado `/programas/sergra` (`fork` + `exec` +
  `waitpid`).
- Dentro da janela, o `sergra` define `SERGRA_ATIVO` no ambiente do shell:
  o comando se recusa a abrir outra janela (sem recursão).
- Veja [interface-grafica.md](interface-grafica.md).

### `sair`

- Só existe dentro da janela do `sergra`.
- Pede ao `sergra` (processo pai) que encerre (`SIGTERM`) e aguarda o
  encerramento da janela. Fora da janela, não faz nada.

### `arquivos`

- Só existe dentro da janela do `sergra` (define `SERGRA_ATIVO`). Fora
  dela o `bolsh` a trata como comando inexistente e não a cita na ajuda.
- Executa o programa nativo `/programas/arquivos`, que pede ao `sergra`
  a janela do gerenciador de arquivos (segunda janela do ambiente).
- Se o gerenciador já estiver aberto, só traz a janela para frente - não
  abre uma terceira.
- Áreas: Sistema (`/`, protegido), Usuário (`/usuario`) e
  Atualizações (`/cache`). Veja
  [interface-grafica.md](interface-grafica.md#duas-janelas-o-gerenciador-de-arquivos).

### `boinstall`

- Executa `/programas/boinstall` com os argumentos dados.
- Ao sair do instalador, a tela é limpa e a identificação do BoLinux
  (`BoLinux v0.2 Build 0.17.2026`) volta a aparecer com o prompt.
- Só funciona no sistema ao vivo (`BoLinux.img`); se o BoLinux já está
  instalado no disco, o comando se recusa a abrir.
- Veja [instalador.md](instalador.md).

### `bop <subcomando>`

| Uso | Efeito |
| --- | --- |
| `bop listar` | Baixa o índice assinado do repositório, valida a assinatura e lista os pacotes (numerados), um por linha: número, nome, versão, build (`build 0.17.2026`) e descrição. Arquitetura e data aparecem na confirmação do `bop instalar`. |
| `bop instalar <n>` | Instala o pacote de número n (o mesmo número do `bop listar`), mostrando a build e a data/hora (padrão brasileiro) e pedindo confirmação (`s` = sim, `n` = não); usa o pacote do cache quando o hash confere, senão baixa, confere o hash contra o índice, extrai em `/` e oferece reiniciar. |

Um subcomando ausente ou inválido gera a mesma mensagem padrão do shell
para comando inexistente (`bolsh: comando não encontrado: ...`, código
127). No `ajuda`, o bop aparece como dois comandos completos
(`bop listar` e `bop instalar`). A numeração é a mesma em todos os
subcomandos (ordem do índice). Detalhes do formato e do fluxo em
[rede-e-pacotes.md](rede-e-pacotes.md).

## Onde está o código

| Peça | Arquivo |
| --- | --- |
| Laço principal do shell | `sistema/bolsh/bolsh.c` |
| Tabela de comandos | `sistema/bolsh/tabela.c` |
| Contrato dos comandos | `sistema/bolsh/comandos.h` |
| Comandos internos | `sistema/bolsh/comandos/<nome>.c` |

Cada comando fica em seu próprio arquivo. Para adicionar um, veja
[desenvolvimento.md](desenvolvimento.md).
