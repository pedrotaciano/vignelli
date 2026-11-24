---
name: vignelli
description: "Processo de design pelo The Vignelli Canon: semântica (pesquisa de referências em camadas de significado, no Are.na quando disponível), sintaxe (o sistema de design aplicado sem exceção; qualquer violação é bug) e pragmática (a palavra final é de um humano). Use para desenhar, redesenhar ou revisar uma tela, peça, componente ou fluxo, para /vignelli, ou quando pedirem o processo do Vignelli."
---

# Vignelli

Três fases, nesta ordem, cada uma com uma porta. A fase seguinte só começa quando a porta da anterior passa. Os roteiros ficam em `playbooks/<fase>.md`, os princípios em `principios/<nome>.md` e as checagens de sintaxe em `references/checagens-sintaxe.md`, todos a partir desta pasta.

## Inegociáveis

- **Primeira mensagem.** Diga o objetivo em uma frase, a peça (o que é, para quem, a próxima ação dela) e a fonte da sintaxe (o arquivo de tokens do sistema). Depois siga.
- **Cada fase.** Ao entrar nela, copie os passos de `playbooks/<fase>.md` para a lista de tarefas, sem mudar. Ao sair, escreva a porta: cada critério com "passa" ou "falha" e a evidência.
- **Porta que falha não abre.** Volte ao passo que falhou. Nunca pule uma fase nem a reordene.
- **Sintaxe é lei.** Qualquer checagem S1–S12 que falha é um bug de design e bloqueia a entrega. Corrija no token ou no componente, nunca na página, e rode todas de novo.
- **Ninguém diz "funciona" além do humano.** Não escreva "pronto", "aprovado" nem "funciona". A entrega termina pedindo a revisão dele, com o que testar (`playbooks/pragmatica.md`).
- **Os 10 detalhes, no design novo.** A entrega de um design novo (tela, peça ou fluxo desenhado pela primeira vez, ou redesenhado) traz a seção "10 detalhes" antes do bloco de revisão (`playbooks/pragmatica.md`, passo 3): dez melhorias concretas, do maior ganho ao menor esforço, cada uma com a referência (bloco do Are.na lido, ou produto marcado como tal), o antes e o depois desenhados com os tokens do sistema e o trecho exato do que muda. Nas iterações sobre a mesma peça, um pedido de ajuste depois do outro, a seção e a linha dela no bloco saem.
- **Nenhum texto repetido na tela.** O que o título diz não volta no cartão; cada texto diz algo que o resto da tela não diz. Rótulo de ação ou de navegação repetido em cada item de uma lista ("Abrir", "Editar") não conta. É parte da S11, e vale em todo estado da tela.
- **Princípios citados.** Na resposta, nomeie cada princípio que mudou uma decisão e qual decisão. Só cite princípio cujo arquivo você leu nesta sessão. Se o projeto tem princípios de decisão próprios (Recursos do projeto), faça o mesmo com eles.
- **Uma bifurcação que renderizar resolve** → renderize as variantes (`craft-explore`) em vez de perguntar.
- **Rotas.** Quando a skill está instalada, abra-a em vez de repetir o que ela diz; sem ela, faça o passo aqui mesmo. Estados de um componente → `craft-states`. Variações → `craft-explore`. Token ou componente novo → `craft-system`. Crítica de uma tela renderizada → `craft-critique`. Projeto sem `DESIGN.md` → `craft-setup`. Sincronizar código e ferramenta de design → `craft-sync`. Movimento novo → `animate`; revisar movimento → `review-animations`; travando → `animation-performance`; nome de um efeito → `animation-vocabulary`; vários elementos em sequência → `choreograph`; arrastar e deslizar → `gestures`; polimento de interação → `emil-design-eng`; dúvida de qual skill do Emil → `ask-emil`. As `craft-*` são de `diego3g/craft`; as de movimento, de `emilkowalski/skills`.

## Quando usar

- Desenhar ou redesenhar tela, página, peça, componente ou fluxo.
- Revisar uma interface contra a estrutura (só a fase 2, com as checagens, e depois a 3).

## Quando não usar

- Uma mudança exata que a pessoa já descreveu (um valor, um rótulo): faça.
- Texto sem interface, estratégia ou pedagogia.

## Princípios

Leia o arquivo inteiro do princípio que for aplicar. Cada linha diz quando ele vale.

**Semântica**

- **Semântica antes da forma** (`semantica-antes-da-forma`). Sempre, antes do primeiro traço. Entenda o que a peça significa antes de decidir como ela é.
- **Camadas de significado** (`camadas-de-significado`). Na pesquisa. Leia cada referência em três camadas: o que é, o que evoca, o que a marca diz com ela.
- **Apropriado ao problema** (`apropriado-ao-problema`). Ao escolher direção ou estilo. A solução nasce do problema, não de um estilo trazido de fora.
- **Ambiguidade que enriquece** (`ambiguidade-que-enriquece`). Ao buscar a ideia. Uma segunda leitura enriquece a peça; uma função confusa a estraga.
- **Atemporal** (`atemporal`). Ao escolher entre o que está na moda e o que dura. Prefira o que dura.

**Sintaxe**

- **Disciplina** (`disciplina`). Do primeiro ao último detalhe. A mesma regra em toda parte; uma exceção é um bug.
- **O design é um** (`o-design-e-um`). Ao passar de uma escala a outra. A gramática do componente é a da tela e a do produto.
- **A grade manda** (`a-grade-manda`). Ao posicionar qualquer coisa. Tudo começa e termina numa linha da grade.
- **Poucas fontes, poucos tamanhos** (`poucas-fontes-poucos-tamanhos`). Ao escolher tipo. Poucas famílias, uma escala, nenhum tamanho fora dela.
- **O branco é estrutura** (`o-branco-e-estrutura`). Ao espaçar. O espaço vazio vem da mesma escala que o resto.
- **Codifique a regra** (`codifique-a-regra`). Ao perceber uma correção repetida. A regra vira token, lint ou checagem, não mais texto.

**Pragmática**

- **Explore o espaço** (`explore-o-espaco`). Direção aberta, sem precedente no sistema. Duas ou três variantes lado a lado antes de escolher.
- **Prove no artefato** (`prove-no-artefato`). Antes de entregar. A evidência é a peça renderizada e a saída da checagem, não a sua descrição dela.
- **O humano decide** (`o-humano-decide`). No fim de toda entrega. Siga sem perguntar no que é reversível; o veredito de que funciona é dele.

## Fases e portas

| Fase | Roteiro | Porta |
|---|---|---|
| 1 · Semântica | `playbooks/semantica.md` | Camadas preenchidas, cada conceito com uma referência lida, uma ideia que muda o desenho |
| 2 · Sintaxe | `playbooks/sintaxe.md` | S1–S12 de `references/checagens-sintaxe.md` passam, com a saída de cada uma |
| 3 · Pragmática | `playbooks/pragmatica.md` | A seção "10 detalhes" está na entrega de um design novo, com os dez completos; o pedido de revisão foi feito; o veredito é do humano |

Uma falha que o humano encontra na fase 3 volta à fase de onde ela vem: sentido errado → 1; estrutura errada → 2.

## Recursos do projeto

- **Sistema:** o `DESIGN.md` do projeto (público, clima, voz, marca, registro de decisões) e o arquivo de tokens (CSS custom properties, tema do Tailwind, tokens JSON, o tema do app). Sem `DESIGN.md` → `craft-setup`, ou escreva um curto antes da fase 1. Marca com vários temas: o `DESIGN.md` diz como escolher.
- **Referências:** o Are.na, pelas ferramentas do MCP dele (`search`, `getChannelContents`, `getBlock`), só para ler; nunca apague nem mude nada lá. Se o projeto mantém um índice de canais, comece por ele. Sem o Are.na, as referências são páginas, produtos e imagens abertas de verdade nesta sessão, e a entrega declara que o Are.na não foi consultado.
- **Princípios de decisão:** se o projeto tem os seus (um `wisdom.md`, uma seção do `AGENTS.md` ou do `DESIGN.md`), leia-os na fase 1 e aplique-os às ideias. Sem eles, o critério que os pede fica `n/a`.
- **Checagens:** rodam com `rg` sobre os arquivos da peça e com scripts no navegador sobre a página renderizada (`references/checagens-sintaxe.md`). Sem navegador, diga quais não rodaram e faça as manuais equivalentes; não marque "passa" sem rodar.

## Autonomia

Siga sem perguntar no que é reversível: pesquisar, ler, desenhar variantes, corrigir uma violação. Pare só para o que é do humano: escolher entre variantes, aprovar a direção quando ele pediu para escolher, e o veredito final.

## A resposta

Frases curtas e declarativas. Comece pelo que muda para quem pediu. Cada afirmação leva a evidência ou um rótulo: medido, inferido ou estimado. Nunca passe ao humano uma checagem que você mesma poderia rodar. Termine com o bloco de revisão de `playbooks/pragmatica.md`.

Fontes: `references/fontes.md`.
