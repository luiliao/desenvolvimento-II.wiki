
***
![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/ddcf8863-9f15-4f25-b73c-08d124bb8869)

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

Motivo: O GerenciadorPassagens precisa obter dados atualizados de passagens de companhias aéreas externas. A APIIntegracao facilita essa comunicação com APIs externas, permitindo que o GestorPassagens receba informações atualizadas sobre passagens aéreas.
***
6. GerenciadorPassagens -> BaseDados (SGBD)

Motivo: O GerenciadorPassagens precisa armazenar e recuperar informações de passagens. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre passagens sejam persistentes e acessíveis.
***
7. GerenciadorHospedagem -> APIIntegracao

Motivo: O GerenciadorHospedagem precisa obter dados atualizados de hospedagem de redes de hotéis externas. A APIIntegracao facilita essa comunicação com APIs externas, permitindo que o GestorHospedagem receba informações atualizadas sobre hospedagem.
***
8. GerenciadorHospedagem -> BaseDados (SGBD)

Motivo: O GerenciadorHospedagem precisa armazenar e recuperar informações de hospedagem. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre hospedagem sejam persistentes e acessíveis.
***
9. GerenciadorEventos -> BaseDados (SGBD)

Motivo: O GerenciadorEventos precisa armazenar e recuperar informações sobre eventos locais. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre eventos sejam persistentes e acessíveis.
***
10. GerenciadorPontosTuristicos -> BaseDados (SGBD)

Motivo: O GerenciadorPontosTuristicos precisa armazenar e recuperar informações sobre pontos turísticos. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre pontos turísticos sejam persistentes e acessíveis.
***
11. APIIntegracao -> Firewall

Motivo: A APIIntegracao precisa de proteção ao comunicar-se com serviços externos. O Firewall fornece segurança para as comunicações, protegendo os dados transmitidos e recebidos de possíveis ameaças.
***
12. BaseDados (SGBD) -> Firewall

Motivo: O BaseDados (SGBD) precisa de proteção para garantir que os dados armazenados estejam seguros. O Firewall protege os dados contra acessos não autorizados e outras ameaças de segurança.