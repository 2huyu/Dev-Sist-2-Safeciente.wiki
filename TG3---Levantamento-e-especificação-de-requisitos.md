# Especificação de requisitos:
[Safeciente_especificacao_complementar.pdf](https://github.com/2huyu/Dev-Sist-2-Safeciente/files/11024038/Safeciente_especificacao_complementar.pdf)

## Requisitos Funcionais
**(Prioridade)**
* (ALTA) O usuário poderá acessar o aplicativo com sua conta GOV.br 
* (ALTA) Para o login, haverá um campo solicitando o CPF e, por conseguinte a senha do usuário.
* (BAIXA) Haverá uma opção para informar o usuário sobre como funciona conta gov.br ou login único, caso não tenha conta.
* (ALTA) O usuário poderá denunciar lugares como terreno de difícil locomoção, sem comunicação em braile, sem elevador ou rampa.
* (ALTA) O usuário poderá apertar em realizar a denúncia
* (ALTA) O usuário poderá tirar foto com a câmera do celular tanto posterior quanto frontal
* (MÉDIA) O usuário poderá escrever descrições ou enviar sem descrição.
* (MÉDIA) O usuário poderá tirar mais fotos para detalhar diferentes ângulos, na mesma denúncia.
* (ALTA) O usuário poderá receber punições por descumprimento dos termos de responsabilidade.
* (BAIXA) O aplicativo oferece agradecimentos ao usuário e direciona-o de volta à página inicial.
* (MÉDIA) O usuário poderá ver suas punições em seu perfil.
* (ALTA) O analista poderá checar as denúncias através do sistema de gerenciamento do banco de dados do governo
* (ALTA) O analista poderá ver a localização da denúncia do usuário.
* (ALTA) O analista poderá contatar a prefeitura responsável pela administração urbana do local de origem da denúncia.
* (ALTA) O sistema deverá disponibilizar o termo de uso, política de privacidade e nota informativa
* (MÉDIA) O sistema poderá informar e ensinar quais os tipos de deficiência existentes e o que se encaixa como um “local sem acessibilidade”
* (MÉDIA) A opção de informar como funciona a conta gov.br direciona o usuário para uma página do aplicativo do gov.br 
* (ALTA) O aplicativo pede permissão para tirar fotos e gravar vídeos no aparelho do usuário 
* (ALTA) O sistema precisará de conexão via dados móveis ou wifi do usuário para se conectar na conta.
* (MÉDIA) O analista poderá escolher enviar um aviso ao usuário


## Requisitos Não Funcionais

* (ALTA) O sistema deve se conectar com o sistema de gerenciamento de banco de dados do governo federal.
* (ALTA) O sistema localizará a origem da foto do usuário através dos metadados gerados pela geolocalização, quanto da denúncia enviada
* (MÉDIA) O limite de fotos adicionais no envio da denúncia será de 3.
* (MÉDIA) O limite de caracteres na descrição da denúncia será de 500.
* (ALTA) Haverá um termo de responsabilidade para que o usuário não utilize o aplicativo para intenções indevidas
* (BAIXA) O aplicativo poderá ser acessado através do aplicativo pai "gov.br"
* (ALTA) O sistema deverá disponibilizar para o usuário a gerência de seu consentimento aos dados pessoais
* (ALTA) O sistema deverá ter respostas e requisições rápidas, de até 2 segundos.
* (MÉDIA) O sistema deverá solicitar login novamente do usuário após 3 minuto de inatividade
* (MÉDIA) O sistema recomeçará o processo de denúncia se o usuário permanecer 30 segundos de inatividade ou passar 5 minutos sem enviar.
* (ALTA) Deverá ser possível o sistema suportar uma grande quantidade de usuários simultaneamente
* (ALTA) O sistema deverá conseguir processar grandes quantidades de requisições enviadas em curto espaço de tempo

## Regras de Negócio
![Captura de tela 2023-03-20 213314](https://user-images.githubusercontent.com/99259811/226493934-05775e85-21ab-465e-b59b-d0cfa35cd718.png)

