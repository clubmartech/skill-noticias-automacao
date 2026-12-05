# Índice de impacto da notícia (1 a 10)

> Regra opcional (`noticias.impacto` no contexto do projeto). Toda notícia publicada (e todo artigo) recebe uma nota que diz se os posts do mesmo tema precisam ser revisados. Quem aplica o alerta e a caixa no site é o mecanismo do seu CMS (plugin, script ou processo manual); o texto abaixo usa nomes genéricos para campos e comandos, que você mapeia para os do seu ambiente.

## Níveis vigentes

| Nota | O que acontece nos posts afetados |
| --- | --- |
| **8 a 10** | **Atualização automática:** o mecanismo insere no topo do post uma caixa "Atualização em dd/mm/aaaa" com o resumo (excerpt) e o link da notícia, abre a revisão e limpa o cache. Revisão em 2 dias úteis (9–10) ou 7 dias (8). |
| **6 e 7** | **Alerta:** aviso "Conteúdo em atualização" no topo do post, com link para a notícia, e revisão em 30 dias (6) ou 7 dias (7). O conteúdo do post não muda. |
| **1 a 5** | Só pauta. Nada aparece nos posts. |

Os limites e prazos acima são o padrão da régua; o projeto os guarda numa opção do CMS ou no contexto. Mudança de nível é decisão do responsável editorial (`operacao.aprovacao`).

## Como dar a nota

**Nota = nível do fato + ajustes**, sempre entre 1 e 10.

| Nível | Nome | Critério |
| --- | --- | --- |
| 1 | Ruído | Opinião ou boato sem fonte. |
| 2 | Sinal fraco | Oscilação em ferramentas sem confirmação oficial. |
| 3 | Ferramenta | Mudança em ferramenta de medição ou relatório; não muda resultado. |
| 4 | Indício | Material não oficial com autenticidade verificada, ou fala informal de porta-voz. |
| 5 | Recomendação | Documentação oficial revista, ou recurso limitado ou removido. |
| 6 | Técnico | Mudança técnica oficial com data, ou update de um sistema específico. |
| 7 | Rotina | Update oficial amplo sem mudança declarada além do usual. |
| 8 | Mudança declarada | Update amplo com mudança declarada, ou formato novo lançado em escala. |
| 9 | Reorganização | Sistemas centrais fundidos ou criados, novas políticas, ou formato novo disponível em português. |
| 10 | Paradigma | Muda o que significa fazer a disciplina. |

Ajustes:

- **+1 acervo:** a notícia mexe no assunto central de 5 ou mais posts do projeto.
- **−1 alcance:** vale só para outro mercado ou outro idioma que não os de `mercado.paises` e `mercado.idioma`. Quando chegar ao seu mercado, é notícia nova e nova nota.

A escala nasceu com updates de algoritmos de busca, mas vale para qualquer tema: troque "core update" pelo equivalente da área (ex.: mudança de política de uma rede de anúncios, nova versão de API de CRM, regra nova de privacidade ou de saúde, mudança de norma técnica do setor).

### Fora de busca/SEO: leitura sugerida para os casos comuns (a ratificar pelo projeto)

Numa nota retroativa sobre um acervo grande de notícias e artigos, os casos comuns fora de busca foram lidos assim:

| Fato | Nível |
| --- | --- |
| Aquisição, IPO, resultado, troca de executivo, incidente de terceiro, declaração sem dado | 2 |
| Ferramenta de medição ou relatório, erro de ferramenta, acordo de licença, decisão judicial de caso | 3 |
| Teste, beta, estudo ou pesquisa de terceiro, parecer ou decisão preliminar, anúncio sem data | 4 |
| Recurso ou produto novo lançado, documentação oficial nova ou revista, recurso removido | 5 |
| Mudança oficial com data que altera o que um post ensina: regra, padrão de configuração, política, versão vigente com preço | 6 |

Nota 6 ou mais com nenhum post cujo assunto central mude fica registrada com a lista de posts afetados vazia: nada aparece no site.

## Artigos também recebem nota

O mecanismo pode aceitar artigo como origem, com os mesmos três campos e a mesma régua. A nota mede o **fato novo** que o artigo traz para o acervo:

- Guia, lista, tutorial ou atualização de guia sem fato novo: **1** ("nada a revisar em outros posts").
- Artigo que só consolida fatos já noticiados e avaliados: **3**; a nota já está na notícia de origem, não se reaplica.
- Artigo com especificação oficial revista (formatos, tamanhos): **5**.
- Artigo que traz fato novo ainda sem notícia: dê a nota do fato, como faria numa notícia.

A caixa automática de um artigo termina em "Leia o artigo".

## Antes de escolher os posts

Leia o post candidato. Se ele já trata do fato (ex.: o título ou o corpo já citam a versão nova), não o inclua: o alerta seria falso. Exemplo: o post sobre um gerador de imagens saiu da lista porque já cobria a versão nova que a notícia anunciava.

## Posts afetados

1. Peça ao mecanismo a sugestão de posts (por exemplo, posts com tags em comum com a notícia) e busque no site pelo tema.
2. Escolha só os posts cujo **assunto central** muda com o fato, normalmente 2 a 6. Um core update de rotina não justifica alerta em post de ferramenta.
3. Na dúvida sobre incluir um post, não inclua: a caixa automática fica visível no topo.

## Gravar

Depois de publicar a notícia, grave os três campos (REST, MCP ou wp-cli):

- `impacto_nota`: a nota (inteiro).
- `impacto_motivo`: a conta em uma linha, ex.: "Nível 8 (update de algoritmo com mudança declarada) +1 acervo (guias do tema)".
- `impacto_posts`: lista de IDs.

Os nomes dos campos são sugestão; use os do seu CMS e registre-os em `noticias.impacto`.

No `meta.json` da peça, os mesmos dados vão em `"impacto": {"nota": 7, "motivo": "…", "posts": [123]}`. O `validar_conteudo.py` reprova notícia sem nota, avisa em artigo sem nota e pede conferência quando a nota é 6 ou mais sem posts ou 8 ou mais com posts.

O mecanismo aplica sozinho pouco depois (agendador do CMS), só para nota 6 ou mais. Se houver comando para aplicar na hora, rode primeiro em modo simulação e depois de verdade, e confira a fila de revisão.

## Na mensagem final da rodada

Para cada notícia: a nota, a conta e os posts que receberam alerta ou caixa automática. Nota 8 ou mais aparece no topo da lista, porque mudou post publicado.

## Desfazer

Desfazer remove a caixa e os avisos que a notícia aplicou (o mecanismo deve oferecer essa operação). O histórico de revisões do CMS guarda o conteúdo anterior de cada post.

## Revisão humana

A fila de revisão fica no painel do CMS. Revisar o post e clicar em "Marcar como revisado" troca o aviso por "Atualizado em dd/mm/aaaa após: …". A caixa automática continua no post como registro da mudança; quem revisa pode integrá-la ao texto. Post com caixa automática pendente não mostra o aviso vermelho por cima: a caixa já sinaliza a atualização, e os outros alertas continuam na fila.
