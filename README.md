# Análise de Churn em Telecom

Análise exploratória de uma base de clientes de uma empresa de telecomunicações para entender **quais fatores estão mais associados ao cancelamento (churn)**. É a etapa de pré-modelagem de um futuro modelo preditivo.

## Objetivo

Identificar o perfil dos clientes que cancelam e gerar recomendações de retenção a partir dos dados.

## Base de dados

- 2.488 clientes
- Informações demográficas, serviços contratados, tipo de contrato, forma de pagamento e valores pagos
- Variável-alvo: `Churn` (1 = cancelou, 0 = permaneceu)
- Taxa de churn na base: **26%**

## Etapas

1. Preparação dos dados (codificação de variáveis binárias, ajuste de tipos, remoção de coluna com muitos nulos)
2. Análise univariada (estatísticas descritivas, outliers pelo critério IQR, balanceamento)
3. Análise bivariada (relação de cada variável com o churn)
4. Conclusões e recomendações

## Principais resultados

| Fator | Achado |
|---|---|
| Tipo de contrato | Churn de **42,4%** no mensal, 11,2% no anual e **1,5%** no de dois anos |
| Tempo como cliente | Clientes recentes cancelam mais; os primeiros meses são o período crítico |
| Pagamento mensal | Valores mais altos estão associados a mais cancelamentos |
| Perfil familiar | Não casados sem dependentes: **33,7%** de churn; casados com dependentes: **14,0%** |

## Recomendações

- Incentivar a migração de contratos mensais para anuais ou bienais com descontos ou benefícios
- Focar ações de retenção nos primeiros meses de relacionamento
- Revisar a percepção de valor dos planos mais caros

## Próximos passos

- Explorar `Forma_Pagamento` e `Servico_Internet`
- Tratar o desbalanceamento da variável-alvo
- Treinar e avaliar modelos de classificação

## Estrutura do repositório

```
analise-churn-telecom/
├── data/
│   └── CHURN_TELECON_TRATADO.csv
├── notebooks/
│   └── analise_churn_telecom.ipynb
├── requirements.txt
└── README.md
```

## Como executar

```bash
git clone https://github.com/cauanziggs/analise-churn-telecom.git
cd analise-churn-telecom
pip install -r requirements.txt
jupyter notebook notebooks/analise_churn_telecom.ipynb
```

> Os gráficos são interativos (Plotly) e não aparecem na visualização do GitHub. Para vê-los, execute o notebook ou abra-o pelo [nbviewer](https://nbviewer.org/).

## Tecnologias

Python · pandas · Plotly · Jupyter
