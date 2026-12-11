# Análise de cancelamento de clientes (churn)

Este projeto analisa o cancelamento de clientes em uma base didática, como exercício do curso Jornada Python, da Hashtag Treinamentos. O objetivo é identificar fatores associados ao cancelamento e sugerir ações que possam ser testadas para reduzir a taxa de churn.

## Contexto

O enunciado apresenta o caso de uma empresa fictícia com mais de 800 mil clientes. O arquivo CSV deste repositório contém uma amostra didática com 50.000 registros. Após a remoção dos registros com valores ausentes, a análise considera 49.996 clientes.

## Arquivos

- `inicial.ipynb`: notebook com o tratamento dos dados, a análise e os gráficos.
- `cancelamentos.csv`: base de dados usada no notebook.

## Como executar

Instale as dependências:

```bash
python -m pip install pandas plotly notebook
```

Na pasta do projeto, abra o notebook com:

```bash
jupyter notebook inicial.ipynb
```

## Dados

Cada linha representa um cliente. A variável-alvo é `cancelou`: `1` indica cancelamento e `0` indica cliente ativo.

| Coluna | Tipo | Descrição |
|---|---|---|
| `CustomerID` | Identificador | Código do cliente; removido da análise. |
| `idade` | Numérica | Idade, de 18 a 65 anos. |
| `sexo` | Categórica | Valores originais: `Male` e `Female`. |
| `tempo_como_cliente` | Numérica | Tempo como cliente, de 1 a 60 meses. |
| `frequencia_uso` | Numérica | Frequência de uso, de 1 a 30. |
| `ligacoes_callcenter` | Numérica | Número de ligações ao call center, de 0 a 10. |
| `dias_atraso` | Numérica | Dias de atraso no pagamento, de 0 a 30. |
| `assinatura` | Categórica | Planos: `Basic`, `Standard` e `Premium`. |
| `duracao_contrato` | Categórica | Contratos: `Monthly`, `Quarterly` e `Annual`. |
| `total_gasto` | Numérica | Valor total registrado, de 100 a 1.000. |
| `meses_ultima_interacao` | Numérica | Meses desde a última interação, de 1 a 30. |
| `cancelou` | Binária | Variável-alvo: `1` para cancelamento e `0` para cliente ativo. |

Os nomes em inglês nas colunas categóricas são mantidos como aparecem no CSV.

## Metodologia

### Carregamento e tratamento

O notebook lê o CSV com `pd.read_csv` e remove `CustomerID`, que é apenas um identificador. A base contém cinco valores ausentes: três em `sexo` e dois em `tempo_como_cliente`. Eles estão distribuídos em quatro registros. Como isso representa menos de 0,01% das 50.000 linhas, o notebook remove esses registros com `dropna()` em vez de preencher os valores ausentes.

### Taxa geral de cancelamento

Após o tratamento, 56,8% dos clientes da amostra cancelaram o serviço.

### Análise exploratória

O notebook cria histogramas para comparar as variáveis com o cancelamento. Essa análise mostra associações, mas não permite concluir que uma variável cause o cancelamento.

### Filtros de risco

Em seguida, o notebook remove, em sequência, os clientes com contrato mensal, mais de quatro ligações ao call center e mais de 20 dias de atraso. A base restante tem 26.267 registros e taxa de cancelamento de 18,4%. Esse resultado descreve o grupo que permaneceu após os filtros; não mede o efeito de uma intervenção.

## Resultados observados

### Grupos com maior taxa de cancelamento

- **Duração do contrato:** 100% dos clientes com contrato mensal cancelaram. Nos contratos trimestrais e anuais, a taxa ficou perto de 46%.
- **Ligações ao call center:** a taxa foi de 30% entre clientes com zero a duas ligações, 41% com três, 59% com quatro, 94% com cinco e 100% com seis ou mais.
- **Dias de atraso:** a taxa ficou perto de 46% até 20 dias de atraso e chegou a 100% acima desse limite.
- **Total gasto:** todos os clientes com gasto abaixo de 500 cancelaram na amostra.
- **Idade:** a taxa de cancelamento diminui até os 50 anos; entre clientes acima de 50, chegou a 100% na amostra.

### Outros fatores associados

- **Tempo desde a última interação:** acima de 15 meses, a taxa subiu de aproximadamente 50% para 66%.
- **Sexo:** a taxa foi de 67% entre mulheres e 49% entre homens. A análise não explica essa diferença.
- **Frequência de uso e tempo como cliente:** apresentaram diferenças menores.
- **Plano de assinatura:** os três planos tiveram taxas próximas, entre 56% e 58%.

### Base após os filtros

Na base filtrada, o cancelamento foi de 14% entre clientes com zero a duas ligações ao call center, 22% entre os que fizeram três ligações e 38% entre os que fizeram quatro. Para clientes sem interação há mais de 15 meses, a taxa foi de 27%, em comparação com 13% nos demais. A taxa foi de 27% entre mulheres e 13% entre homens.

Na mesma base filtrada, os grupos com gasto abaixo de 500 ou idade acima de 50 anos continuaram com 100% de cancelamento. Se esses grupos forem retirados da análise, a taxa no grupo restante fica em aproximadamente 4,8%. Esse valor é um cenário descritivo, não uma previsão do efeito de uma ação sobre esses clientes.

## Ações a testar

1. Testar incentivos para clientes com contrato mensal migrarem para planos trimestrais ou anuais.
2. Avaliar a terceira ligação ao call center como sinal para revisar ou escalar o atendimento.
3. Oferecer renegociação antes de o atraso ultrapassar 20 dias.
4. Testar ofertas para clientes com gasto abaixo de 500 e medir se elas aumentam a retenção.
5. Investigar as necessidades de clientes acima de 50 anos antes de criar uma oferta específica.
6. Testar campanhas de reengajamento antes de o tempo sem interação ultrapassar 15 meses; seis meses pode ser um ponto inicial para o teste.
7. Investigar a diferença observada entre os grupos por sexo antes de adotar ações segmentadas.

## Limitações

- A análise é descritiva. Ela identifica associações, não causas; as ações sugeridas precisam ser avaliadas com experimentos, como testes A/B.
- As variáveis foram analisadas principalmente uma a uma. Interações entre elas não foram testadas.
- A taxa de 4,8% descreve o grupo restante após a exclusão de dois grupos de risco. Não estima o resultado de uma intervenção.
- Vários segmentos apresentam 100% de cancelamento. Esse padrão pode refletir uma base simplificada para fins didáticos e deve ser validado antes de orientar decisões reais.

## Autor

Vinicius Bandeira
