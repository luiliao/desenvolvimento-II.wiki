## Diagrama de sequência de projeto

![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/7b6bd597-7889-404d-a88b-a79bc72eb518)


## Aplicação do padrão GRASP

![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/6a7a380a-6330-4f48-8f07-e894d5ffdf58)


## Descrição de como os padrões foram aplicados

*Information Expert*: Concentramos a gestão de dados na classe 'BancoDados'. Ela é quem possiu todos dados, por isso faz sentido que ela também cuide das buscas, o que deixa nosso design mais limpo e direto.

*Low Coupling*: A 'Tela' trabalha principalmente com o 'ControllerPesquisa'. Isso simplifica e descomplica o processo, facilitando futuras alterações ou atualizações no sistema.

*Controller*: O  'ControllerPesquisa' organiza as requisições da interface do usuário e como são tratadas e a interação com a base de dados. Isso ajuda a manter a interface do usuário focada e clara.

*High Cohesion*: Garantimos que cada classe tenha um propósito bem definido e específico. Isso faz com que o sistema como um todo seja mais organizado e fácil de entender.