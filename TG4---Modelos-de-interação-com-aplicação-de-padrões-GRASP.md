# • Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.




# • Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

![image](https://user-images.githubusercontent.com/99259811/236646904-5f63cecf-e492-482c-9f87-43ed74895839.png)


# • Descreva como os padrões foram aplicados e o motivo de sua utilização.

### Padrões Utilizados:

Criador: No nosso sistema, o DenunciaController é responsável pela instanciação de denúncias, seguindo o padrão criador, dado que é o DenunciaController que manda essa mesma denúncia para o banco de dados, através do ArmazenamentoPersistente.

Baixo Acoplamento: As classes com funções específicas, além da implementação de outras responsabilidades do GRASP já justificam o baixo acoplamento.

Alta Coesão: O armazenamento de persistência aumenta a coesão, ao possuir uma classe que se comunica com a database do governo, guardando e editando dados da denúncia.

Controlador: Foi utilizado controladores do padrão MVC para a instanciação de objetos como as classes visões.

Indireção: A classe ArmazenamentoPersistente serve como mediador do acesso ao banco de dados, desacoplando esse conjunto de responsabilidades da classe DenunciaController e os atribuindo a uma classe especializada.

Polimorfismo: Utilizamos da herança para reaproveitar métodos que possuem funções diferentes, dependendo da classe que a executa, como as variações de usuário e de punirUsuário.

Fabricação: Inventamos uma classe chamada ArmazenamentoPersistente para simplificar e separar das outras classes a responsabilidade do acesso ao banco de dados, assim como as operações envolvidas com ele.

Variações Protegidas: O uso do padrão de encapsulamento dos atributos, de interfaces para o usuário e de polimorfismo, já são modos de proteção dos elementos para que classes diferentes não interfiram na execução de outras.

Especialista na Informação: 