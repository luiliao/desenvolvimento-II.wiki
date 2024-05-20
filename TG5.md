
***
![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/ddcf8863-9f15-4f25-b73c-08d124bb8869)

## Resumo das Conexões
InterfaceUsuario -> GestorPassagens:
Motivo: Obter e exibir informações sobre passagens aéreas para os usuários.

***

InterfaceUsuario -> GestorHospedagem:
Motivo: Obter e exibir informações sobre hospedagem para os usuários.
***
InterfaceUsuario -> GestorEventos:
Motivo: Obter e exibir informações sobre eventos locais para os usuários.
***
InterfaceUsuario -> GestorPontosTuristicos:
Motivo: Obter e exibir informações sobre pontos turísticos para os usuários.
***
GestorPassagens -> APIIntegracao:
Motivo: Obter dados atualizados de passagens aéreas de APIs externas.
***
GestorPassagens -> BaseDados (SGBD):
Motivo: Armazenar e recuperar informações sobre passagens.
***
GestorHospedagem -> APIIntegracao:
Motivo: Obter dados atualizados de hospedagem de APIs externas.
***
GestorHospedagem -> BaseDados (SGBD):
Motivo: Armazenar e recuperar informações sobre hospedagem.
***
GestorEventos -> BaseDados (SGBD):
Motivo: Armazenar e recuperar informações sobre eventos locais.
***
GestorPontosTuristicos -> BaseDados (SGBD):
Motivo: Armazenar e recuperar informações sobre pontos turísticos.
***
APIIntegracao -> Firewall:
Motivo: Proteger comunicações externas com serviços de APIs.
***
BaseDados (SGBD) -> Firewall:
Motivo: Proteger os dados armazenados contra acessos não autorizados e ameaças de segurança.