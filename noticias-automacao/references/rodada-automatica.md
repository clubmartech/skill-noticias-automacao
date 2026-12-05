# Rodada automática de notícias (modelo)

Para quem tem agendador (`operacao.automacao`: cron em servidor próprio, n8n, Make) e quer que a rodada rode sozinha. O modelo
abaixo é de um desenho que funcionou em produção; adapte ao seu ambiente. Nada nele publica sem as travas.

## Cadência

Defina a cadência pelo volume de fontes e pela capacidade de revisão: de hora em hora, em horários fixos do dia ou uma vez por dia.
Rodada sem teto diário só se o critério de relevância for rígido (por exemplo, nota de relevância mínima 7 de 10 pelo critério da
política de publicação do projeto); o que vier com nota menor fica em rascunho. Histórias em andamento podem ser checadas em
cadência própria, mais lenta (de 3 em 3 horas, por exemplo).

## Fase 1: pesquisa e redação (agente)

- O agente faz a busca nas fontes (`noticias.fontes`), a triagem, a checagem de duplicidade (inclusive rascunhos), a redação, o
  validador (`redacao-editorial/scripts/validar_conteudo.py`) e a revisão; cria **rascunhos** no CMS e grava um manifesto da rodada
  (JSON) com, por pauta, a relevância e o motivo da nota. Limite por rodada opcional, para teste manual.
- Instruções do agente ficam num arquivo próprio da pasta de trabalho da rodada; o agente usa uma credencial própria do CMS, de
  escopo mínimo, guardada fora do repositório.

## Fase 2: finalização (script determinístico)

- Gera a capa, sobe a imagem, confere largura, altura e tamanhos, publica **só** o que veio marcado `publicar` com nota suficiente
  e com capa, relê status, destaque, campo de fontes e resposta 200 da URL, e grava o resultado num arquivo de fila (JSONL).

## Histórias em andamento na rodada automática

A fase 1 checa até N histórias abertas e só **propõe** notas no manifesto; o script da fase 2 aplica com as travas: 60 a 95 palavras,
uma nota por dia por post, fonte primária linkada e fora de 404/410, no máximo 4 por rodada; acrescenta a fonte ao campo de fontes,
guarda o corpo anterior para desfazer e grava o estado das histórias para a rodada seguinte. Quando a nota resolve, adia ou muda uma
pendência, a fase 1 manda também o bloco "E agora?" reescrito (1 ou 2 parágrafos, 25 a 130 palavras) e o script troca só os parágrafos
sob esse título; se o bloco tiver outro formato (lista, imagem) ou o texto não passar, a nota entra e o "E agora?" proposto vai no
resumo para ajuste à mão. Proposta recusada vira rascunho com o texto.

## Fontes monitoradas

Um vigia separado lê, em cadência fixa, changelogs e blogs oficiais (feed pelo link novo; página pelas linhas novas; a primeira
leitura só grava a base), grava as novidades num arquivo e a rodada seguinte as recebe no prompt; concluída, arquiva. Fonte que falha
4 vezes seguidas entra como problema no resumo. **Sem contornar bloqueio de robô:** leia pela via oficial alternativa (changelog da
API, versão em texto da página, feed). Para acrescentar fonte: edite o JSON de fontes e rode a sincronização; o vigia tem modo de teste
que mostra a leitura sem gravar.

## Resumo de conferência por e-mail

E-mail só nos resumos de conferência, em horários fixos: publicadas e notas de atualização, rascunhos, oportunidades sem repetição,
falhas. Modelo de e-mail com o período; arquive o lote. Um modo de teste mostra o e-mail sem enviar.

## Disjuntor

Três rodadas seguidas com falha criam um arquivo `PAUSADO` e a rodada para até alguém limpar. Depois de mudar skills usadas pela
rodada (redação, imagem, site, síntese), sincronize a cópia que o servidor usa.
