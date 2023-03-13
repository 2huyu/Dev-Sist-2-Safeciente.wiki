# Cenário de negócio / Concepção:
## 1. O problema ou oportunidade percebida
Ambientes urbanos no escopo geral são mal planejados, isso gera diversos tipos de problemas de mobilidade, porém os mais afetados são pessoas com deficiência, devido a falta de consideração, na maioria das vezes, no planejamento urbano. Entretanto, nosso sistema entra de forma a tentar auxiliar as pessoas com deficiência física.

## 2. A razão ou justificativa para esta demanda;
Existem poucos sistemas que agem nessa problemática de democratização da mobilidade em centros urbanos, dessa forma pessoas com deficiência (PcDs) enfrentam desafios para se locomoverem em diversos locais das cidades. Dessa forma nosso sistema aparece de forma que seja possível reportar de forma eficiente locais com pouca acessibilidade, para que assim o governo seja avisado e tome providências

## 3. A descrição sucinta do produto de software que será produzido
O software será um aplicativo para aparelhos móveis, na qual o usuário deve se conectar com sua conta GOV e ligar sua geolocalização, por meio do Global Positioning System (GPS) do dispositivo móvel, para ter acesso as funções do aplicativo. Após se conectar, o usuário é mandado a tela principal, onde é mostrado o nome associado a conta conectada, um botão para sair de sua conta e o botão principal para acessar o menu de denúncia.

Tendo escolhido realizar a denúncia, o aplicativo pedirá ao usuário que tire uma foto da área prejudicada em questão, pedindo também uma breve descrição daquilo que esta fotografando e onde este se encontra, tendo completado as duas etapas anteriores o aplicativo irá enviar estes dados assim como a geolocalização atual do usuário a um banco de dados da prefeitura específica de onde o usuário enviou tal denúncia. Os tipos de problemas podem ser dividos e classificados em diferentes tópicos, dado a necessidade.

## 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto
Clientes: Governo (Prefeituras).

Usuários: Cidadãos que realizarem download do app.

Impactados: Prefeituras, cidadãos, donos de estabelecimentos e pessoas que residem perto dos locais que necessitam de mudanças.

## 5. Identifique os principais critérios de qualidade para o produto
Os critérios de qualidade são definidos pelo quão bem o sistema conseguirá transmitir informações sobre a localização e estado do local que precisa de mudanças para acessibilidade. Além disso, a interface prática e intuitiva também é um fator necessário para os usuários reportarem o mais rápido sem dificuldades.


***
# Modelo de caso de uso:
## 1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);
![image (3)](https://user-images.githubusercontent.com/99259811/221727000-201b8045-ca7b-41ce-91c0-f7b918dc4fb3.png)
![Sem título](https://user-images.githubusercontent.com/99259811/224696112-a28b614e-8d31-41f7-a283-929cb92b0c21.png)

## 2. Descrever os casos de uso de forma resumida;
### Realizar denuncia:
O usuário realiza uma denuncia como sua opção principal no aplicativo, incluindo enviar uma foto da ocorrência, ativar o sistema geolocalização e podendo enviar uma descrição escrita após tirar a foto.

### Punir usuário:
Após encontrar uma denúncia que viola os termos de responsabilidade do usuário, o analista pune o usuário. O analista pode escolher entre enviar avisos e adicionar pontos de má reputação do usuário ou invalidar sua conta para o uso do sistema. Se invalidar a conta do sistema, pode escolher se o tempo de banimento terá vencimento ou se será indeterminado.

### Analisa denúncia:
Um analista, através da lista de denúncias em um banco de dados, julga os dados recebidos e decide enviar para uma lista específica entre as categoria. Se decidir recusar a denúncia, envia para uma categoria de denúncias inválidas para usar como prova de punição, caso necessário.

### Gerenciar categorias: 
O analista categoriza uma denúncia recebida de acordo com o tipo de problema. Ele pode criar e excluir categorias e pode adicionar e mover denúncias em cada uma delas.

### Logar no sistema:
O usuário entra com seus dados de sua conta do governo brasileiro (.gov) na tela inicial do aplicativo para conseguir acesso ao sistema. Ele pode escolher a opção de recuperar senha.

### Enviar foto:
Durante a tela de denúncia, o usuário tira uma foto ao apertar no botão. Após isso, ele pode selecionar entre tirar outra foto ou aceitar a atual e escrever uma descrição para essa foto.

### Ativar geolocalização:
Ao clicar em realizar denúncia, uma janela pedindo ao usuário ativar a geolocalização aparece e encaminha o dispositivo para suas configurações para ativar esse sistema.

### Escrever descrição:
O usuário opcionalmente descreve a situação do lugar, sua localização, especificação do problema, entre outras características.

## 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;
1. Usuário identifica um problema que dificulta a vivência de pessoas com algum tipo de deficiência e tira uma foto do mesmo. 

2. Usuário entra com texto detalhando o problema. (Opcional) 

3. Usuário finaliza e envia a denúncia. 

4. Sistema localiza o usuário através dos serviços de localização do aparelho. 

5. Sistema envia a denúncia para o banco de dados da prefeitura do local designado. 

6. Órgão governamental analisa a denúncia e age de acordo com o problema. 
Neste passo o órgão deverá negociar com estabelecimentos denunciados, ou arcar com os custos caso o local seja público. 

7. Problema é resolvido e vivência da pessoa com deficiência volta à normalidade.

## 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.

Diagrama de Caso de Uso:
![Safeciente](https://user-images.githubusercontent.com/99259811/224692983-68a06aca-100d-4188-81f3-0e5966716c3b.jpg)


