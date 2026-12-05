# Interface — noticias-automacao

**Quando entra:** Runbook ponta a ponta de notícias: temas do dia em fontes oficiais e RSS, duplicidade no site, redação no formato notícia (600–800 palavras, com "o que isso significa para o mercado"), imagem de destaque, upload no CMS com o deep link da fonte e conferência. Orquestra redação, imagem e site. Use para "publica as notícias de hoje", "busca e posta as novidades", "roda o fluxo de notícias", "faz a leitura diária", "lê o radar", "o que saiu de X hoje". NÃO use para artigo evergreen ou verbete (`redacao-editorial`) nem notícia única já pautada (vá direto à referência de notícia).

**Recebe:** fontes, recorte editorial, atualidade e autorização de publicação

**Entrega:** notícia com fonte, revisão, imagem e estado editorial explícito

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Narrativa** — `../roteador-de-skills/references/interfaces/narrativa.md`. Quando houver progressão de argumento, história, ensino ou oferta.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se houver conteúdo editorial de site a produzir → redacao-editorial** (`propria:redacao-editorial`). Entregue: notícia com fonte, revisão, imagem e estado editorial explícito; decisões, fontes, restrições e pendências preservadas. Localização: `../redacao-editorial/SKILL.md`.
- **Se for necessário obter capa validada e, quando autorizado, associação ao conteúdo conferida → imagens-de-destaque** (`propria:imagens-de-destaque`). Entregue: notícia com fonte, revisão, imagem e estado editorial explícito; decisões, fontes, restrições e pendências preservadas. Localização: `../imagens-de-destaque/SKILL.md`.
- **Se for necessário obter alteração ou consulta conferida no estado real do CMS → site-wordpress** (`propria:site-wordpress`). Entregue: notícia com fonte, revisão, imagem e estado editorial explícito; decisões, fontes, restrições e pendências preservadas. Localização: `../site-wordpress/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir voz, formato, fidelidade às fontes, clareza e destino; rascunho e publicação são estados diferentes.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
