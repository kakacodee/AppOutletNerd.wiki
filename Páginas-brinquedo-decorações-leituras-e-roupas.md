## Todo o código explicado anteriormente (footer, appbars, searchabars e etc) são reutilizados nas páginas das categorias.

<img width="1016" height="710" alt="image" src="https://github.com/user-attachments/assets/2a5266f4-5065-48f1-a02e-7cacf65737c2" />

## Aqui Mostra a Grid dinâmica exibindo todos os produtos da categoria escolhida, junto com o botao de navegação interna para cada produto.

***

## ShrinkWrap: True -> faz o grid só usar o espaço necessário;

***

## NeverScrollableScrollPhysics() -> Desabilita o scroll do grid;

***

## SliverGridDelegateWithFixedCrossAxisCount -> Define: crossAxisCount: 3 → 3 colunas
## mainAxisSpacing e crossAxisSpacing -> espaços entre os cards;
## childAspectRatio: 0.7 -> controla o formato dos itens (altura > largura);

***

## itemCount: min(produtos.length, 9) -> mostra no máximo 9 produtos (produtos esses da classe produtos)

***

<img width="882" height="421" alt="image" src="https://github.com/user-attachments/assets/55f3b779-5135-4bbe-81da-6326630b09dc" />

## Quando o usuário toca no produto -> Ele é levado para a tela VendaPage, e o produto selecionado é enviado como parâmetro.

***

<img width="953" height="433" alt="image" src="https://github.com/user-attachments/assets/fd61afff-97f1-4834-85fd-2c05d1e7ecd4" />

## Aqui cada um dos 9 elementos presente no grid recebe imagem, nome e preço direto das classes/json

***

<img width="842" height="525" alt="image" src="https://github.com/user-attachments/assets/a55c460b-07af-4cbb-86c4-c101f9d620ad" />

## Aqui ja utilizamos das classes e JSON para preparar a pagina de vendas de acordo com o produto escolhido.

