# • Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.

![SequenciaCasoPrincipal](https://user-images.githubusercontent.com/99259811/236839649-301711a3-ce7e-4729-a9b2-45f05d83795c.jpg)



# • Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
![ClasseProjeto](https://user-images.githubusercontent.com/99259811/236839689-2523d207-af01-43f0-b288-3c37041d4262.jpg)


# • Descreva como os padrões foram aplicados e o motivo de sua utilização.

### Padrões Utilizados:

**Criador**: No nosso sistema, o DenunciaController é responsável pela instanciação de denúncias, seguindo o padrão criador, dado que é o DenunciaController que manda essa mesma denúncia para o banco de dados, através do ArmazenamentoPersistente.

**Baixo Acoplamento:** As classes com funções específicas, além da implementação de outras responsabilidades do GRASP, como a indireção, fabricação, variações protegidas e controlador, justificam o baixo acoplamento.

**Alta Coesão**: O armazenamento de persistência, aumenta a coesão, ao possuir uma classe, com uma responsabilidade apenas, que se comunica com a database do governo, guardando e editando dados da denúncia. Também, a divisão das responsabilidades de cada parte do sistema em diferentes classes controladoras diminui o acoplamento e aumenta a coesão.

**Controlador**: Foi utilizado controladores do padrão MVC para a instanciação de objetos, como as classes modelos e manipular as operações das visões.

**Indireção**: A classe ArmazenamentoPersistente serve como mediador do acesso ao banco de dados, desacoplando esse conjunto de responsabilidades da classe DenunciaController e os atribuindo a uma classe especializada.

**Polimorfismo**: Não foi encontrada necessidade de utilização de herança, composição ou de adaptadores no sistema, pois não foi identificado muitas variabilidades de tipos. Pensamos em criar a classe de usuário, mas o usuário seria uma classe acessada no banco de dados do governo. E ele apenas se conectaria ao sistema através do LoginController

**Fabricação**: Inventamos uma classe chamada ArmazenamentoPersistente para simplificar e separar das outras classes a responsabilidade do acesso ao banco de dados, assim como as operações envolvidas com ele.

**Variações Protegidas:** O uso do padrão de encapsulamento dos atributos, de interfaces para o usuário, já são modos de proteção dos elementos para que classes diferentes não interfiram na execução e atributo de outras.

**Especialista na Informação:** As classes responsáveis por conhecer as informações das instâncias de outros objetos são as controladoras, armazenando dados gerados de usuário, das denúncias e controlando eventos como apresentar visões ao usuário e trocar informações com a database externa do governo.
