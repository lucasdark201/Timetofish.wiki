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
| 2          | O sistema deverá exibir temperaturas, velocidade do vento, probabilidade de chuva e gráficos da região solicitada. | RNF | Requisito não dependente | Médio | Alta | Baixo |
| 3          | O usuário poderá salvar uma região escolhida. | RNF | Requisito dependente de 1. | Baixo | Alta | Baixo |
| 4          | O sistema deverá notificar caso tenha alguma alteração na região. | RNF | Requisito dependente de 3. | Baixo | Alta | Baixo |
| 5          | O usuário poderá pesquisar informações sobre pesca. | RF | Requisito não dependente | Médio | Média | Baixo |
| 6          | O usuário poderá customizar os alertas. | RF | Requisito dependente de 4. | Baixo | Baixa | Baixo |

### Diagrama de classes
![classes](https://i.imgur.com/w1hDNBg.png)

## Protótipo
Link: https://www.figma.com/file/ov8zIQAlB2TQKn2SSFATsA/Prot%C3%B3tipo-TimeToFish?node-id=0%3A1
