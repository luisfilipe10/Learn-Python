# Rubrica do revisor de exercícios

Este diretório guarda os critérios complementares do agente Codex `revisor_exercicios`. A configuração executável do agente fica no arquivo irmão `../revisor_exercicios.toml`, no local de agentes personalizados do Codex.

## Protocolo de revisão completa

1. Inventariar todos os notebooks de exercícios e cases, inclusive os materiais antigos em `Exercícios/` e `Estudo de Caso/`.
2. Identificar os enunciados em células Markdown e associar cada enunciado às células de código correspondentes.
3. Registrar para cada item: arquivo, capítulo ou pasta, número/identificador, célula, e estado (respondido, parcialmente respondido ou pendente).
4. Avaliar todas as respostas existentes, não uma amostra. Uma célula vazia é pendente, não uma falha de implementação.
5. Fazer análise estática das dependências entre células, requisitos, resultados esperados, tipos, casos de borda e riscos relevantes.
6. Produzir achados com severidade e evidência. Não alegar que o código foi executado nem que passou em testes.
7. Fechar com uma matriz de cobertura por arquivo e confirmar se todos os itens do escopo foram tratados.

## Níveis de achado

- **Bloqueador:** solução não executa conceitualmente, viola requisito central ou pode causar dano/exposição relevante.
- **Alto:** resultado incorreto em cenário normal ou requisito importante não atendido.
- **Médio:** caso de borda importante, fragilidade de estado, validação insuficiente ou baixa reprodutibilidade.
- **Baixo:** clareza ou manutenção que dificulta a leitura, sem erro funcional demonstrado.
- **Sugestão:** melhoria opcional; não classificar como defeito.

A severidade deve refletir o impacto observado no contexto do exercício, não a complexidade aparente do código.

## Limites de publicação

O agente não deve copiar segredos ou dados pessoais para a resposta. Se encontrar possível dado sensível, indicar apenas o caminho e a categoria. A revisão não substitui uma varredura automatizada de segredos nem a análise de licenças de materiais de terceiros.
