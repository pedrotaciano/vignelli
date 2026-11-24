# Checagens de sintaxe

Cada checagem tem o comando ou a medida que a prova e o critério de passar. Falhou uma, a peça tem um bug de design e não sai. Não se aplica: `n/a: <motivo>`, nunca em branco. "Passa" sem a saída colada não conta.

Rode na raiz do projeto. `<peça>` são os arquivos da peça, sem o arquivo de tokens; `<tokens>` é a fonte da sintaxe (fase 2, passo 1). Medidas no navegador são de um script, de uma vez, sobre a página renderizada; nunca a olho.

| id | Regra | Como provar | Passa quando |
|---|---|---|---|
| S1 | Nenhum valor solto: cor, espaçamento, raio, tamanho de tipo, família, peso e entrelinha vêm de token. | O comando S1 abaixo, sobre a `<peça>`. Em React Native e afins, procure também números literais em estilo (`fontSize: 14`, `padding: 12`). | Nenhuma linha, ou só exceções declaradas, cada uma com o motivo no relatório. |
| S2 | Os tokens usados existem na fonte da sintaxe. | O comando S2 abaixo. Tailwind ou tokens JSON: as classes ou chaves usadas contra as definidas no tema. | Saída vazia: nenhum token usado sem definição. |
| S3 | Contraste: texto corrido a 4,5:1 ou mais; texto de 24 px ou mais e símbolo a 3:1 ou mais. | Script na página: para cada texto visível, a cor calculada e a do fundo efetivo, pela razão de luminância relativa da WCAG 2.x. | Nenhum par abaixo do mínimo. |
| S4 | As decisões de estrutura vêm da semântica. | Tabela `decisão (grade, escala, paleta, tipo, movimento) → conceito de semantica.md → referência`. | Nenhuma decisão sem conceito; nenhum conceito sem referência lida. |
| S5 | A grade manda: todo bloco começa e termina numa linha de coluna. | Script a 1440: x e largura de cada bloco de primeiro nível contra margem + k·(coluna + calha) e n·coluna + (n−1)·calha, com a margem e a calha do sistema. | Nenhum desvio acima de 1 px. |
| S6 | Poucas fontes, poucos tamanhos: famílias e tamanhos só os do sistema. | Script: `font-family` e `font-size` calculados de todo texto visível, agrupados. | Famílias contidas nas do sistema. Tamanhos só da escala; peça da marca com no máximo 4. |
| S7 | Ritmo: entrelinha e espaço vertical na linha de base e na escala. | Script: `line-height`, `margin`, `padding` e `gap` calculados. | Entrelinhas múltiplas da linha de base do sistema; espaços só da escala do sistema. |
| S8 | Todos os estados existem: a tabela componente × estado de `craft-states` está cheia, e cada estado foi renderizado. Foco visível em todo controle. | A tabela, com a captura de cada célula. Tab do começo ao fim da página. | Nenhuma célula vazia nem "não renderizado". Todo controle recebe foco visível, na ordem de leitura. |
| S9 | Larguras: a peça vive a 1440 e a 390. | Script nas duas larguras: `document.documentElement.scrollWidth` contra `clientWidth`, e o console. | Sem rolagem lateral e sem erro no console nas duas. |
| S10 | Movimento com regra: durações e curvas de token, e redução de movimento respeitada. Sem movimento: n/a. | As transições e animações da `<peça>`; a página com `prefers-reduced-motion: reduce`; `review-animations`, se instalada. | Nenhuma duração ou curva literal; com movimento reduzido, nada se desloca; nenhum achado bloqueante. |
| S11 | Marca: o tema nomeado é o usado, e as regras da marca valem. | As cores calculadas na página contra a paleta do tema; a voz e as regras de texto do `DESIGN.md`; o texto visível de cada estado da tela. | Só cores da paleta; as regras de voz do `DESIGN.md` seguidas; nenhum texto repetido na mesma tela, nem frase, nem nome, nem rótulo: o que o título já diz não volta no cartão, e cada texto diz algo que o resto da tela não diz. Rótulo de ação ou de navegação que se repete em cada item de uma lista ("Abrir", "Editar") não conta: a regra é sobre informação repetida. |
| S12 | O sistema é um só: peça nova entrou no sistema antes de ser usada. | A lista de peças novas, cada uma com o arquivo do sistema onde entrou (`craft-system`); o diff. | Nenhum token definido dentro de página e nenhuma cópia parecida de um componente que já existe. |

## Comandos

S1, os valores soltos (cor em hex, `rgb`/`hsl`/`oklch`, medidas em `px`/`rem`/`em`, valores arbitrários do Tailwind):

```bash
rg -n --pcre2 '#[0-9a-fA-F]{3,8}\b|\b(rgb|hsl|oklch)a?\(|(?<![\w-])\d*\.?\d+(px|rem|em)\b|\[[^\]]*\d(px|rem)\]' <peça>
```

S2, os tokens usados que a fonte da sintaxe não define:

```bash
comm -23 \
  <(rg -oN --no-filename 'var\(--[\w-]+' <peça> | sed 's/var(//' | sort -u) \
  <(rg -oN --no-filename --pcre2 -- '--[\w-]+(?=\s*:)' <tokens> | sort -u)
```
