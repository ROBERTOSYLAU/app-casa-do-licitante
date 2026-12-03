# Central do Instagram — Área da Licitação (@areadalicitacao)

Atualizado em 02/12/2026, 23h50 (horário de Teresina).

Este arquivo é o ponto de partida. Numa conversa nova com o Claude, diga:
"Leia o 00_LEIA-ME_BRIEFING.md da central do Instagram e continue de onde paramos."

## Onde fica tudo

- **Esta pasta (PC):** `Desktop\ÁREA DO ROBÔ DE LANCE\INSTAGRAM POSTS ÁREA DO LANCE`. Cópia de trabalho para ver e aprovar.
- **GitHub (espelho):** repositório `ROBERTOSYLAU/app-casa-do-licitante`, branch `midia-posts`, pasta `central-instagram/`. As imagens publicadas no Instagram saem dos links públicos desse branch.
- **Banco de ganchos e skill de copy no GitHub:** branch `marketing/ganchos-copy` (PR aberto), pasta `docs/marketing/skills/copy-area-da-licitacao/`.
- **Relatório CBS e IBS (doc):** https://claude.ai/artifact/MfXqhVkyDZ3n8tEeqBT1BV

## Estrutura da pasta

| Arquivo ou pasta | O que tem |
|---|---|
| `00_LEIA-ME_BRIEFING.md` | Este guia: como funciona, regras, ferramentas |
| `01_REGISTRO_DE_POSTS.md` | Todo post: data e hora, tema, gancho, status, quem postou, como, skills, link |
| `02_SKILLS.md` | Cada skill, para que serve, ordem de uso e qual rendeu mais |
| `03_DECISOES.md` | Decisões tomadas, quantas rodadas levaram e o que aprendemos |
| `04_PAUTAS_FUTURAS.md` | Temas na fila, com gancho e fonte |
| `ganchos/ganchos.md` | Banco dos 80 ganchos, com os já usados marcados |
| `posts/AAAA-MM-DD_HHMM_tema_STATUS/` | Uma pasta por post: `00_folha.jpg` (visão geral) e os slides `01..` |

Regras da pasta:
- Nome da pasta do post: data e hora da versão final + tema + status (`PUBLICADO`, `EM-APROVACAO`, `APAGADO`).
- Se um banner for refeito por erro, a versão velha é apagada e só fica a nova. A data e hora da pasta passa a ser a da versão nova.
- Status muda junto com a pasta (ex.: `EM-APROVACAO` vira `PUBLICADO` depois de postar).

## Fluxo de um post (ordem fixa)

1. **Pauta** — skill `pauta-area-da-licitacao`: ler o registro, conferir os posts no ar (Windsor), buscar notícias atuais. Não repetir tema nem gancho dos últimos 30 dias.
2. **Especialista** — skill `especialista-tecnico-area-da-licitacao`: pesquisar em fonte oficial (Planalto, gov.br, Receita), cobrir o tema inteiro, dizer para quem serve, achar a regra que só existe em licitação. Gerar relatório antes de escrever.
3. **Chamada** — skill `chamadas-area-da-licitacao`: 5 opções (2 da ideia do Roberto, 2 do banco de ganchos, 1 do fato), pontuar e escolher.
4. **Copy** — skill `copy-area-da-licitacao`: gate de 3 perguntas, teste de troca, auditoria de promessas.
5. **Capa primeiro** — mostrar só a capa. Aprovada, fazer o resto.
6. **Folha única** — mostrar todos os slides numa imagem só (`00_folha.jpg`). Aprovada, gerar os cards em tamanho real.
7. **Verificação** — o Claude confere sozinho cada número e frase na fonte oficial antes de mostrar. Nunca devolver a checagem ao Roberto.
8. **Publicar** — só depois de "pode postar". Subir os JPEGs no GitHub (branch `midia-posts`), publicar pelo Windsor, conferir no perfil.
9. **Registrar** — atualizar `01_REGISTRO_DE_POSTS.md`, a pasta do post e o espelho no GitHub.

## Regras de conteúdo e arte (aprendidas com o Roberto)

- Formato 4:5 (1080 x 1350). Nunca quadrado.
- Carrossel abre com a marca e fecha com a marca.
- Capa: gancho do banco em letra grande. Nada de rótulo "Você sabia?".
- Um gancho diferente por post. Adaptar para licitação quando não encaixa direto.
- O formato que o gancho promete vale do primeiro ao último slide (ex.: mito x verdade em todos, dividido na vertical).
- Capa chamativa e diferente dos slides internos; cada post com visual diferente do anterior (cor, fonte, composição).
- Tema técnico (imposto, lei): cobrir o tema inteiro (ex.: CBS e IBS), separar por perfil (MEI, Simples, Presumido, Real) e dizer para quem serve.
- Tempo verbal certo: o que ainda não aconteceu não vai no passado ("TAXADO a partir de janeiro de 2027", não "te taxei").
- Frase sem prova não entra. Classificação nossa leva "avaliação da Área".
- Nunca parecer post do governo: sem brasão nem logo gov.br. Bandeira do Brasil só completa (com o lema).
- Rótulos importantes (MITO, VERDADE) em tamanho grande, não miúdo.
- Logística em outro estado: falar em "nota fiscal estruturada" ou "venda à ordem", nunca "triangulação". Tema guardado para mais à frente.

## Linhas visuais já usadas

| Linha | Onde | Características |
|---|---|---|
| Escura da landing | posts de documentos e dispensa | marinho #0B2344/#050C18, âmbar #FFA800, Inter Tight + Geist Mono, grade e brilhos |
| Clara gov (interna) | slides internos CBS/IBS | fundo #EEF3FA pontilhado, faixa verde/amarelo/azul, Bricolage Grotesque + IBM Plex Mono, cards brancos |
| Capa verde e azul | capa CBS/IBS | fundo azul-claro, plenário em bolinhas verde/azul, bandeira ondulando, Raleway 900, carimbo vermelho |

Próximo post: escolher uma linha diferente da última capa.

## Ferramentas e contas

- **Instagram:** @areadalicitacao, conta profissional. No Windsor.ai, conector `instagram`, conta `17841460501572107`.
- **Publicar:** Windsor `create_carousel_post` com URLs públicas `raw.githubusercontent.com/ROBERTOSYLAU/app-casa-do-licitante/midia-posts/...`.
- **Apagar post:** o Windsor ainda não tem permissão de exclusão. Até reconectar o Instagram no Windsor ("Connect with Facebook instead", aceitar todas as permissões), apagar pelo Chrome logado na conta.
- **Métricas:** a leitura do Windsor vem de cache; alcance e salvamentos ainda não entram.
- **Gerar arte:** HTML/CSS renderizado em Chrome headless (Playwright), JPEG qualidade 90.
- **Fontes oficiais preferidas:** Planalto (texto compilado da LC 214/2025), gov.br/Receita, Agência Gov, Agência Senado, CGSN.

## Pendências em aberto

- Post CBS/IBS: capa aprovada ("Top"), folha interna aprovada. Falta o "pode postar" e a legenda final.
- Depois de 15/12/2026: post novo com a alíquota da CBS definida pelo Senado.
- Confirmar na Nota Técnica do Portal NF-e os campos de compra governamental antes de usar em arte.
- Merge do PR `marketing/ganchos-copy` no GitHub.

## Maestro das skills
Antes de qualquer post, leia `05_MAESTRO_SKILLS.md`: qual skill entra em cada etapa, por formato, e o que depende de ação do Roberto.

Prompt para o ChatGPT ajudar nas artes: `06_PROMPT_MESTRE_CHATGPT.md`.

## Logomarca
Arquivos oficiais em `marca/` (cópia de Documents\Codex\2026-12-01\logo-design-atypica-c-users-sylaunitro\outputs\Area-da-Licitacao\01-azul-e-amarelo). Use `area-da-licitacao.png/.svg` nos posts; `assinatura-com-brasil` é a versão com o mapa; `marca-site.svg` é a do site.
