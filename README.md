# Vignelli

Uma skill de design para agentes (Claude Code, Codex, Cursor, omp e outros), baseada no *The Vignelli Canon*. Toda tela, peça, componente ou fluxo passa por três fases, e cada uma tem uma porta:

1. **Semântica:** o que a peça significa. Pesquisa de referências em três camadas (o que é, o que evoca, o que a marca diz), no Are.na quando ele está conectado.
2. **Sintaxe:** o sistema de design aplicado sem exceção. Doze checagens (S1–S12: valores soltos, tokens, contraste, grade, tipo, ritmo, estados, larguras, movimento, marca, sistema único), e qualquer falha é um bug.
3. **Pragmática:** o teste é do agente, mas o veredito é seu. A entrega vem com um roteiro de teste e "10 detalhes" para melhorar.

## Instalar

```bash
npx skills add orbi-edu/vignelli
```

O repositório da `orbi-edu` é interno: o git precisa estar logado numa conta da org (`gh auth login`). Fora da Orbi, a cópia pública é `pedrotaciano/vignelli`.

Ou copie `skills/vignelli/` para a pasta de skills do seu agente (`~/.claude/skills/`, `~/.agents/skills/`).

Para usar, chame `/vignelli` ou peça algo como "desenha a tela de login pelo processo do Vignelli".

## Melhor com

- [`diego3g/craft`](https://github.com/diego3g/craft): a skill delega a ele os estados, as variações, o sistema de design e a crítica (`npx skills add diego3g/craft`).
- [`emilkowalski/skills`](https://github.com/emilkowalski/skills): movimento e polimento de interação (`npx skills add emilkowalski/skills`).
- O MCP do [Are.na](https://www.are.na), para as referências da fase 1. Sem ele, o agente usa referências de produtos e páginas e avisa na entrega.

No projeto, a skill lê o `DESIGN.md` (o brief: público, clima, voz, marca) e o arquivo de tokens. Se o projeto não tem `DESIGN.md`, o `craft-setup` escreve um.

## Fontes

Massimo Vignelli, *The Vignelli Canon* (Lars Müller, 2010): os conceitos estão parafraseados, sem texto copiado. A estrutura (inegociáveis, um princípio por arquivo, roteiros por fase) vem do [pstack](https://github.com/cursor/plugins/tree/0b46ec399d55f2829e88822998f53b84944837d3/pstack), de Lauren Tan (MIT). Os detalhes estão em `skills/vignelli/references/fontes.md`.

## Licença

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), Orbi. Pode usar, adaptar e redistribuir, desde que dê o crédito.
