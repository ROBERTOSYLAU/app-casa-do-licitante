# Maestro das skills — Instagram @areadalicitacao

Atualizado: 03/12/2026 01:45 (Teresina). Leia junto com `00_LEIA-ME_BRIEFING.md`.

Regra do Roberto: em todo post, Claude escolhe as skills certas e aciona sozinho. Se alguma skill só abre por comando, ou depende de chave, site liberado ou pagamento, Claude avisa na hora com a frase exata que o Roberto deve mandar. Nunca devolver o trabalho para ele.

## 1. Fluxo de um post (qualquer formato)

| Etapa | Skill principal | Skills de apoio | Quando entra |
|---|---|---|---|
| 1. Pauta | `pauta-area-da-licitacao` | `content-strategy` (prioridade e calendário), Firecrawl (`firecrawl_search`, news-coverage) | Sempre, antes de qualquer tema |
| 2. Verificação técnica | `especialista-tecnico-area-da-licitacao` | Firecrawl (busca e leitura de fonte oficial), `social-media-skills:content-research-and-sourcing` | Tema de imposto, lei, nota fiscal, contabilidade |
| 3. Sabatina da ideia | `grill-me` | — | Tema novo ou formato novo: perguntas numeradas com resposta recomendada |
| 4. Gancho e chamada | banco `ganchos/ganchos.md` + `chamadas-area-da-licitacao` | `social-media-skills:hook-writer` | Capa de todo post |
| 5. Texto | `copy-area-da-licitacao` (obrigatória) | `social-media-skills:carousel-writer`, `caption-writer` | Slides e legenda |
| 6. Capa (arte) | Nano Banana Pro (gemini-3-pro-image) com prompts do banco YouMind | `social-media-skills:image-prompt`/`nano-banana`, `quote-cards-and-text-graphics`, `frontend-design`, `canvas-design` | Capa sempre diferente dos slides e dos posts anteriores |
| 7. Slides internos | `carrossel-area-da-licitacao` (HTML + Playwright, 1080x1350) | `frontend-design` | Carrossel |
| 8. Revisão final | `anti-ui-slop` (portão final: nada genérico) | checklist de legibilidade da `quote-cards-and-text-graphics` | Antes de mostrar ao Roberto |
| 9. Aprovação | Capa sozinha → folha única → cards | — | Só publica com "pode postar" |
| 10. Publicação | Windsor.ai (`create_carousel_post` / `create_image_post` / `create_story`) | — | Depois da aprovação |
| 11. Depois | `01_REGISTRO_DE_POSTS.md` | `analytics-and-reporting`, `hashtag-strategy`, `engagement-routine`, `instagram-growth` | Métricas, seguir perfis do ramo, impulsionamento |

## 2. Por formato

| Formato | Skills |
|---|---|
| Carrossel | fluxo completo acima |
| Post único (imagem) | `quote-cards-and-text-graphics` + Nano Banana Pro + `copy-area-da-licitacao` |
| Story | `social-media-skills:story-writer` + `interactive-content` (enquete, caixa de pergunta) |
| Reels | `reels-script` → gravação → `video-use` (edição) → `captions-and-clipping` |
| Pesquisa em vídeo do YouTube | `video-lens` |
| Impulsionar post / seguir gente do ramo | `instagram-growth`, `engagement-routine`, `social-selling-and-dm` |
| Site / landing da Área | `web-design-guidelines`, `anti-ui-slop`, `seo-audit` |
| Planos e preço do SaaS | `pricing` |

## 3. O que só funciona com ação do Roberto

| Skill / ferramenta | O que falta | Frase para o Roberto mandar depois de resolver |
|---|---|---|
| Nano Banana Pro (capas premium) | Ativar faturamento da chave no aistudio.google.com (plano grátis = 0 imagens) | "ativei o faturamento, gera os banners" |
| `video-lens` | Liberar `youtube.com` e `www.youtube.com` em Configurações > Recursos > Sites permitidos | "liberei o YouTube, resume esse vídeo: <link>" |
| `video-use` | Chave da ElevenLabs (transcrição) | "minha chave ElevenLabs é ..." |
| `find-skills` (busca no skills.sh) | Liberar `skills.sh` nos sites permitidos | "liberei o skills.sh, procura skill de ..." |
| `caveman` | Só liga por comando; deixar desligado na criação de posts | "modo caveman" / "normal mode" |
| `grill-me` | Abre sozinho, mas pode ser pedido | "me sabatina sobre ..." |
| Excluir post no Instagram | Windsor sem permissão de apagar; Claude apaga pelo Chrome | — |

Segurança: chaves (Gemini, ElevenLabs) ficam só no ambiente da conversa. Nunca no GitHub nem nesta pasta (o repositório é público).

## 4. Sites já liberados (03/12/2026)

`aiplatform.googleapis.com`, `generativelanguage.googleapis.com`, `cms-assets.youmind.com`.

## 5. Skills instaladas em 03/12/2026

Firecrawl (conector + plugin), Playwright (Microsoft), Social Media Skills, Caveman, grill-me, find-skills, agent-browser, anti-ui-slop, web-design-guidelines, seo-audit, video-lens, video-use, content-strategy, pricing. Canvas Design já existia.

Descartadas: ComfyUI (precisa de placa de vídeo e erra texto em português; não roda aqui), Canva para capa (Roberto não gostou).
