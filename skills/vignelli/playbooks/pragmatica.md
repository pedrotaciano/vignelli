### Fase 3 · Pragmática

**Você é dona do teste; o veredito é de um humano. Quem diz se funciona é ele.**

1. Ponha a peça onde o humano consegue abrir: o link da prévia, o arquivo HTML, o quadro na ferramenta de design. Diga como abrir em uma linha.
2. Escreva o roteiro de teste, de 3 a 6 passos, cada um com uma tarefa real de quem usa e "Deve ver:" com o resultado esperado. Inclua:
   - a tarefa principal da peça, do começo ao fim;
   - um estado difícil forçado (vazio, erro, conteúdo longo);
   - a tela estreita (390);
   - só teclado (Tab, Enter, Esc) e com movimento reduzido ligado, quando a peça tiver interação ou movimento.
3. Faça o review dos **10 detalhes** (o micro espelha o macro) na entrega de um design novo (tela, peça ou fluxo desenhado pela primeira vez, ou redesenhado), sobre a peça renderizada e a tela que ela toca, e ponha a seção "10 detalhes" na entrega (no artefato HTML, um bloco por detalhe). Numa iteração sobre a mesma peça, um ajuste pedido depois do outro, pule este passo e tire a linha "10 detalhes" do bloco:
   - dez melhorias concretas, nem mais nem menos (peça pequena: olhe também a tela vizinha), em ordem do maior ganho para quem usa ao menor esforço, cada uma com o ganho (alto, médio, baixo) e o esforço (P, M, G);
   - cada uma com: o problema em uma frase e onde está (arquivo, função, seletor ou componente); a referência, que é um bloco do Are.na lido nesta sessão, com `https://www.are.na/block/<id>`, ou uma referência de produto, marcada como tal (nunca como se viesse do Are.na); o antes e o depois desenhados lado a lado com os tokens do sistema, nas medidas reais; e o trecho exato do que muda (o valor, o seletor, a linha de código ou o token);
   - olhe de perto: espaço e alinhamento, estados (vazio, carregando, erro, conteúdo longo), palavras, hover e foco, noite, tela estreita, ícones e anexos, movimento;
   - o que já está feito, ou já está em outra branch, sai da lista e é dito; entra outro no lugar;
   - o detalhe que muda token, componente compartilhado ou decisão do `DESIGN.md` › Registro de decisões vai marcado para o humano decidir (e, aceito, passa por `craft-system`);
   - os dez são proposta: implemente só os que o pedido inclui e diga quais;
   - sem o Are.na, diga que ele não foi consultado e use só referências de produto.
4. Liste o que o humano precisa decidir: a variante, a dúvida aberta do `DESIGN.md`, a exceção declarada na sintaxe, os detalhes marcados para ele.
5. Liste o que você não verificou (sem captura, sem leitor de tela, sem dados reais).
6. Termine a resposta com o bloco abaixo e pare. Não escreva "funciona", "pronto" nem "aprovado".
7. Com a resposta do humano: registre o veredito e o porquê no `DESIGN.md` › Registro de decisões (data, decisão, por quê). "Não funciona" volta à fase de onde o problema vem: sentido → fase 1; estrutura → fase 2. "Funciona" fecha a peça.

**Porta 3:** a seção "10 detalhes" está na entrega quando ela é de um design novo, com os dez completos (referência, antes e depois, trecho); o bloco de revisão foi enviado; e o veredito é do humano. Sem veredito, a peça está "esperando revisão", não pronta.

**Bloco de revisão** (o fim da resposta):

```
Para você revisar: <peça> — <onde abrir>
10 detalhes: <onde está a seção> · implementados: <quais, ou nenhum>
Teste:
1. <tarefa> · Deve ver: <resultado>
2. …
Decida: <variante / dúvida / exceção>
Não verifiquei: <o que ficou de fora>
Só você diz se funciona. Funciona? Se não, o que falhou?
```
