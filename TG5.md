
***
![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/39040e66-9f99-43cb-b1cd-e3375e36c91b)


## Motivos das conexões
1. InterfaceUsuario -> GerenciadorPassagens

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre passagens aéreas. O GerenciadorPassagens gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba opções de passagens disponíveis, preços, e detalhes relevantes para os usuários.
***

2. InterfaceUsuario -> GerenciadorHospedagem

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre hospedagem. O GerenciadorHospedagem gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba opções de hospedagem disponíveis, preços, e detalhes relevantes para os usuários.

***
3. InterfaceUsuario -> GerenciadorEventos

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre eventos locais. O GerenciadorEventos gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba informações sobre eventos que ocorrerão durante a estadia do usuário.

***
4. InterfaceUsuario -> GerenciadorPontosTuristicos

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre pontos turísticos. O GerenciadorPontosTuristicos gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba informações sobre pontos turísticos famosos e escondidos.
***
5. GerenciadorPassagens -> APIIntegracao

Motivo: O GerenciadorPassagens precisa obter dados atualizados de passagens de companhias aéreas externas. A APIIntegracao facilita essa comunicação com APIs externas, permitindo que o GerenciadorPassagens receba informações atualizadas sobre passagens aéreas.
***
6. GerenciadorPassagens -> SGBD

Motivo: O GerenciadorPassagens precisa armazenar e recuperar informações de passagens. O SGBD fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre passagens sejam persistentes e acessíveis.
***
7. GerenciadorHospedagem -> APIIntegracao

Motivo: O GerenciadorHospedagem precisa obter dados atualizados de hospedagem de redes de hotéis externas. A APIIntegracao facilita essa comunicação com APIs externas, permitindo que o GerenciadorHospedagem receba informações atualizadas sobre hospedagem.
***
8. GerenciadorHospedagem -> SGBD

Motivo: O GerenciadorHospedagem precisa armazenar e recuperar informações de hospedagem. O SGBD fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre hospedagem sejam persistentes e acessíveis.
***
9. GerenciadorEventos -> SGBD

Motivo: O GerenciadorEventos precisa armazenar e recuperar informações sobre eventos locais. O SGBD fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre eventos sejam persistentes e acessíveis.
***
10. GerenciadorPontosTuristicos -> SGBD

Motivo: O GerenciadorPontosTuristicos precisa armazenar e recuperar informações sobre pontos turísticos. O SGBD fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre pontos turísticos sejam persistentes e acessíveis.
***
11. APIIntegracao -> Firewall

Motivo: A APIIntegracao precisa de proteção ao comunicar-se com serviços externos. O Firewall fornece segurança para as comunicações, protegendo os dados transmitidos e recebidos de possíveis ameaças.
***
12. SGBD-> Firewall

Motivo: O SGBD precisa de proteção para garantir que os dados armazenados estejam seguros. O Firewall protege os dados contra acessos não autorizados e outras ameaças de segurança.