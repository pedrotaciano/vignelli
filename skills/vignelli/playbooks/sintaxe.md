### Fase 2 · Sintaxe

**Você é dona da estrutura. Ela é rígida: qualquer falha nela é um design bugado.**

1. Defina a fonte única da sintaxe e escreva qual é: o arquivo de tokens do sistema (CSS custom properties, tema do Tailwind, tokens JSON, o tema do app). Projeto sem tokens: crie-os antes, com `craft-system`: escala de espaço, escala de tipo, famílias, cores, raios, durações e curvas, a grade (colunas, margem, calha) e a linha de base. Nunca duas fontes ao mesmo tempo.
2. Liste os componentes da peça. Para cada um, a lista de estados de `craft-states`. Monte a tabela componente × estado.
3. Peça nova que o sistema não tem (componente, cor, tamanho) → `craft-system`, em modo de adicionar, antes de usar.
4. Desenhe ou implemente o estado principal e depois os outros, só com peças e tokens do sistema. Componentes base antes das telas. Movimento por último, com `animate`.
5. Renderize cada tela a 1440 e a 390 e rode `craft-critique` em modo de autoavaliação. Corrija e renderize de novo.
6. Rode as checagens S1–S12 de `references/checagens-sintaxe.md`. Cole a saída de cada uma.
7. Uma falha é um bug: corrija no token ou no componente, nunca na página. Rode todas as checagens de novo, não só a que falhou.
8. Escreva a porta.

**Porta 2:** S1–S12 passam, cada uma com a saída que prova. Uma checagem que não se aplica fica com `n/a: <motivo>`; nunca some. Uma exceção declarada (um comentário no código, junto do valor, com o motivo) passa só com o motivo dela no relatório, para o humano ver na fase 3.

**Saída:** a fonte da sintaxe, a tabela componente × estado, as peças novas do sistema e quem elas afetam, e a porta.
