<img width="567" height="232" alt="image" src="https://github.com/user-attachments/assets/21004dcc-f311-4031-bf3c-fc89eeef9b55" />
Aqui estão a bibliotecas utilizadas junto com as outras páginas que a página Main se interliga.


***


<img width="462" height="126" alt="image" src="https://github.com/user-attachments/assets/a762ab1e-4c1b-4d49-925f-6482c5c42289" />
Função principal, faz o app rodar com materialapp.

<img width="663" height="673" alt="image" src="https://github.com/user-attachments/assets/d9ba424a-81cf-4d8a-8f5e-da0ebe395b68" />
Botões que permitem a navegação interna do app. Essas são as funções voids e serão chamadas posteriormente.

<img width="365" height="53" alt="image" src="https://github.com/user-attachments/assets/e26537f7-6d4a-4f55-bf49-924ec73d2dd6" />

SearchQuery, variável que vai receber o que o usuario escrever na barra de pesquisa; FocusNode() é a função de foco da search bar.

<img width="463" height="298" alt="image" src="https://github.com/user-attachments/assets/824431df-2912-47fb-806c-fee24192ef5a" />
MainApp é o widget prinicipal, que recebe alterações durante sua execução (stateful), logo o mainappstate vai receber as variáveis que mudam;
List <produtos> é da produtos.dart, sugestõesp é a classe de sugestões de produtos que aparecem quando voce pesquisa um produto na searchbar;
Initstate é iniciado uma unica vez, enquanto o superinitstate chama a implementação da classe pai.
carregarprodutos é uma função que puxa os produtos do json (e sera chamada posteriormente).




***
