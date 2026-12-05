---
name: noticias-automacao
description: >-
  Runbook ponta a ponta de notícias de um site ou blog: temas do dia em fontes oficiais e RSS, checagem de duplicidade, redação no formato notícia (tamanho do projeto, com "o que isso significa" para o público), imagem de destaque, envio ao CMS com o link exato da fonte, nota de impacto e conferência. Orquestra redação, imagem e site. Use para "publica as notícias de hoje", "busca e posta as novidades", "roda o fluxo de notícias", "faz a leitura diária", "o que saiu de X hoje". NÃO use para artigo evergreen ou verbete (`redacao-editorial`) nem notícia única já pautada (vá direto à referência de notícia).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.nome`, `marca.tom_de_voz`,
`mercado.idioma`, `mercado.segmento`, `publico.principal`, `canais.cms`, `canais.cms_conector`, `canais.esp`,
`operacao.automacao`, `operacao.aprovacao`, `operacao.regras_do_projeto`, `noticias.temas`, `noticias.fontes`,
`noticias.radar`, `noticias.tamanho_palavras`, `noticias.publicacao`, `noticias.campo_fontes`, `noticias.impacto`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Fluxo de notícias — pesquisar, redigir, ilustrar, publicar, conferir

É um runbook: siga a ordem. Cada etapa chama uma skill; leia-a no passo em que entra.

| Passo | Skill |
| --- | --- |
| Texto | [`redacao-editorial`](../redacao-editorial/SKILL.md) → referência de notícia |
| Imagem | [`imagens-de-destaque`](../imagens-de-destaque/SKILL.md) |
| Publicação | [`site-wordpress`](../site-wordpress/SKILL.md) (ou a skill do seu CMS) |

## 1. Consultar temas

- Pesquise as novidades de ontem e hoje nas fontes oficiais do setor (`noticias.fontes`, `noticias.temas`) e no
  pipeline de RSS do projeto, se houver. Feed oficial que responde 403 é fonte `falhou`, não "sem novidade": registre
  o impedimento, use a busca web do runtime ou a lista local de pauta (vias por plataforma, em ordem, em
  [`leitura-por-plataforma`](../sintese-de-pesquisa/references/leitura-por-plataforma.md)) e tente o feed de novo na rodada
  seguinte. Dê a cada fonte um estado na rodada (`ok`, `vazio`, `parcial`, `falhou`); só `vazio` autoriza escrever "nada
  de novo em X" ([`estado-da-fonte`](../sintese-de-pesquisa/references/estado-da-fonte.md)).
- **Painéis de status e feeds de incidente** das plataformas de que o seu público depende (buscador, rede social, gateway
  de pagamento, nuvem) entram na rodada: incidente novo ou atualizado desde a rodada anterior é pauta, com o painel como
  fonte primária e nota de impacto pela [régua](references/indice-de-impacto.md). Update já noticiado vira nota de atualização.
- **A pauta sai da fonte aberta, nunca do trecho.** Manchete, resumo do feed ou da busca indicam o tema; antes de redigir,
  abra a fonte primária e leia o corpo ([trecho não é corpo](../sintese-de-pesquisa/references/estado-da-fonte.md#trecho-não-é-corpo)).
- **Checar duplicidade antes de escrever**: busque no site pelo termo técnico, pela tradução e por um sinônimo (inclusive nos
  rascunhos); consulte o índice local de notícias, se houver. Já existe → pule o tema.
- **Histórias em andamento antes das novidades.** A cada rodada, reabra as fontes primárias das histórias já cobertas e ainda
  abertas; fato novo vira nota de atualização na notícia existente, ou notícia própria se inverter a história. Duplicidade não
  é motivo para pular desdobramento. Método em [`references/historias-em-andamento.md`](references/historias-em-andamento.md).

## 2. Redigir localmente

- Frontmatter e formato da referência de notícia; **tamanho em palavras de texto puro** conforme `noticias.tamanho_palavras`
  (padrão 600–800); voz institucional da marca (`marca.tom_de_voz`); sem emoji, salvo se a marca usar.
- Seção **"O que isso significa para…"** (para o mercado, para quem opera, para o paciente, para o lojista: o leitor de
  `publico.principal`). É o que separa a notícia de um repost.
- **Referência com link exato** da matéria original, nunca a home do veículo, gravada no campo de fontes do tipo de conteúdo
  (`noticias.campo_fontes`) e **nunca em bloco no corpo do texto**, quando o tema monta o bloco de referências a partir do campo.
  Canal oficial bloqueado: link de veículo relevante que reporte o mesmo fato é preferível a um 404.
- A notícia passa no [critério anti-slop](../redacao-editorial/references/criterio-anti-slop.md) §3: tem dono, traz algo próprio
  (o que o fato muda para quem lê, não o resumo da fonte) e entrega mais do que pede de quem lê. Fato que não muda nada para o
  leitor fica só nas redes ou não sai; volume diário não é motivo para publicar.
- Não invente número, data ou citação. Fato com `fonte única` ou `evidência fraca` não vira manchete nem número destacado sem
  aviso no texto.

## 3. Imagem de destaque

Uma por notícia, na dimensão padrão do site, sem texto visível, metáfora concreta do fato, nunca ilustração genérica do tema.
Regras e template de prompt na skill de imagem e em [`references/imagem-de-destaque.md`](references/imagem-de-destaque.md).

## 4. Subir

- **Texto**: criar no tipo de conteúdo de notícia do CMS (`canais.cms`, pelo conector em `canais.cms_conector` ou pela API) com
  os campos de categoria e fontes; `dry_run` primeiro quando houver; `draft`, a menos que o usuário tenha pedido publicação
  direta nesta conversa ou que o projeto tenha registrado a rotina diária com publicação direta (`noticias.publicacao`, abaixo);
  depois injetar palavra-chave e meta description.
- **Imagem**: importar pelo CLI ou API do CMS com associação de destaque numa chamada; fallback pelo conector só com URL pública.
- Lote: dry-run → 1 → 5 → todas, com log.
- **Índice de impacto** (se `noticias.impacto` estiver ativo): toda notícia publicada recebe nota de 1 a 10, o motivo e os
  posts afetados. Nota alta põe alerta de atualização nesses posts; nota muito alta também insere a caixa "Atualização"
  automaticamente. Escala, ajustes, campos e fluxo em [`references/indice-de-impacto.md`](references/indice-de-impacto.md).

## 5. Finalizar

Liste por notícia: título, URL, status, ID da imagem, link da fonte, a nota de impacto e os posts que receberam alerta ou caixa.
**Releia o post publicado**: imagem, data e fontes persistiram? Resposta "sucesso" da API não prova gravação. Relate o que
falhou ou foi pulado, com o estado de cada fonte da rodada.

## Rotina diária de radar editorial (opcional)

Gatilho: "faz a leitura diária", "lê o radar", "roda a rotina de notícias". Entrada (`noticias.radar`): o boletim, a caixa
de e-mail com marcador próprio, a lista de pautas ou o painel de feeds que a operação alimenta. O marcador de não lido
significa "ainda não processado": um filtro que arquiva sem marcar como lido preserva a fila. Os passos acima continuam valendo;
a rotina acrescenta:

1. **Ler** todas as edições não processadas do radar e fazer a triagem: site, só redes ou descartar, com duplicidade checada.
2. **Criar todos os conteúdos propostos** que passarem na triagem (notícia e, quando o radar pedir, verbete ou artigo), com o
   validador e o agente revisor aplicados. Nova versão de software ou modelo leva o bloco "O que mudou em relação a…" com gráfico
   comparativo e print oficial do benchmark (`redacao-editorial/references/noticia.md`).
3. **Capa** de cada peça e **mídia interna**: um visual por notícia escolhido pela matriz de `redacao-editorial/references/midia-interna.md`,
   e o teto do formato para verbete e artigo.
4. **Publicar**: só se o projeto registrou publicação direta para a rotina (`noticias.publicacao` = direta, com quem autorizou
   em `operacao.aprovacao`). Nesse caso, publique sem pedir confirmação peça a peça, releia cada post no ar e limpe o cache.
   Sem esse registro, tudo fica em rascunho e a lista vai para a revisão humana.
5. **Marcar como processadas** as edições concluídas, inclusive as que só tiveram pautas descartadas ou "só redes".
6. **Enviar os links** ao responsável **no chat** (mensagem final da sessão, não por e-mail) ao fim da rodada: título e URL de
   cada peça, mais as pautas que ficaram de fora e o motivo.

**Dúvida → pergunte antes de publicar aquela peça** e siga com as outras. É dúvida: fonte primária bloqueada sem alternativa,
CONFERIR do validador que não se resolve com a fonte aberta, possível duplicidade parcial, pauta que pode ser site ou só redes,
tema sensível (saúde, política, jurídico com acusação, escândalo ou vida pessoal de personalidade) ou qualquer apontamento do
revisor que mude o fato. Sem resposta, a peça fica em rascunho e a edição continua não processada.

**Tema polêmico se confirma, não se evita.** A pergunta é sobre o ângulo, não sobre cobrir ou não: leve a peça pronta com os
fatos públicos confirmados, os trechos atribuídos à imprensa ou com "supostamente" e a foto da personalidade, se houver.
Regras de redação e de foto em `redacao-editorial/references/noticia.md` ("Temas delicados e personalidades") e
`midia-interna.md` §4.1. Briefing de redator não proíbe o assunto central do fato. Observe a lei de imprensa, difamação e
privacidade do país do projeto (`mercado.paises`).

## Rodada automática (opcional)

Quando o projeto tem agendador (`operacao.automacao`: cron, n8n, servidor próprio), a rodada pode rodar sozinha, em fases
separadas, com travas. Modelo e limites em [`references/rodada-automatica.md`](references/rodada-automatica.md).

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| campos do contexto, fontes, campos do CMS e comportamento sem cada campo | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |
| estado de cada fonte na rodada (`ok`, `vazio`, `parcial`, `falhou`) e etiquetas `fonte única` e `evidência fraca` | [`estado-da-fonte`](../sintese-de-pesquisa/references/estado-da-fonte.md) |
| nota de impacto (1 a 10), posts afetados, alerta e atualização automática | [`references/indice-de-impacto.md`](references/indice-de-impacto.md) |
| histórias abertas, nota de atualização e notícia que inverte a história | [`references/historias-em-andamento.md`](references/historias-em-andamento.md) |
| imagem de destaque da notícia: template de prompt e regras | [`references/imagem-de-destaque.md`](references/imagem-de-destaque.md) |
| rodada agendada, fases, travas e resumo por e-mail | [`references/rodada-automatica.md`](references/rodada-automatica.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Escrever a notícia (formato, tamanho, tom) | [`redacao-editorial`](../redacao-editorial/SKILL.md), referência de notícia |
| Gerar e associar a imagem de destaque | [`imagens-de-destaque`](../imagens-de-destaque/SKILL.md) |
| Criar, publicar e conferir no CMS | [`site-wordpress`](../site-wordpress/SKILL.md) |
| Palavra-chave, meta description e `llms.txt` se a notícia virar pilar | [`seo-e-geo`](../seo-e-geo/SKILL.md) |
| Checagem automática e fidelidade dos números à fonte | `redacao-editorial/scripts/validar_conteudo.py` (obrigatório antes de subir) |
| Auditar o texto antes de publicar | agente revisor editorial, se instalado |

## Guard-rails

Pesquisar, redigir e gerar imagem: livre. Criar ou publicar no CMS: pergunte uma vez antes, pedido a pedido; texto de IA passa
por revisão humana antes de `publish`. **Exceção:** a rotina diária com publicação direta registrada pelo projeto
(`noticias.publicacao`, com autorizador em `operacao.aprovacao`), que exige validador e revisor, pergunta quando houver dúvida
e envio dos links no fim para a revisão humana. Fora dessa rotina, agendamento automático só coleta e rascunha.
