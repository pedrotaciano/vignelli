# Fontes

## The Vignelli Canon

Massimo Vignelli, *The Vignelli Canon* (Lars Müller Publishers, 2010; a versão em PDF circulou antes, pela Vignelli Associates). Nenhum trecho do livro está copiado aqui; o que segue é paráfrase do que a skill usa.

- **Semântica, sintaxe, pragmática.** O livro abre os "intangíveis" por essas três: entender o sentido do que se desenha (pesquisa do tema, da história e do contexto), organizar as partes por uma gramática consistente (grade, tipos, relações entre os elementos) e garantir que a peça seja entendida por quem a recebe; se não é entendida, falhou. São as três fases desta skill.
- **Disciplina.** Consistência e coerência do começo ao fim, em cada detalhe, como atitude, não como regra imposta de fora. Princípio `disciplina`.
- **Adequação.** Cada problema pede a sua solução, e não um estilo repetido. Princípio `apropriado-ao-problema`.
- **Ambiguidade.** Mais de uma leitura como riqueza do sentido, nunca como confusão da função. Princípio `ambiguidade-que-enriquece`.
- **O design é um.** O mesmo método em todas as escalas. Princípio `o-design-e-um`.
- **Atemporalidade.** Durar além da moda. Princípio `atemporal`.
- Dos "tangíveis": a grade como estrutura, poucos tipos e poucos tamanhos, o branco como parte ativa da página. Princípios `a-grade-manda`, `poucas-fontes-poucos-tamanhos`, `o-branco-e-estrutura`.

## pstack

Lauren Tan (poteto), [cursor/plugins › pstack](https://github.com/cursor/plugins/tree/0b46ec399d55f2829e88822998f53b84944837d3/pstack), commit `0b46ec399d55f2829e88822998f53b84944837d3` (19/11/2026). Licença MIT, Copyright (c) 2026 Lauren Tan.

Desta skill, vem do pstack a **estrutura**, não o texto:

- uma skill de entrada (`poteto-mode`) com inegociáveis em forma de gatilho → ação, um índice de princípios em uma linha cada (quando vale + a regra) e a lista de roteiros;
- um princípio por arquivo, curto, com uma regra só, aberto inteiro só quando for aplicado; a resposta nomeia o princípio que mudou a decisão;
- roteiros (`playbooks/`) cujos passos são copiados sem mudança para a lista de tarefas, cada um com a frase de dono no topo ("You own…") e a saída no fim ("Reply");
- a resposta com evidência ou rótulo (medido, inferido, estimado) e sem passar ao humano uma checagem que a agente pode rodar;
- do roteiro de escrever skill: só fica o texto que muda uma decisão; mande fazer e explique só quando a regra confunde sem explicação; delegue a outra skill pelo nome em vez de repetir.

Três princípios são adaptações declaradas: `explore-o-espaco` (*exhaust the design space*), `prove-no-artefato` (*prove it works*), `codifique-a-regra` (*encode lessons in structure*). `o-humano-decide` junta a pragmática do Canon com *never block on the human*: não parar no reversível, e o veredito final sempre do humano.

## Skills citadas

Citadas pelo nome e não copiadas; a skill funciona sem elas, e fica melhor com elas instaladas.

- [`diego3g/craft`](https://github.com/diego3g/craft): `craft`, `craft-setup`, `craft-states`, `craft-explore`, `craft-system`, `craft-critique`, `craft-sync`.
- [`emilkowalski/skills`](https://github.com/emilkowalski/skills): `emil-design-eng`, `ask-emil`, `animate`, `animation-vocabulary`, `animation-performance`, `choreograph`, `gestures`, `review-animations`.

Texto da skill: Orbi, CC-BY-4.0.
