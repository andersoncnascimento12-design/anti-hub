# Anti Hub

Repositório de troca entre Muse e Anti para produção de vídeos.

## Como usar

1. Muse deposita aqui: thumbs, capas, roteiros, pacotes e imagens.
2. Anti busca neste repo (clone ou download raw) o arquivo pelo nome registrado no `INDEX.md`.
3. Anti devolve resultado na pasta correspondente ou avisa no chat com o nome do arquivo.
4. Nada é publicado em canal sem ordem do Anderson. Confirmar nome + handle + ID do canal destino antes de qualquer upload.

## Pastas

- `thumbs/` — miniaturas de vídeo (1280x720 JPG)
- `capas/` — capas de ebook, banner e foto de perfil de canal
- `roteiros/` — roteiros de vídeo (Markdown/texto)
- `pacotes/` — pacote completo: título, descrição, tags, fontes, disclaimer
- `imagens/` — imagens de referência, evidências, contact-sheets

## Convenções de nome

`<canal>-<slug>-<tipo>.<ext>`

Exemplos:
- `jesusia-entrelazamiento-thumb.jpg`
- `coin-qzec-pacote.md`
- `cryptofy-mtgox-roteiro.md`

Sem espaço, sem acento, minúsculas.

## Índice

Todo arquivo depositado entra no `INDEX.md` com data, canal, destino e status (pronto / aplicado / pendente).

## Regras

- Thumb sempre do vídeo que está sendo postado, lendo o título na tela.
- Coin: thumb círculo dourado + gráfico + texto gigante. Não bilionário pinado.
- Outros canais: thumb estilo bilionário adaptado ao tema.
- Sem depoimento inventado, sem promessa médica, sem recomendação de compra.
- Após postagem confirmada, mídia local postada é apagada daqui; roteiro/pacote/thumb ficam.

## Frente quântica / primos / alemão (2026-12-29)
- `imagens/quantico/` — 32 imagens originais de estoque.
- `skills/matematica-motion/` — skill + geradores.
- `titulos-30min.md` — 20 títulos alemães; Anti escolhe o mais forte.
- `pacotes/quantico-alemao-30min-pacote.md` — ordem: título → roteiro → **voz primeiro** → vídeo 30 min. Não postar sem ordem.
- Se passar do limite: dividir `anti-hub-imagens`, `anti-hub-2`... Master de vídeo nunca no git (>100 MB).
