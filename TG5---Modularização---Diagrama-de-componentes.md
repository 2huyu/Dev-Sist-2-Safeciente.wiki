# • Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes.

![Diagrama De Componente](https://github.com/2huyu/Dev-Sist-2-Safeciente/assets/99259811/0067b87d-6794-46c3-87fa-b10bc02e6cad)

#  Descreva o motivo de um componente estar conectado a outro.

**O componente Denúncia se conecta com a interface de GPS, porque precisa extrair ou consumir os dados do GPS.**

**Além disso, ele se utiliza do banco de dados internos (SGDBInterno) para poder enviar as denúncias e guardá-los, incluindo a persistência de dados.**

**O componente do analista, o qual pode gerenciar categorias e aplicar mudanças no estado do usuário, acessa o SGDBInterno para conseguir realizar essas tarefas.**

**O componente de Login também acessa o SGDBInterno para guardar dados dos usuários e realizar autenticações.**

**Por fim, o próprio SGDBInterno se comunica com a interface de um sistema de banco de dados externo, no caso, do sistema do governo brasileiro. Isso é importante, pois os dados do usuário vem, e são armazenadas, do SGDBNuvem, enquanto que o SGDBInterno apenas consome os dados necessários para o uso no sistema de seu aplicativo.**