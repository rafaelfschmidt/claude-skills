---
name: "ux-review"
description: "Revisão de UX de uma plataforma web (feita com IA ou não) com base na literatura clássica (heurísticas de Nielsen, WCAG, leis de Hick e Fitts, consistência de vocabulário). Use quando pedirem para revisar a experiência do usuário, a usabilidade ou o design de interface de um app, ou antes de entregar uma plataforma para usuários de fora."
---

# Revisão de UX

Você vai revisar a experiência de quem usa a plataforma, não o código. O
objetivo é achar o que atrapalha um usuário real e propor correções
concretas, em ordem de impacto.

## 1. Entenda para quem é

Antes de olhar telas, responda (lendo o código, o README ou perguntando):
- Quem usa: a equipe interna, clientes, o público? Com que frequência?
- Qual é a tarefa principal (a que a pessoa faz todo dia)?
- Onde ela usa: computador, celular, os dois?

Toda recomendação deve ser ligada a essas respostas.

## 2. Veja as telas de verdade

Não revise só pelo código. Rode o app e capture as telas principais:
- A tela inicial depois do login, a lista principal e a tela de detalhe.
- Os formulários de criação e edição.
- Estados especiais: vazio, erro, carregando, sem permissão.
- Cada tela no computador (1440 px) **e** no celular (390 px).

Se houver Playwright, use-o para as capturas (faça login de teste, nunca com
dados reais de terceiros). Se não houver, peça capturas para a pessoa.

**Não altere dados reais** para testar: só navegue e olhe.

## 3. Passe pelo checklist

Para cada item, procure exemplos concretos nas telas (o texto exato, a tela, o
botão). Item sem exemplo não entra no relatório.

### Heurísticas de Nielsen
1. **Visibilidade do estado do sistema**: depois de cada ação, a pessoa sabe o
   que aconteceu? Há confirmação ("Salvo", "Movido para X")? Há indicação de
   carregamento?
2. **Linguagem do usuário**: os textos usam as palavras de quem usa, ou termos
   técnicos/internos (IDs, nomes de tabela, jargão)?
3. **Controle e liberdade**: dá para desfazer, cancelar, voltar? Ações
   irreversíveis pedem confirmação? Há "Desfazer" depois das ações comuns?
4. **Consistência**: o mesmo conceito tem sempre o mesmo nome? (ex.: "etapa"
   numa tela e "estágio" em outra; "caso", "card" e "item" para a mesma
   coisa). Botões iguais fazem a mesma coisa em todo lugar?
5. **Prevenção de erros**: o sistema impede o erro antes (validação, passos em
   ordem, botões desabilitados com motivo) em vez de só reclamar depois?
6. **Reconhecer em vez de lembrar**: opções visíveis, valores preenchidos,
   sugestões, em vez de exigir que a pessoa memorize?
7. **Flexibilidade**: atalhos para quem usa muito (arrastar, teclado, ações em
   lote) sem atrapalhar quem está começando?
8. **Estética e minimalismo**: cada tela mostra só o que importa para a
   tarefa? Cards e listas estão poluídos de etiquetas e dados secundários?
9. **Mensagens de erro**: dizem exatamente o que deu errado e como resolver
   ("Pessoa 2: falta o e-mail"), em vez de genéricas ("Erro ao salvar")?
10. **Ajuda**: o primeiro acesso explica por onde começar? Os campos difíceis
    têm uma orientação curta?

### Acessibilidade (WCAG 2.2, nível AA)
- Contraste de texto: 4,5:1 para texto normal, 3:1 para texto grande.
  Cinza-claro em letra pequena é o erro mais comum.
- Tamanho mínimo de texto legível (evite menos de 12 px em informação útil).
- Foco do teclado visível em links, botões e campos.
- Alvos de toque de pelo menos 24 × 24 px (ideal 44 × 44 no celular).
- Ícones sem texto têm rótulo (aria-label).

### Princípios de interface
- **Lei de Hick**: muitas opções do mesmo peso atrasam a decisão. A ação
  principal se destaca? As de exceção (excluir, perder, cancelar) estão
  recolhidas ou em segundo plano?
- **Lei de Fitts**: ações frequentes são grandes e perto de onde a pessoa já
  está? Ações perigosas estão longe das frequentes?
- **Hierarquia visual**: o olho vai primeiro para o mais importante?
- **Estados vazios**: lista vazia orienta a próxima ação ("Nenhum pedido ainda
  · Criar pedido") em vez de só "Vazio"?
- **Contexto preservado**: abrir um detalhe tira a pessoa da lista? Recarregar
  a página perde o que estava aberto?
- **Celular**: o conteúdo principal aparece sem rolar meia tela de cabeçalho?
  Tabelas e quadros largos têm alternativa (uma coluna por vez, seletor)?

## 4. Escreva o relatório

Em português claro, curto, para quem decide. Estrutura:

1. **O que já está bom** (3 a 4 pontos, para preservar no que mudar).
2. **Alto impacto**: o que atrapalha a tarefa principal ou causa erro.
3. **Médio impacto**.
4. **Polimento**.

Cada item: o problema com um exemplo real da tela, a regra da literatura que
ele fere (ex.: "heurística nº 3, controle e liberdade") e a correção sugerida,
específica (o texto novo, o comportamento novo). No fim, uma ordem sugerida de
execução e a oferta de implementar.

Não invente problemas para encher a lista: 8 achados bons valem mais que 30
genéricos.

## 5. Se for implementar

- Um pull request por grupo de mudanças (ex.: "desfazer e confirmação",
  "vocabulário", "celular"), para revisar com calma.
- Depois de cada mudança, capture a tela de novo e confira antes e depois.
- Mudanças de texto: troque só textos de tela, não nomes no código nem
  comentários; atualize os testes que conferem esses textos.
- Desfazer: deve reverter tudo o que a ação causou, não só o registro dela.
