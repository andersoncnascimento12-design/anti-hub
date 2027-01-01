# Instrução ao Antigravity — repos/skills de edição de vídeo

Data: 2026-12-31. Ordem do Anderson: usar essas skills/repos de edição de vídeo na produção.
Fonte da lista: post do Instagram @Yik Chan "GitHub repo for free video editing" (2026-12-29).
Verificação do Muse no GitHub em 2026-12-31: 9 dos 10 repos existem de verdade, stars conferem
(aproximadas, sobem todo dia). `lucent-spaces/brag` NÃO foi encontrado — não usar, não baixar
nada com esse nome até confirmar a origem.

## Repos verificados (usar conforme a tarefa)

| Repo | Stars ~31/12 | Pra que serve | Quando usar |
|---|---|---|---|
| heygen-com/hyperframes | 117,6k | Editor de vídeo IA open-source da HeyGen: escrever HTML, renderizar MP4, refazer vídeo com agente | Motion graphics/HTML→MP4, vídeo longo quântico, cenas programáticas |
| OpenMontageInc/OpenMontage | 92,3k | Sistema de produção: prompt → roteiro, animação, voz, edição, render final | Pipeline completo de vídeo a partir de roteiro |
| browser-use/video-use | 33,0k | Editar vídeo com agente de código | Cortes/edição dirigidos por agente |
| lemomo-ai/lemo-opuscar | ~33k | Caixa de estilos de filme em código (99 estilos prontos, prompt de estilo + demo em código, sem modelo de vídeo) | Escolher estilo visual pronto e aplicar em código |
| Vincentwei1021/video-shotcraft | 30,2k | Skill de vídeo IA: promos cinematográficos editáveis com Remotion, 124 shot recipes, beat sync, sound design, export CapCut | Promo/shot cinematográfico, sincronia com batida |
| zhouxiaoka/autoclip | ~25k | Alternativa open-source ao OpusClip: vídeo longo → shorts com legenda, capa e copy, local-first, MCP | Cortar vídeo longo em shorts/reels |
| nexu-io/openmotion | ~21k | Alternativa Claude Motion/CapCut: vídeo de referência → motion graphics editável com brand kit, export MP4/Reels/Shorts/TikTok, 300+ guias Motion.md | Recriar motion de referência no nosso estilo |
| JuneYaooo/rea-video | 23,3k | Engenharia reversa de qualquer vídeo shot a shot (filmado, IA ou código) em formato VIDEO.md, com como refazer | Analisar referência frame a frame antes de imitar a forma |
| kajisho5/ffmpeg-skill | 19,8k | Edição via FFmpeg local pra agente: legenda, vertical, tirar pausas, loudness, sem nuvem/API key | Ajustes rápidos locais, legenda, loudness, vertical |

Não verificado: lucent-spaces/brag (24.883 stars no post) — repo não encontrado na busca do GitHub. Fora da lista até prova contrária.

## Como o Antigravity deve usar

1. Antes de cada produção, escolher a ferramenta pelo tipo de tarefa (tabela acima), não instalar tudo de uma vez.
2. Ler o README/skill do repo escolhido na íntegra antes de rodar qualquer coisa. Código de terceiro: revisar o que instala/executa, nada de script cego, nada de token/chave em chat ou commit.
3. Referência viral → primeiro `rea-video` pra decompor shot a shot, depois recriar a FORMA com conteúdo próprio (nunca footage/texto do criador).
4. Vídeo longo quântico/Deus: `hyperframes` ou `openmotion` pro motion (nada estático >1s), `ffmpeg-skill` pra legenda/loudness/finalização, `autoclip` pra gerar shorts do longo.
5. Promo/shot de produto: `video-shotcraft`. Estilo visual novo: testar 1 estilo do `lemo-opuscar` em preview curto antes de render longo.
6. Regras que continuam valendo: fato/hipótese/invenção separados, sem depoimento inventado, sem promessa médica, sem recomendação de compra, confirmar nome+handle+ID do canal antes de upload, nada postar sem ordem do Anderson.
7. Entregar preview curto pra aprovação antes de render longo. Reportar qual repo usou, o que gerou e onde está o arquivo.

## Prioridade sugerida de teste (1 por vez, preview curto)

1. hyperframes — motion HTML→MP4 pro vídeo longo.
2. rea-video — decompor a próxima referência viral.
3. ffmpeg-skill — legenda/loudness local sem custo.
4. autoclip — shorts a partir de vídeo longo pronto.
