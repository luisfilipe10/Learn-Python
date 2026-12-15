# Guia Prático: Pilares da Programação Aplicados à Análise de Dados em Python

Na análise de dados, raramente trabalhamos com informações perfeitas e prontas para uso. Na prática, precisamos **coletar**, **limpar**, **validar** e **classificar** milhares de registros de forma automática.

Para construir um fluxo de dados (pipeline) eficiente, combinamos quatro conceitos fundamentais da programação:

1. **Repetição Condicional (`while`):** Para etapas onde não sabemos o volume total de dados antecipadamente (como extração via APIs ou tentativas de conexão).
2. **Modularização (`def`):** Para isolar regras de negócio e limpeza, facilitando a manutenção e reutilização do código.
3. **Repetição Iterativa (`for`):** Para percorrer coleções fechadas de dados já carregados na memória.
4. **Tomada de Decisão (`if / elif / else`):** Para filtrar ruídos (dados nulos/errados) e categorizar informações.

---

## Cenário Real: Pipeline de Coleta e Classificação de Vendas

Imagine que você precisa extrair o histórico de vendas de um sistema externo (API) que entrega os dados divididos por páginas, sem informar quantas páginas existem no total. Após coletar tudo, você precisa limpar os erros de digitação e gerar um relatório de desempenho.

### Código Completo Comentado

```python
import time

# ==============================================================================
# 1. MODULARIZAÇÃO (def)
# Isolamos a regra de limpeza e classificação em uma função independente.
# Se a meta da empresa mudar amanhã, alteramos apenas este bloco.
# ==============================================================================
def analisar_registro_venda(valor):
    # Tomada de decisão para tratamento de dados sujos (Data Cleaning)
    if valor is None or valor <= 0:
        return "Inválido"
    
    # Tomada de decisão para regra de negócio (Categorização)
    if valor >= 1000:
        return "Alta Performance"
    elif valor >= 500:
        return "Na Média"
    else:
        return "Abaixo do Esperado"


# ==============================================================================
# 2. REPETIÇÃO CONDICIONAL (while) - Etapa de Extração (Extract)
# Usamos 'while' porque não sabemos quantas páginas a API possui até chegar ao fim.
# ==============================================================================
def coletar_dados_api():
    pagina_atual = 1
    coletando = True
    base_bruta = []

    print("Iniciando coleta de dados da API...")

    # Simulação de um banco de dados paginado externo
    banco_simulado = {
        1: [1250.00, -30.00, 480.00],
        2: [None, 950.00, 3100.00],
        3: [150.00, 0.00, 620.00]
    }

    while coletando:
        print(f" -> Lendo página {pagina_atual}...")
        
        # Verifica se a página existe no sistema externo
        if pagina_atual in banco_simulado:
            dados_pagina = banco_simulado[pagina_atual]
            base_bruta.extend(dados_pagina)
            pagina_atual += 1  # Incremento essencial para evitar loop infinito
            time.sleep(0.5)    # Simula o tempo de resposta da rede
        else:
            print(" -> Fim das páginas disponíveis.\n")
            coletando = False  # Altera a condição para encerrar o 'while'

    return base_bruta


# ==============================================================================
# 3. REPETIÇÃO ITERATIVA (for) + TOMADA DE DECISÃO (if/else) - Transformação
# Agora que temos uma lista fechada na memória, usamos 'for' para processar item a item.
# ==============================================================================
def gerar_relatorio():
    # Executa o módulo de coleta
    vendas_coletadas = coletar_dados_api()
    
    relatorio_aprovado = []
    total_erros = 0

    print("Processando e limpando registros...")

    # Percorre cada venda da lista extraída
    for indice, valor_venda in enumerate(vendas_coletadas, start=1):
        # Chama o módulo de análise para o registro atual
        classificacao = analisar_registro_venda(valor_venda)

        # Tomada de decisão para separar dados úteis de ruídos
        if classificacao != "Inválido":
            registro_formatado = f"Venda #{indice:02d} | R$ {valor_venda:8.2f} | Status: {classificacao}"
            relatorio_aprovado.append(registro_formatado)
        else:
            total_erros += 1

    # ==========================================================================
    # 4. EXIBIÇÃO DOS RESULTADOS (Load / Output)
    # ==========================================================================
    print("\n" + "="*45)
    print("RELATÓRIO FINAL DE VENDAS CONSOLIDADO")
    print("="*45)
    
    for linha in relatorio_aprovado:
        print(linha)
        
    print("-" * 45)
    print(f"Total de registros válidos: {len(relatorio_aprovado)}")
    print(f"Total de registros descartados por erro: {total_erros}")


# Ponto de partida do script
if __name__ == "__main__":
    gerar_relatorio()
```

---

## Resumo: Quando usar cada estrutura?

| Conceito | Palavra-chave | Quando aplicar na Análise de Dados |
| :--- | :--- | :--- |
| **Modularização** | `def` | Sempre que você criar uma regra de cálculo, limpeza de texto, formatação de data ou conexão com banco que será usada mais de uma vez. |
| **Loop Condicional** | `while` | Na extração de dados paginados, tentativas de reconexão com servidores instáveis ou algoritmos que rodam até atingir uma meta de precisão. |
| **Loop Iterativo** | `for` | Quando você já tem uma tabela, lista ou arquivo carregado e precisa aplicar uma transformação linha por linha. |
| **Tomada de Decisão** | `if / elif / else` | Para tratar valores ausentes (`None`/`NaN`), remover outliers (valores absurdos) e criar colunas de categorização (ex: Faixa Etária, Tier de Cliente). |