# Histórias em andamento

**Por quê.** A busca de cada rodada procura novidade, não acompanha história aberta. Checar duplicidade e pular o tema
esconde justamente o desdobramento: uma empresa que anunciou a saída de um executivo e depois o reconduz, um negócio com fechamento
previsto para meses depois, uma regra com data de vigência. A notícia original fica dias com o fato antigo como último capítulo.

**Quais histórias estão abertas.** Notícia dos últimos 30 dias cujo bloco final ("E agora?", "Próximos passos" ou equivalente)
ainda lista algo a confirmar (data de vigência, fechamento de negócio, conclusão de implantação, decisão de conselho ou de
autoridade), mais as que têm data marcada no futuro. Derive a lista do site a cada rodada (REST ou conector do CMS, notícias mais
recentes, ler o bloco final) em vez de manter lista fixa. Exemplos de histórias que costumam ficar abertas: troca de comando de uma
empresa de tecnologia, oferta pública de ações, aquisição com fechamento previsto, atualização de um algoritmo de busca sem data
de início, lançamento de versão de uma plataforma com data anunciada.

**Em cada rodada, antes das novidades:**

1. Para cada história aberta, abra **as fontes primárias citadas na notícia** (sala de imprensa, painel de status, documento
   regulatório, changelog) e procure fato posterior à última nota. Busca por manchete não basta: vale a regra "a pauta sai da fonte aberta".
2. Classifique o que achou:
   - **nada novo** → registre a fonte como `vazio` na rodada;
   - **fato novo que avança a história** → nota de atualização na notícia existente, pela regra de
     `redacao-editorial/references/noticia.md` (parágrafo no topo, `Atualização (DD/MM/AAAA)`, **uma por dia por post**, 60 a 95
     palavras, fonte linkada, o que falta confirmar), e ajuste do bloco final se a pendência foi resolvida;
   - **fato que inverte a história** (renúncia revertida, negócio cancelado, regra suspensa, update adiado) → notícia própria,
     com link para a anterior, e nota curta na anterior apontando a nova.
3. História que se resolveu (negócio fechado, update concluído e lido, regra em vigor sem pendência) sai da lista: registre no
   resumo da rodada.
4. O resumo final da rodada lista as histórias checadas, o estado de cada fonte e as notas ou notícias geradas.

A rodada automática (ver [`rodada-automatica.md`](rodada-automatica.md)) aplica esta regra com travas; a rotina diária e as
rodadas manuais seguem os passos acima.
