<img width="567" height="232" alt="image" src="https://github.com/user-attachments/assets/21004dcc-f311-4031-bf3c-fc89eeef9b55" />

## Aqui estão a bibliotecas utilizadas junto com as outras páginas que a página Main se interliga.

***


<img width="462" height="126" alt="image" src="https://github.com/user-attachments/assets/a762ab1e-4c1b-4d49-925f-6482c5c42289" />

## Função principal, faz o app rodar com materialapp.

***

<img width="663" height="673" alt="image" src="https://github.com/user-attachments/assets/d9ba424a-81cf-4d8a-8f5e-da0ebe395b68" />

## Botões que permitem a navegação interna do app. Essas são as funções voids e serão chamadas posteriormente.

***


<img width="365" height="53" alt="image" src="https://github.com/user-attachments/assets/e26537f7-6d4a-4f55-bf49-924ec73d2dd6" />

## SearchQuery, variável que vai receber o que o usuario escrever na barra de pesquisa; FocusNode() é a função de foco da search bar.


***


<img width="463" height="298" alt="image" src="https://github.com/user-attachments/assets/824431df-2912-47fb-806c-fee24192ef5a" />

## MainApp é o widget prinicipal, que recebe alterações durante sua execução (stateful), logo o mainappstate vai receber as variáveis que mudam;
## List <produtos> é da produtos.dart, sugestõesp é a classe de sugestões de produtos que aparecem quando voce pesquisa um produto na searchbar;
## Initstate é iniciado uma unica vez, enquanto o superinitstate chama a implementação da classe pai.
## Carregarprodutos é uma função que puxa os produtos do json (e sera chamada posteriormente).

***


<img width="669" height="167" alt="image" src="https://github.com/user-attachments/assets/1a91d4ff-2ff3-4e2f-8cda-8e8e5df358be" />

## A função retorna um Future<void> e é assíncrona e não devolve nenhum valor. O async permite usar await dentro dela.
## o JSON decode() Converte a string JSON em um objeto map.
## o setState(() {
##       produtos = (data as List).map((e) => Produto.fromJson(e)).toList();
##     }); -> Atualiza a variável produtos usando setStat e Atualiza a interface.


***
<img width="576" height="245" alt="image" src="https://github.com/user-attachments/assets/356088b9-3850-4aeb-9a83-91bdf907e1f0" />

## Aqui o aplicativo começa a tomar forma, junto com a appbar e o botão voltar (criado anteriormente).

***
<img width="717" height="622" alt="image" src="https://github.com/user-attachments/assets/b5808e3d-e427-494c-acc4-6a5f553565ee" />

## Função que da aparência e funcionalidade para appbar. Aqui:
## Atualiza a variável searchQuery;
## Filtra os produtos pela busca;
## Salva no sugestoesp;
## Limita as sugestões para no máximo 5 itens;
## Atualiza a interface com setState();
## O código mais embaixo é que muda a aparência da appbar.


***


<img width="857" height="667" alt="image" src="https://github.com/user-attachments/assets/1e8b62b8-67e4-444e-84e6-b68d2afa0986" />

## Aqui é o body que contém uma stack (usada para nao dar conflito com a barra de pesquisar)
## a "segunda appbar" com os botões de navegação interna é criada e os botões chamados.

***
## A searchbar sempre mostra a lista de sugestões quando o usuário digita algo e a lista de sugestões (produtos) não esta vazia.
## Essas sugestões aparecem dentro de um Positioned usando um ListView.builder.
## Cada item da lista é um ListTile mostrando o nome do produto.
## Quando o usuário toca em uma sugestão:
## 1. O teclado é fechado (unfocus());
## 2. O app navega para a página VendaPage, enviando para o produto selecionado;
## 3. a lista completa de produtos;
## 4. As sugestões são limpas (sugestoesp = []) para esconder o menu.

***
<img width="653" height="360" alt="image" src="https://github.com/user-attachments/assets/85f6c96a-7943-4d08-a333-ceb5d19e6c92" />

## Container que engloba o banner.

***
<img width="572" height="211" alt="image" src="https://github.com/user-attachments/assets/f4682c68-e6c3-48bd-a792-2a5fd6279bcc" />

## Texto "Mais Vendidos"

***

<img width="648" height="488" alt="image" src="https://github.com/user-attachments/assets/fef87afe-3ce7-480f-9dce-200421694426" />

## Cria a grid onde serão mostrados os produtos, e quando voce clica em um produto voce é redirecionado para a pagina de venda.


***


<img width="1189" height="636" alt="image" src="https://github.com/user-attachments/assets/dd43b2a4-3cd7-4c13-987b-deb384d22eec" />
<img width="1059" height="678" alt="image" src="https://github.com/user-attachments/assets/312e2a3f-c908-460b-b059-ca067dcd02a0" />

## CÓDIGO DO FOOTER.









***
