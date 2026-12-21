# Desenvolvimento

Convenções e dicas para quem vai mexer no código do BoLinux.

## Ciclo de trabalho

```bash
sudo ./compilar.sh      # compila tudo e gera BoLinux.img
./rodar.sh              # testa no QEMU (terminal serial)
./rodar.sh --janela     # testa com janela gráfica
```

O kernel é recompilado só quando necessário (`build/kernel` é preservado);
programas, árvore raiz e imagem são refeitos a cada execução.

## Onde mexer em cada coisa

| Quero mudar... | Vá para... |
| --- | --- |
| Identidade/versão/build | `sistema/biblioteca/versao.h` |
| Comportamento do init | `sistema/init/init.c` |
| Prompt/laço/edição de linha do shell | `sistema/bolsh/bolsh.c` |
| Comandos do shell | `sistema/bolsh/comandos/` e `tabela.c` |
| Janela/gráfico | `sistema/sergra/` |
| Instalador | `sistema/boinstall/` |
| Bibliotecas do sistema | `sistema/biblioteca/` |
| Configuração do kernel | `kernel/bolinux.fragmento` |
| Menu de boot | `bootloader/boiniciar/boiniciar.conf` |
| Bootloader (código, menu, leitor UltraFS) | `BoIniciar/` |
| Conteúdo de `/configuracoes` | `raiz/configuracoes/` |
| Processo de build | `compilar.sh` |
| Execução no QEMU | `rodar.sh` |
| Documentação | `wiki/` e `README.md` |

## Convenções do projeto

- **Tudo em português:** nomes de arquivos do sistema, mensagens,
  comandos, comentários e documentação. Só o que vem do upstream mantém o
  inglês (kernel); bibliotecas usam sempre a extensão `.bib`
  (`libc.bib`, `libssl.bib`).
- **Um comando por arquivo:** cada comando interno do shell tem seu
  `.c` em `sistema/bolsh/comandos/`.
- **Módulos com cabeçalho:** bibliotecas expõem `nome.h` + `nome.c`.
- **Extensões próprias:** `.bib` para bibliotecas do BoLinux, `.bop`
  para pacotes.
- **Versão centralizada:** nunca repita a build em código; use
  `bolinux_identidade()` de `libbo`.
- **Kernel intocado:** mudanças de configuração vão no fragmento, nunca
  em `linux-7.3.9/`.

## Como adicionar um comando ao shell

1. Crie `sistema/bolsh/comandos/<nome>.c` com a assinatura
   `int cmd_<nome>(int argc, char **argv)`.
2. Declare a função em `sistema/bolsh/comandos.h`.
3. Registre na tabela em `sistema/bolsh/tabela.c`:

   ```c
   { "<nome>", "Descrição em português", cmd_<nome> },
   ```

4. Recompile: `tabela.c` e `comandos/*.c` viram a `libbolsh.bib`
   automaticamente (o `compilar.sh` usa `comandos/*.c`).
5. Teste no QEMU com `ajuda <nome>` e executando o comando.

Se o comando só fizer sentido em algum contexto (como `sair`, que só
existe dentro da janela), ajuste também a função `ocultar()` em
`ajuda.c` e verifique o contexto no próprio comando.

## Como adicionar uma biblioteca

1. Crie `sistema/biblioteca/<nome>.h` e `<nome>.c`.
2. Adicione a compilação no `compilar.sh` (padrão `-Wl,-soname,lib<nome>.bib`)
   e a cópia para `/bib` na árvore.
3. Ligue os programas que a usam.
4. Documente em [bibliotecas.md](bibliotecas.md).

## Dicas de teste

- **Boot automatizado no QEMU** (sem interação):

  ```bash
  { sleep 8
    printf 'ajuda\n'; sleep 1
    printf 'limpar\n'; sleep 1
    printf 'desligar\n'
  } | timeout 60 qemu-system-x86_64 -m 256M \
        -drive file=BoLinux.img,format=raw,if=ide \
        -nographic -no-reboot
  ```

- **Inspecionar a imagem** (com o QEMU fechado):

  ```bash
  sudo mount -o loop BoLinux.img /mnt/BoLinux
  find /mnt/BoLinux
  sudo umount /mnt/BoLinux
  ```

- **Testar o instalador:** use o segundo disco (`disco-instalacao.img`)
  que o `rodar.sh` anexa - ele persiste entre execuções. Nunca o apague.
- **Ver a configuração do kernel:**

  ```bash
  make -C linux-7.3.9 O=build/kernel menuconfig
  ```

## Ao terminar uma mudança

- Recompile e teste no QEMU (terminal e, se afetar gráfico, janela).
- Atualize a documentação afetada em `wiki/` e as tabelas do `README.md`
  / `bolinux-site/` quando algo visível mudar.
- Se a build mudou, atualize `versao.h` e todas as referências à build na
  documentação.
