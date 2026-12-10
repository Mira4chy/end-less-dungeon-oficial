# Controle de versões do End-Less Dungeon

| Canal | Repositório | O que chega ao jogador |
| --- | --- | --- |
| Preview | `Mira4chy/end-less-dungeon`, privado, branch `preview` | Nada automaticamente. Código e experimentos para revisão do criador. |
| Oficial | `Mira4chy/end-less-dungeon-oficial`, público, branch `main` e Releases | Apenas o pacote de uma release estável publicada. |

## Aprovar uma versão

1. Escolha e teste a versão no preview. Preserve saves e execute os testes com dados isolados.
2. Exporte o jogo e o launcher. Escreva as notas concretas com `tools/notas_atualizacao.py`.
3. Prepare os arquivos com `python -X utf8 tools/preparar_release.py --versao X.Y.Z --exe "dist/End-Less Dungeon/End-Less Dungeon.exe" --launcher "dist/Launcher/End-Less Launcher.exe"`.
4. Crie uma release **em rascunho** neste repositório, com tag `X.Y.Z`. Anexe `jogo-windows.zip`, `manifest.json`, `End-Less-Launcher.exe` e `launcher-windows.zip`.
5. Confira os anexos e publique somente quando decidir liberar a versão. Deixe a opção de pré-lançamento desmarcada e marque a versão como mais recente.

O launcher usa `/releases/latest/download/manifest.json`. Rascunhos e pré-lançamentos não entram nesse endereço. Além disso, o manifesto precisa declarar `channel: stable`, a versão numérica `X.Y.Z` e o repositório oficial. Não há publicação automática a cada push.

Use uma tag nova para cada lançamento. Nunca substitua o ZIP de uma versão publicada. O manifesto guarda tamanho e SHA-256 do pacote, e o launcher só ativa a nova instalação após conferir e extrair os arquivos.

## Editar as novidades

Edite `conteudo/notas.json` na branch `main` deste repositório. `title` é o título, `version` é a versão exibida e `changes` é uma lista de textos. Salve como JSON válido com aspas duplas. O launcher consulta ao abrir, ao verificar atualizações e a cada cinco minutos.

Uma edição das notícias não publica uma build. Uma alteração no preview também não publica uma build. A publicação de uma release estável é a decisão que libera o jogo aos jogadores.

## Endereços do launcher

- Manifesto oficial: `https://github.com/Mira4chy/end-less-dungeon-oficial/releases/latest/download/manifest.json`
- Novidades: `https://raw.githubusercontent.com/Mira4chy/end-less-dungeon-oficial/main/conteudo/notas.json`
- Ranking: serviço independente. A publicação do jogo não ativa nem anuncia ranking online automaticamente.

Nenhum token do GitHub vai no jogo, no launcher ou no manifesto. Somente pacotes de distribuição e conteúdo público pertencem a este repositório.
