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
| 2          | O sistema deverá exibir temperaturas, velocidade do vento, probabilidade de chuva e gráficos da região solicitada. | RF | Requisito não dependente | Médio | Alta | Baixo |
| 3          | O usuário poderá salvar uma região escolhida. | RF | Requisito dependente de 1. | Baixo | Alta | Baixo |
| 4          | O sistema deverá notificar caso tenha alguma alteração na região. | RF | Requisito dependente de 3. | Baixo | Alta | Baixo |
| 5          | O usuário poderá pesquisar informações sobre pesca. | RF | Requisito não dependente | Médio | Média | Baixo |
| 6          | O usuário poderá customizar os alertas. | RF | Requisito dependente de 4. | Baixo | Baixa | Baixo |

### Diagrama de classes
![classes](https://github.com/lucasdark201/Timetofish/blob/main/wiki%20imagnes2/unknown.png)
### Diagrama de Sequencia
![seq1](https://github.com/lucasdark201/Timetofish/blob/main/wiki%20imagnes2/seq1.png)
![seq2](https://github.com/lucasdark201/Timetofish/blob/main/wiki%20imagnes2/seq2.png)
### Diagrama casos de uso
![uso](https://github.com/lucasdark201/Timetofish/blob/main/wiki%20imagnes2/uso.png)
### Diagrama de componentes
![comp](https://github.com/lucasdark201/Timetofish/blob/main/wiki%20imagnes2/comp.png)

## Protótipo
Link: https://www.figma.com/file/ov8zIQAlB2TQKn2SSFATsA/Prot%C3%B3tipo-TimeToFish?node-id=0%3A1

### Especificação de caso de uso

| | |
| :-------- | :------- |
| identificador | UC01 | 
| Nome          | Criar conta no aplicativo |
| Atores        | Usuário |
| Sumário       | O usuário deve cadastrar no aplicativo  | 
| Pré-condição  | O usuário deve baixar o aplicativo | 
| Pós-condição  | O usuário terá acesso aos avisos, assim como informações. | 


### Fluxo Principal

| | |
| :-------- | :------- |
| Ações do Ator | Ações do Sistema| 
| 1. O usuário baixa o aplicativo  | 2. O aplicativo exibe opção de criar conta e/ou fazer login |
| 3. O usuário escolhe uma das opções  | 4. O sistema executa as opções e permite o acesso do usuário |
|  | 5. O sistema pergunta a localização do usuário | 
| 6. Usuário confirma | 7. O aplicativo armazena os dados, e exibe o menu inicial | 



### Fluxo Alternativo : Usuário não escolhe uma cidade.

| | |
| :-------- | :------- |
| Ações do Ator | Ações do Sistema| 
| 6. Usuário não permite a localização  | 7. O sistema ficará no menu, sendo mostradas apenas informações gerais |


### Fluxo Alternativo : Usuário esqueceu as credenciais de login.

| | |
| :-------- | :------- |
| Ações do Ator | Ações do Sistema| 
| 3. Usuário possui uma conta, mas esqueceu a senha para login no aplicativo  | 3.1. O sistema reconhece, exibe uma opção de recuperar senha por e-mail cadastrado |
| 3.2. Usuário deve confirmar nova senha pelo e-mail | 3.3. Sistema atualiza o banco de dados e permite acesso novamente ao usuário e retorna ao passo 4

## Diagrama de Pacotes
