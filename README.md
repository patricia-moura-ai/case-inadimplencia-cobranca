# Previsão de Inadimplência em Cobranças B2B

Case de ciência de dados: prever, para cada cobrança emitida a um cliente, a probabilidade de inadimplência (pagamento com 5 dias ou mais de atraso em relação ao vencimento).

A ideia por trás do modelo é simples — se eu sei com antecedência quais cobranças têm mais chance de atrasar, dá pra agir antes: priorizar cobrança ativa nos clientes de maior risco e não gastar esforço com quem sempre paga em dia.

## Os dados

Quatro bases, ligadas por ID do cliente e safra de referência:

- **Cadastral**: porte, segmento industrial, PF ou PJ, DDD, domínio de e-mail
- **Info mensal**: renda do mês anterior e número de funcionários
- **Pagamentos (desenvolvimento)**: histórico completo, com data de pagamento — é daqui que vem o target
- **Pagamentos (teste)**: mesma estrutura, sem data de pagamento — é o que eu precisava prever

## O que fiz

Comecei construindo o target a partir da diferença entre data de pagamento e vencimento. Depois vieram os problemas de dados de verdade: `VALOR_A_PAGAR` tinha nulos tanto no desenvolvimento quanto no teste, e como toda linha do teste precisa sair com uma probabilidade, não dava pra simplesmente descartar essas linhas — o tratamento tinha que funcionar nas duas bases.

Criei as variáveis de histórico do cliente (taxa de inadimplência passada, atraso médio, etc.) usando só dados anteriores a cada data de referência. Isso é importante: sem esse cuidado, o modelo "vê o futuro" durante o treino e os números ficam bons demais para serem reais.

Modelei no nível da cobrança individual e agreguei por cliente-safra só na hora de montar a submissão. Para validar, separei por safra em vez de aleatoriamente — quero saber se o modelo generaliza para o futuro, não só embaralhar linhas.

Comparei Regressão Logística com Random Forest.

## Resultados

| Modelo | AUC | KS |
|---|---|---|
| Regressão Logística | 0,89 | 0,67 |
| Random Forest | 0,94 | 0,74 |

A Random Forest ganhou por uma margem que não dá pra ignorar, e sem sinais de overfitting na validação temporal. Fiquei curiosa sobre o motivo e encontrei: o prazo de pagamento tem uma relação em U com o risco — cobranças com prazo muito curto E muito longo tendem a ser mais arriscadas que as de prazo médio. A Regressão Logística assume relação linear, então simplesmente não enxerga esse padrão. A Random Forest, sim.

As variáveis mais fortes, de longe, foram as de histórico do próprio cliente — taxa de inadimplência passada e atraso médio pesam mais que qualquer dado cadastral.

Também testei o modelo especificamente no período mais instável da pandemia, com receio de que o desempenho caísse. Deu empate técnico entre os dois modelos, e as safras de maior risco continuaram sendo identificadas corretamente.

## Uso prático

Separei as probabilidades finais em três faixas:

- Baixo risco (70% dos clientes) — cobrança segue o fluxo normal
- Médio risco (20%) — lembrete automático, custo baixo
- Alto risco (10%) — contato direto e negociação

Não faz sentido gastar o mesmo esforço de cobrança com todo mundo. Essa segmentação foi o jeito que encontrei de traduzir a probabilidade em uma decisão operacional.

## O que eu faria diferente com mais tempo

Deixei DDD e CEP de fora porque tinham muitas categorias pouco frequentes e não queria introduzir ruído sem tempo para tratar isso direito. Também acho que uma variável de distância em relação ao prazo "padrão" de pagamento captaria melhor o padrão em U do que deixar o modelo descobrir sozinho.

E vale registrar uma limitação: o número de clientes distintos é pequeno perto do volume de cobranças, principalmente entre pessoas físicas (só 66 clientes). Isso pede cautela para generalizar os resultados desse grupo específico.

## Estrutura

```
.
├── case_inadimplencia.ipynb   # notebook completo: análise, modelagem, submissão
├── submissao_case.csv         # probabilidades finais
├── requirements.txt
└── data/                      # bases de entrada
```

## Rodando localmente

```bash
pip install -r requirements.txt
jupyter notebook case_inadimplencia.ipynb
```

Python · pandas · numpy · scikit-learn · scipy · matplotlib
