
***
![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/ddcf8863-9f15-4f25-b73c-08d124bb8869)

## Resumo das Conexões
1. InterfaceUsuario -> GestorPassagens

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre passagens aéreas. O GestorPassagens gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba opções de passagens disponíveis, preços, e detalhes relevantes para os usuários.
***

2. InterfaceUsuario -> GestorHospedagem

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre hospedagem. O GestorHospedagem gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba opções de hospedagem disponíveis, preços, e detalhes relevantes para os usuários.

***
3. InterfaceUsuario -> GestorEventos

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre eventos locais. O GestorEventos gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba informações sobre eventos que ocorrerão durante a estadia do usuário.

***
4. InterfaceUsuario -> GestorPontosTuristicos

Motivo: A InterfaceUsuario precisa fornecer aos usuários informações sobre pontos turísticos. O GestorPontosTuristicos gerencia e fornece esses dados, permitindo que a InterfaceUsuario exiba informações sobre pontos turísticos famosos e escondidos.
***
5. GestorPassagens -> APIIntegracao

Motivo: O GestorPassagens precisa obter dados atualizados de passagens de companhias aéreas externas. A APIIntegracao facilita essa comunicação com APIs externas, permitindo que o GestorPassagens receba informações atualizadas sobre passagens aéreas.
***
6. GestorPassagens -> BaseDados (SGBD)

Motivo: O GestorPassagens precisa armazenar e recuperar informações de passagens. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre passagens sejam persistentes e acessíveis.
***
7. GestorHospedagem -> APIIntegracao

Motivo: O GestorHospedagem precisa obter dados atualizados de hospedagem de redes de hotéis externas. A APIIntegracao facilita essa comunicação com APIs externas, permitindo que o GestorHospedagem receba informações atualizadas sobre hospedagem.
***
8. GestorHospedagem -> BaseDados (SGBD)

Motivo: O GestorHospedagem precisa armazenar e recuperar informações de hospedagem. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre hospedagem sejam persistentes e acessíveis.
***
9. GestorEventos -> BaseDados (SGBD)

Motivo: O GestorEventos precisa armazenar e recuperar informações sobre eventos locais. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre eventos sejam persistentes e acessíveis.
***
10. GestorPontosTuristicos -> BaseDados (SGBD)

Motivo: O GestorPontosTuristicos precisa armazenar e recuperar informações sobre pontos turísticos. O BaseDados (SGBD) fornece os serviços necessários para armazenamento e recuperação de dados, garantindo que as informações sobre pontos turísticos sejam persistentes e acessíveis.
***
11. APIIntegracao -> Firewall

Motivo: A APIIntegracao precisa de proteção ao comunicar-se com serviços externos. O Firewall fornece segurança para as comunicações, protegendo os dados transmitidos e recebidos de possíveis ameaças.
***
12. BaseDados (SGBD) -> Firewall

Motivo: O BaseDados (SGBD) precisa de proteção para garantir que os dados armazenados estejam seguros. O Firewall protege os dados contra acessos não autorizados e outras ameaças de segurança.