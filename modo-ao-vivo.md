# Modo ao vivo x sistema instalado

O BoLinux pode rodar de duas formas, e o `/iniciar` decide qual delas usar
no boot olhando o marcador `/inicio/ao-vivo`:

| Modo | Raiz | Alterações |
| --- | --- | --- |
| **Ao vivo** (`BoLinux.img`) | Partição UltraFS da imagem → copiada para tmpfs | Só na RAM; somem ao reiniciar |
| **Instalado** | Partição do disco (por `PARTUUID`) | Gravadas no disco; persistem |

A decisão vem de `disco_sistema_ao_vivo()` (`sistema/biblioteca/disco.c`):
a imagem gerada pelo `compilar.sh` traz `/inicio/ao-vivo`, e o instalador
remove esse marcador do sistema copiado para o disco.

## Modo ao vivo: o sistema inteiro na RAM

Quando o kernel monta o UltraFS da imagem como raiz
(`root=PARTUUID=... rootfstype=ultrafs`) e o marcador existe, o
`/iniciar` entende que está rodando ao vivo:

1. monta um `tmpfs` em `/memoria`;
2. copia recursivamente toda a árvore do sistema para ele, preservando
   modos e links simbólicos;
   - no primeiro nível são pulados `/dev`, `/dis`, `/info` e `/memoria`
     (são montagens virtuais, não fazem parte do sistema);
3. troca a raiz para o tmpfs com `pivot_root`, deixando a imagem
   original em `/imagem`;
4. garante que `/imagem` esteja montada somente leitura (remonta se
   preciso);
5. monta `devtmpfs` em `/dis` e `proc` em `/info` dentro da nova raiz.

A partir daí todo o sistema roda da RAM: abrir programas, criar arquivos e
instalar pacotes com `bop` nunca grava no `BoLinux.img`. A imagem
original continua acessível em `/imagem`, somente leitura.

Se a cópia ou o `pivot_root` falharem (por exemplo, sem RAM suficiente), o
init avisa e continua direto da imagem, também sem gravar no disco.

> **Consequência prática:** no modo ao vivo, tudo o que você fizer some ao
> reiniciar. Isso é proposital - o `BoLinux.img` nunca é alterado.

## Sistema instalado: raiz na partição

Quando a raiz já é uma partição (`root=PARTUUID=...`, ou `/dev/sdX2` no
conf), o BoLinux está instalado no disco:

- o init remonta a raiz em leitura e escrita (o BoIniciar inicia
  somente leitura);
- as alterações (arquivos, pacotes instalados pelo `bop`) são gravadas na
  partição e sobrevivem ao reiniciar.

## O instalador e os dois modos

O `boinstall` só funciona no sistema **ao vivo**: ele copia o sistema
padrão (a partição UltraFS da imagem, montada em `/imagem`) e a ESP para o
disco, sem as alterações feitas na RAM. O disco instalado recebe o sistema original, e
não o que você mudou na sessão ao vivo. Veja
[instalador.md](instalador.md).

## Por que dois modos?

| Decisão | Motivo |
| --- | --- |
| Ao vivo em tmpfs com `pivot_root` | A imagem nunca é gravada: o sistema roda na RAM e as alterações somem ao reiniciar. |
| Instalador clona a imagem padrão | O disco instalado recebe o sistema padrão, sem as alterações feitas na RAM. |
| Imagem somente leitura como raiz | O kernel não precisa de initramfs nem de escrita na imagem. |

## Onde ver isso na prática

- O boot ao vivo mostra `[init] Modo ao vivo: copiando o sistema para a memória RAM...`
  e depois `[init] Sistema em execução na RAM: as alterações são perdidas ao reiniciar.`
- O boot instalado mostra `[init] Modo instalado: as alterações são salvas no disco.`
- Para observar a memória em uso no QEMU, acompanhe a cópia inicial - ela
  leva alguns segundos em `-m 256M`.
