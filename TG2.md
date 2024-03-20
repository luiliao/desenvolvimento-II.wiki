# Modelo de Domínio:

## 1. Realize a modelagem de domínio para o projeto;
## 2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;

![Captura de tela 2024-03-19 202421](https://github.com/luiliao/desenvolvimento-II/assets/142855509/9cd0ce2e-7680-4f7e-9fdc-b21d85b2820d)

## 3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;

No centro desse sistema, temos o usuário, com suas informações básicas como nome, email e telefone, funcionando como o núcleo para a interação com as outras partes do sistema. Eles podem ligar-se a empresas e navegar por catálogos de locais, indicando que o sistema permite uma experiência personalizada de busca e organização de informações.
A entidade Empresa, que tem contatos básicos como telefone e email,é o provedor dos hoteis e voos listados. Uma empresa pode oferecer uma variedade de hoteis, que são detalhados pelo seu preço, disponibilidade, endereço e avaliação – informações cruciais para quem está planejando onde ficar.
O Hotel está ligado à Empresa numa relação recíproca, onde um hotel pode aparecer sob várias empresas e uma empresa pode representar vários hoteis. Onde são aprensentadas diferentes ofertas de hospedagem, que são exibidas ao usuário.
 CatálogosLocais, que sugere um recurso onde os usuários podem consultar diferentes coleções de locais,  para planejar passeios ou descobrir novos destinos. Cada catálogo é uma compilação de Locais, que são descritos com detalhes como endereço e horários de funcionamento na entidade DescriçãoLocais. Isso separa a identificação de um local das suas informações operacionais e descritivas.
A TabelaVoos, é um repositório de voos disponíveis, com preços e datas, que integra-se ao perfil da empresa ou às opções disponíveis para o usuário.

## Prototipação:

https://www.figma.com/file/p7LhnwQOX4AqadV95TZv4e/TG2?type=whiteboard&node-id=0%3A1&t=RxsmtajaUayW6EsG-1

## 4. Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.

Página Inicial: tem objetivo de direcionar o usuário para as demais páginas disponíveis.
Página de Pesquisa: direciona o usuário para as páginas de hotel, voos, locais de acordo com o país/cidade escolhida;
Páginas específicas(hotéis, tabela de voo e passeios): apresenta informações do país/cidade de acordo com as especificações do usuário;
Páginas Generalizadas(hotéis, tabela de voo e passeios): apresenta sugestões generalizadas (sem local específico) para o usuário;
