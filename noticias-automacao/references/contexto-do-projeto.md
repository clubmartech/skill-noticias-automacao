# Contexto do projeto — notícias

Camada de configuração desta skill. O `SKILL.md` descreve o runbook para qualquer site ou blog; aqui fica o que é do seu
projeto. Preencha no `CONTEXTO-DO-PROJETO.md` (ou em `CONTEXTO_PROJETO`); o que faltar, o agente pergunta na hora da tarefa
e oferece gravar.

## Campos usados

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | assinatura e voz institucional | Empresa Exemplo | recomendado |
| `marca.tom_de_voz` | tom da notícia | técnico e sóbrio | recomendado |
| `mercado.idioma` / `mercado.paises` | idioma e variante; lei de imprensa e privacidade aplicável | pt-PT; Portugal | sim |
| `mercado.segmento` | setor coberto | clínicas de reabilitação; SaaS B2B; varejo de moda | sim |
| `publico.principal` | para quem a seção "o que isso significa" é escrita | gestores de clínica | sim |
| `canais.cms` / `canais.cms_conector` | onde nascem as notícias (tipo de conteúdo, campos, taxonomias) | WordPress com conector MCP; Ghost; Webflow | sim, para subir |
| `canais.esp` | e-mail do resumo de conferência, se houver | Brevo | não |
| `operacao.automacao` | agendador da rodada automática | cron, n8n, Make | não |
| `operacao.aprovacao` | quem revisa e quem pode autorizar publicação direta | o editor responsável | sim |
| `operacao.regras_do_projeto` | guardrails de publicação | arquivo de regras | não |
| `noticias.temas` | assuntos que valem pauta (e os que não valem) | regulação, lançamentos de equipamento, congressos | sim |
| `noticias.fontes` | fontes oficiais, feeds, changelogs, painéis de status, com link | lista de URLs; saber quais costumam dar 403 | sim |
| `noticias.radar` | entrada da rotina diária (boletim, caixa de e-mail com marcador, lista de pautas) | caixa `radar@` com marcador "RSS" | não |
| `noticias.tamanho_palavras` | faixa de palavras de texto puro | 600–800 (padrão) | não |
| `noticias.publicacao` | `rascunho` (padrão) ou `direta` na rotina registrada, com autorizador e data | rascunho | não |
| `noticias.campo_fontes` | nome do campo do CMS que guarda os links das fontes e formato esperado | `link_sources` = lista de objetos título/URL | recomendado |
| `noticias.impacto` | liga o índice de impacto e diz como aplicar alerta e caixa de atualização (plugin, script ou manual) | ativo, via plugin do CMS | não |

Campos novos, criados para esta skill (grupo `noticias`): `noticias.temas`, `noticias.fontes`, `noticias.radar`,
`noticias.tamanho_palavras`, `noticias.publicacao`, `noticias.campo_fontes`, `noticias.impacto`.

## Sem o campo

- Sem `noticias.fontes` ou `noticias.temas`: peça ao usuário as fontes que ele considera oficiais; sem fonte aberta, não há pauta.
- Sem `canais.cms`: redija e entregue o pacote local (texto, metadados, fontes e imagem); o envio espera o destino.
- Sem `noticias.publicacao`: tudo vai como rascunho. Publicação direta só com pedido explícito na conversa.
- Sem `noticias.campo_fontes`: ponha as fontes ao fim do texto no formato do tema, e avise que o ideal é um campo próprio.
- Sem `noticias.impacto`: pule a nota de impacto; ofereça ativar se o site tiver conteúdo que envelhece com cada notícia.
- Sem `noticias.tamanho_palavras`: use 600–800 e avise.

## Fontes e monitoramento (preencher)

Liste, por fonte: nome, link, tipo (feed RSS/Atom, página de changelog, painel de status, sala de imprensa, documento
regulatório), estado conhecido (responde 403 a robô? exige JavaScript?), e a via alternativa. Guarde também a lista de
"histórias em andamento" que o projeto acompanha (ver [`historias-em-andamento.md`](historias-em-andamento.md)).

## Destinos e registro

- Pacote local da notícia: pasta com `noticia.html`, `meta.json` (inclui `impacto`, `fontes`, `calculos`, `fontes_internas`) e a imagem.
- Registro primário: o CMS do projeto. O que foi publicado, a nota de impacto e o resultado ficam lá; relatórios de rodada ficam no
  repositório de ativos (`operacao.repositorio_ativos`), não em documentos de método.
