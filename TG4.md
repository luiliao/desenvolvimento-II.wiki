## Diagrama de sequência de projeto

![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/d08d5342-d39c-4655-987d-d7ef47d717ae)



## Descrição de como os padrões foram aplicados

1. ###Information Expert###
- *Aplicação*: A classe Database gerencia todas as operações de dados, pois possui acesso direto às informações armazenadas.
- *Justificativa*: Centraliza o acesso aos dados, simplificando a manutenção e melhorando a eficiência.

 2. ###Low Coupling###
- *Aplicação*: A UserInterface, SearchController, Cache System, e ExternalAPIController operam com dependências mínimas entre si.
- *Justificativa*: Facilita a modificação e atualização de partes específicas do sistema sem impactar outras, promovendo flexibilidade.

3. ###Controller###
- *Aplicação*: O SearchController coordena as requisições da interface e processa a busca de dados, agindo como um mediador.
- *Justificativa*: Isola a lógica de negócios da interface do usuário, mantendo a interface simples e focada em interações do usuário.

 4. ###High Cohesion###
- *Aplicação*: Cada componente, como o ExternalAPIController e Cache System, possui funções específicas e bem definidas.
- *Justificativa*: Facilita a compreensão e o teste de cada parte, mantendo o sistema organizado e eficiente.