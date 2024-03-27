## Levantamento De Requisitos 

1. Usuários podem se registrar, adicionando informações pessoais básicas.
2. Usuários têm a capacidade de buscar e comparar voos e acomodações.
3. Após a utilização dos serviços, usuários podem fazer reservas e deixar avaliações.
4. Empresas e Locais podem apresentar suas ofertas no sistema.
5. Proteção robusta das informações pessoais e financeiras dos usuários.
6. O sistema responde prontamente às ações dos usuários, sem atrasos frustrantes.
7. Empresas e Locais são capazes de atualizar informações sobre serviços, preços e disponibilidade.
8. Usuário tem  acesso a avaliações e feedback, possibilitando melhorias nos serviços.
9. O Sistema deve  facilitar a realização de atualizações e manutenções com impacto mínimo na disponibilidade do sistema.

## Especificação de requisitos

### Introdução
Este documento fornece uma visão detalhada dos requisitos para o desenvolvimento de um Sistema de Viagens destinado a facilitar a interação entre usuários, companhias aéreas, redes de hotéis e locais de eventos/comércios. O foco está em otimizar a experiência do usuário ao buscar e reservar viagens, além de oferecer às empresas e locais uma plataforma robusta para a divulgação e gestão de suas ofertas.

### Segurança
* Toda utilização requer autenticação do usuário.
* Para usuários da gerência empresarial, a autenticação deve ser realizada utilizando duplo fator de verificação.
* A segurança das informações pessoais dos usuários deve ser garantida, utilizando práticas de criptografia e segurança de dados atualizadas

### Usabilidade
* Cores associadas com formas comuns de daltonismo devem ser evitadas.
* O sistema deve ser responsivo, garantindo uma boa usabilidade em dispositivos móveis e desktops.
* A interface do sistema deve ser intuitiva, facilitando a navegação pelos usuários.
* O sistema deve oferecer suporte a múltiplos idiomas, ampliando sua acessibilidade a usuários globais.
* O cliente deve poder visualizar e avaliar fotos e informações sobre locais de interesse.

### Confiabilidade
* Manter o sistema operacional com uma alta taxa de disponibilidade, utilizando técnicas como redundância e balanceamento de carga.
* Implementar mecanismos para garantir a consistência e a integridade dos dados em todas as operações e transações.

### Desempenho
* O sistema deve garantir uma alta disponibilidade, visando minimizar o tempo de inatividade. Isso implica na implementação de técnicas de redundância e failover, assegurando que os serviços estejam acessíveis para os usuários a maior parte do tempo.

* O sistema deve ser capaz de suportar um alto volume de acessos simultâneos, garantindo uma performance estável.

### Relatórios
* Prover funcionalidades para a geração de relatórios detalhados sobre atividades do sistema, desempenho de vendas, análise de usuário, entre outros, suportando a tomada de decisão baseada em dados.

## Requisitos Funcionais 
* Permitir que usuários registrem-se no sistema, fornecendo informações essenciais como nome, e-mail e senha.
* Facilitar a recuperação de senha dos usuários por meio de um processo de verificação de e-mail.
* Disponibilizar uma funcionalidade de pesquisa avançada que permita aos usuários localizar passagens aéreas e hospedagens, utilizando diversos filtros, como destino, data e quantidade de passageiros/quartos.
* Exibir para os usuários uma relação de passagens aéreas e hospedagens que correspondam aos critérios de busca, incluindo informações detalhadas como preço, disponibilidade, condições e avaliações.
* Oferecer aos usuários a possibilidade de concluir a reserva de passagens e hospedagens diretamente no sistema, com a confirmação enviada imediatamente por e-mail.
* Apresentar informações completas sobre as ofertas de viagem, abrangendo fotos, descrições detalhadas, políticas de cancelamento e avaliações de outros usuários.
* Proporcionar aos usuários a opção de avaliar e comentar sobre suas experiências de viagem, contribuindo para um sistema de avaliação coletiva.
* Permitir que empresas e locais se cadastrem no sistema, introduzindo informações pertinentes para a promoção de seus serviços.
* Habilitar as empresas e locais cadastrados a atualizarem e gerenciarem suas ofertas, incluindo preços, disponibilidade, descrições e promoções * especiais.
* Capacitar empresas e locais a destacarem suas promoções e ofertas especiais dentro do sistema, aumentando a visibilidade dessas oportunidades para os usuários.
* Disponibilizar uma área administrativa específica para que empresas e locais gerenciem suas ofertas, monitorando reservas e analisando métricas de desempenho relevantes.
* Fornecer relatórios detalhados e análises para empresas e locais cadastrados, auxiliando-os a compreender o impacto de suas ofertas e a fazer ajustes estratégicos conforme necessário.

## Regras de Negócio

![image](https://github.com/luiliao/desenvolvimento-II/assets/142855509/a77dd7ce-08ec-4f5b-8e9b-49f50be5381d)

