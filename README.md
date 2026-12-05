# noticias-automacao

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Conteúdo editorial**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Runbook ponta a ponta de notícias de um site ou blog: temas do dia em fontes oficiais e RSS, checagem de duplicidade, redação no formato notícia (tamanho do projeto, com "o que isso significa" para o público), imagem de destaque, envio ao CMS com o link exato da fonte, nota de impacto e conferência. Orquestra redação, imagem e site.

**Quando usar.** Use para "publica as notícias de hoje", "busca e posta as novidades", "roda o fluxo de notícias", "faz a leitura diária", "o que saiu de X hoje".

**Quando não usar.** NÃO use para artigo evergreen ou verbete (`redacao-editorial`) nem notícia única já pautada (vá direto à referência de notícia).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Garanta no contexto do projeto as fontes oficiais, o CMS e o tamanho padrão de notícia.
2. Peça a rodada do dia ou de um tema; a skill checa duplicidade antes de escrever.
3. Confira o link exato da fonte e a nota de impacto de cada item.
4. Publique só depois da sua revisão: a skill deixa tudo como rascunho.

## Exemplo

**Pedido ao agente:**

> Roda as notícias de hoje sobre privacidade de dados para o blog de um SaaS B2B no México.

**O que você recebe:**

Lista de 3 pautas vindas de fontes oficiais, com duplicidade checada contra o site; cada notícia com título, texto no tamanho do projeto, bloco 'o que isso significa para você', imagem de destaque, link da fonte primária e nota de impacto 1 a 10; tudo como rascunho para o humano publicar.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  historias-em-andamento.md
  imagem-de-destaque.md
  indice-de-impacto.md
  interface.md
  rodada-automatica.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `publico.principal` | quem compra/usa, em uma frase |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.cms_conector` | nome do conector MCP ou API do CMS, se houver |
| `canais.esp` | ferramenta de e-mail (ex.: Mailchimp, RD Station, Brevo, HubSpot) |
| `operacao.automacao` | ex.: n8n, Make, Zapier |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `noticias.temas` | ver `references/contexto-do-projeto.md` da skill |
| `noticias.fontes` | ver `references/contexto-do-projeto.md` da skill |
| `noticias.radar` | ver `references/contexto-do-projeto.md` da skill |
| `noticias.tamanho_palavras` | ver `references/contexto-do-projeto.md` da skill |
| `noticias.publicacao` | ver `references/contexto-do-projeto.md` da skill |
| `noticias.campo_fontes` | ver `references/contexto-do-projeto.md` da skill |
| `noticias.impacto` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-noticias-automacao
cd skill-noticias-automacao
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `noticias-automacao` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`imagens-de-destaque`](https://github.com/clubmartech/skill-imagens-de-destaque)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`sintese-de-pesquisa`](https://github.com/clubmartech/skill-sintese-de-pesquisa)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
