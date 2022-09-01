Welcome to the Timetofish wiki!

* Victor Costa Nova Alexandre     TIA:32052960
* Lucas Tonin Leite               TIA:32089759
* Pedro Henrique Novicov          TIA:
* João Pedro Bianchini            TIA:32087411
* Fernando Bastos Arbache         TIA:31806211

### Levantamento de Requisitos

| Requisitos | Descrição | Classificação | Dependências | Esforço | Relevância | Risco |
| :--------: | :-------: | :-----------: | :----------: | :-----: | :--------: | :---: |
|    1       | O usuário poderá pesquisar por cidades litorâneas  | RF | Requisito não dependente. | Baixo | Alta | Baixo |
| 2          | O sistema deverá exibir temperaturas, velocidade do vento, probabilidade de chuva e gráficos da região solicitada relevantes ao clima de sua região na tela inicial. | RNF | Requisito não dependente | Médio | Alta | Baixo |
| 3          | O aplicativo deverá saber a localização da pessoa. | RNF | Requisito não dependente. | Baixo | Alta | Baixo |
| 4          | O sistema deverá notificar na tela sobre chance de chuva perigosa. | RNF | Requisito dependente de 3. | Baixo | Alta | Baixo |
| 5          | Sistema permite ao usuário um mapa de chuva do Brasil/região pesquisada. | RF | Requisito dependente de 1. | Médio | Média | Baixo |
| 6          | O usuário poderá customizar o alerta de perigo de chuva. | RF | Requisito dependente de 4. | Baixo | Baixa | Baixo |