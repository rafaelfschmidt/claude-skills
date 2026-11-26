# ux-review

Uma skill para o Claude que revisa a experiência do usuário de uma plataforma web, com base na literatura de UX.

Com IA dá para construir um sistema inteiro em poucos dias, e ele funciona. O que quase nunca acontece é alguém olhar para ele como o usuário vai olhar. Quem desenvolve conhece cada botão e não percebe o que confunde quem chega de fora: a mesma coisa com nomes diferentes em cada tela, uma ação errada sem volta, um texto cinza que mal dá para ler, um cabeçalho que ocupa metade do celular. Esta skill obriga o Claude a fazer essa revisão com método.

## Como funciona

1. **Para quem é:** quem usa, qual é a tarefa principal e em que aparelho.
2. **Telas de verdade:** captura as telas principais no computador e no celular, incluindo estados vazios e de erro, sem alterar dados.
3. **Checklist da literatura:**
   - as **10 heurísticas de Nielsen** (estado do sistema, controle e liberdade, consistência, prevenção de erros, mensagens de erro…);
   - **acessibilidade (WCAG 2.2 AA):** contraste, tamanho de texto, foco do teclado, alvos de toque;
   - **leis de Hick e de Fitts**, hierarquia visual, estados vazios, contexto preservado e uso no celular.
4. **Relatório em ordem de impacto:** o que já está bom, alto impacto, médio impacto e polimento. Cada item traz o exemplo real da tela, a regra que ele fere e a correção sugerida.
5. **Implementação (opcional):** um pull request por grupo de mudanças, conferindo as telas antes e depois.

Princípios:

- **Só entra no relatório o que tem exemplo real.** Oito achados bons valem mais que trinta genéricos.
- **Não altera dados reais** para testar.
- **Foca na tarefa principal** de quem usa, não em gosto pessoal.

## Como instalar

**No Claude (site claude.ai ou app), o jeito mais simples:**

1. Baixe o arquivo [ux-review.zip](https://github.com/rafaelfschmidt/claude-skills/raw/main/downloads/ux-review.zip).
2. No Claude, abra *Configurações › Skills* e envie o arquivo.
3. Num chat novo, mande capturas de tela da sua plataforma e peça: "faça uma revisão de UX da minha plataforma".

**No Claude Code (para quem programa):** a skill precisa estar na pasta de skills do Claude Code no seu computador. No terminal:

```bash
git clone https://github.com/rafaelfschmidt/claude-skills.git
mkdir -p ~/.claude/skills && cp -r claude-skills/ux-review ~/.claude/skills/
```

Depois, dentro do projeto, peça: "faça uma revisão de UX da minha plataforma". Pelo Claude Code ela consegue abrir as telas sozinha.

## De onde veio

Usei este processo na plataforma da [Spec](https://spec.ia.br) e ele encontrou 12 melhorias, entre elas: "desfazer" depois de cada ação, um vocabulário único em todas as telas, o kanban mostrando uma etapa por vez no celular e textos com contraste dentro da norma de acessibilidade.
