# Trabalho Prático: OLZ

***

## Estrutura do Projeto
***

Desenvolva uma aplicação em C++ para gestão de um _site_ de compra e venda de artigos usados. A aplicação deve
permitir gerir utilizadores, anúncios de produtos e concretização de compras/vendas.

Qualquer pessoa se pode registar no _site_ OLZ como utilizador, fornecendo o seu endereço de _email_ (que funciona
como _login_), nome, número de contacto (telemóvel) e localização (freguesia, concelho e distrito). Cada utilizador
pode anunciar produtos para compra/venda. No anúncio, o anunciante especifica um título, uma categoria do
produto, uma descrição e zero ou mais imagens. O anunciante especifica ainda quais dos seus dados pessoais quer
que sejam visíveis em pesquisas no _site_: _email_, nome e/ou telemóvel. Ao anúncio fica associado um identificador
único e uma data de criação. Um anúncio de venda inclui ainda um estado do produto (“novo”, “usando como
novo”, “funcional” ou “para peças”), o preço pretendido e uma indicação da possibilidade de negociação do
preço. Um anúncio de compra pode incluir uma referência a um anúncio de venda do mesmo anunciante,
alertando os visitantes do _site_ para o facto de o anunciante aceitar uma troca.

Qualquer pessoa (registada ou não) pode pesquisar anúncios no _site_, segundo diferentes critérios: por categoria,
por localização do anunciante, por palavras-chave e/ou por preço aproximado. Cada anúncio (de compra ou de
venda) tem associado um número de visualizações, isto é, o número de vezes que alguém “clicou” no anúncio
depois de este aparecer numa listagem. O contacto entre a pessoa interessada em vender/comprar e o anunciante
pode ser efetuado pelo _site_ (em particular nos casos em que o anunciante optou por não tornar públicos os seus
dados pessoais), deixando uma mensagem e contacto, dados que serão enviados por _email_ ao anunciante. Este
tipo de contactos deve ficar associado ao anúncio em causa. Concretizado o negócio, pede-se ao anunciante que
indique o montante da venda/compra e a data, deixando o anúncio de aparecer em pesquisas. O anunciante pode
também optar por remover o anúncio.

Alguns requisitos obrigatórios são (pode e deve incluir outros que considere relevantes):
* Manutenção de utilizadores
* Manutenção de anúncios
* Manutenção de contactos
* Associar anúncios a utilizadores
* … e outras associações que julgue necessárias

A aplicação deve permitir registar e gerir utilizadores, anúncios e contactos.

Sugere-se como entidades a implementar: Utilizador, Anuncio, Contacto, entre outras que julgue necessárias
(considerar hierarquia de classes).

Usando **_estruturas de dados lineares_**, deve implementar:
* Manutenção do conjunto de utilizadores
* Manutenção do conjunto de anúncios
* Manutenção do conjunto de contactos
* Listagens várias (totais ou parciais com critérios a definir pelo utilizador, com possível ordenação)
de, por exemplo:
  * utilizadores
  * anúncios (por utilizador, por tipo, por categoria, …)
  * negócios concretizados (por utilizador, por tipo, por categoria, …)
  * ...

_Notas:_
1. Por “manutenção de dados” entende-se as operações básicas CRUD (Create, Read, Update, Delete) 
2. O trabalho deve respeitar o que está descrito em “Notas relativas à implementação” no texto relativo aos
“Enunciados e instruções” da parte 1 do trabalho prático.