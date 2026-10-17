# Análise de Cancelamento de Clientes (Churn)

Projeto que fiz no curso Jornada Python (Hashtag Treinamentos). O objetivo é entender por que os clientes de uma empresa cancelam o serviço e, a partir dos dados, apontar o que ela pode fazer pra reduzir isso.

## Contexto

A empresa tem mais de 800 mil clientes e a maior parte da base já está inativa. A pergunta do case é: quais fatores estão ligados ao cancelamento e quais ações teriam mais efeito?

## Estrutura do repositório

- `inicial.ipynb`: notebook com toda a análise
- `cancelamentos.csv`: base de dados com 50.000 clientes

## Dados

Cada linha é um cliente. A variável alvo é `cancelou` (1 = cancelou, 0 = continua ativo).

| Coluna | Tipo | Descrição |
|---|---|---|
| `CustomerID` | identificador | Removida da análise, não carrega informação |
| `idade` | numérica | De 18 a 65 anos |
| `sexo` | categórica | Male / Female |
| `tempo_como_cliente` | numérica | Meses como cliente (1 a 60) |
| `frequencia_uso` | numérica | Frequência de uso do serviço (1 a 30) |
| `ligacoes_callcenter` | numérica | Ligações ao call center (0 a 10) |
| `dias_atraso` | numérica | Dias de atraso em pagamentos (0 a 30) |
| `assinatura` | categórica | Basic / Standard / Premium |
| `duracao_contrato` | categórica | Monthly / Quarterly / Annual |
| `total_gasto` | numérica | Total gasto (100 a 1.000) |
| `meses_ultima_interacao` | numérica | Meses desde a última interação (1 a 30) |
| `cancelou` | binária | Variável alvo |

## Stack

Python, Pandas (tratamento e filtros), Plotly Express (visualização) e Jupyter Notebook.

## Metodologia

### 1. Carga e tratamento

Li o CSV com `pd.read_csv` e removi o `CustomerID`. Pelo `info()` vi que os tipos estavam coerentes e que só 5 linhas tinham valores nulos (3 em `sexo` e 2 em `tempo_como_cliente`). Como é menos de 0,01% da base, usei `dropna()` em vez de imputar, sem perda relevante de informação.

### 2. Visão geral do churn

```python
tabela["cancelou"].value_counts(normalize=True)
```

Cerca de **56,8%** dos clientes cancelaram, então o problema é grande e não está concentrado em poucos casos.

### 3. Análise univariada

Pra cada coluna, gerei um histograma com `cancelou` como cor, pra ver em que faixa de valores o cancelamento aumenta.

```python
for coluna in tabela.columns:
    grafico = px.histogram(tabela, x=coluna, color="cancelou", text_auto=True)
    grafico.show()
```

### 4. Filtragem iterativa dos grupos de risco

Em vez de olhar só os gráficos, fui removendo os grupos em que o cancelamento já era quase total e reanalisei o que sobrava. A lógica é descobrir quais fatores continuam relevantes depois de tirar os mais óbvios.

```python
tabela = tabela[tabela["duracao_contrato"] != "Monthly"]
tabela = tabela[tabela["ligacoes_callcenter"] <= 4]
tabela = tabela[tabela["dias_atraso"] <= 20]
```

Depois desses três filtros, o churn da base restante caiu de 56,8% pra **18,4%**.

## Resultados

### Fatores com maior impacto

- **Contrato mensal:** 100% de cancelamento. Trimestral e anual ficam perto de 46%.
- **Ligações ao call center:** o churn cresce rápido com o número de ligações: 30% (0 a 2), 41% (3), 59% (4), 94% (5) e 100% (6 ou mais). O cliente que liga muito provavelmente tem um problema que não está sendo resolvido.
- **Dias de atraso:** até 20 dias o churn é estável (~46%). Acima disso, 100%.
- **Total gasto:** abaixo de 500, 100% de cancelamento. Sugere que o cliente não percebe valor no que paga.
- **Idade:** o churn diminui com a idade até os 50 anos e vai a 100% depois disso.

### Fatores secundários

- **Meses desde a última interação:** acima de 15 meses o churn sobe de ~50% pra ~66%.
- **Sexo:** mulheres cancelam 67% e homens 49%. A diferença é grande, mas os dados não explicam o motivo.

### Fatores com pouco efeito

`frequencia_uso` e `tempo_como_cliente` têm efeito pequeno (quem usa pouco e quem é cliente novo cancela um pouco mais). `assinatura` não mostrou diferença relevante entre os planos.

### O que sobra depois dos filtros

Na base filtrada (18,4% de churn), `total_gasto < 500` e `idade > 50` continuam em 100% de cancelamento, e são os maiores grupos de risco que restam. Estimo que atuando nesses dois, o churn cairia de 18,4% pra cerca de 4,8%. `ligacoes_callcenter` ainda pesa (14% com 0 a 2 ligações, 22% com 3 e 38% com 4), e passar de 15 meses sem interação dobra o churn (13% pra 27%). A diferença entre sexos também se mantém (27% mulheres e 13% homens).

## Ações sugeridas

1. Dar desconto pra migrar clientes do contrato mensal pro trimestral ou anual.
2. Tratar a 3ª ligação ao call center como alerta e escalar o atendimento.
3. Renegociar atrasos por volta de 15 dias, antes de chegar no limite de 20.
4. Criar pacotes de upgrade pra clientes que gastam pouco.
5. Pesquisar por que o serviço não retém clientes acima de 50 anos e avaliar um plano pra essa faixa.
6. Rodar campanha de reengajamento pra quem passa de 6 meses sem interação.
7. Investigar a diferença entre sexos antes de qualquer ação.

## Limitações

- A análise é descritiva e mostra correlação, não causa. Os filtros e as ações são hipóteses a validar, idealmente com testes A/B.
- As colunas foram avaliadas uma a uma. Não testei interações entre variáveis (por exemplo, se o efeito do call center muda por faixa de idade).
- A estimativa de 4,8% é aproximada, feita sobre a base filtrada, e não vem de um modelo.
- Vários limiares dão exatamente 100% de cancelamento, o que é incomum em dados reais. Provavelmente a base é simplificada pra fins didáticos.

## Autor

Vinicius Bandeira
