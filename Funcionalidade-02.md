# Enquadramento, zoom e arraste

Código documentado `57179094f500dea3311c366f651c0a7de50658b9`. Requisitos: RN-0001, RN-0002, RN-0004.

## Finalidade

Determinar geometricamente o que o visor mostra e qual região será exportada ou lida.

## Atores

Framing é domínio puro; interface informa dimensões e gestos; obturador e leitor consomem visibleRegion.

## Pré-condições

Dimensões positivas de imagem e visor. Zoom inicial um, centro alinhado e estado imutável.

## Fluxo principal

fitScale usa menor razão entre larguras e alturas. withZoom limita entre 1× e 4×; draggedBy desloca e limita bordas. visibleRegion converte janela em pixels da imagem com arredondamento e recorte.

## Validações

Zoom permanece no intervalo e offset nunca ultrapassa excedente real da imagem. visibleRegion garante largura e altura positivas dentro do bitmap.

## Alternativas e erros

Imagem estreita só arrasta no eixo que excede o visor. Reduzir zoom corrige posição; bandas vazias de letterbox não integram a região exportada.

## Permissões

Não manipula arquivo, rede ou permissões. Operações mudam apenas o enquadramento da imagem selecionada.

## Resultados

Retorna região exata do bitmap decodificado, sem filtros, rotação manual ou edição destrutiva da fonte.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/domain/Framing.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/domain/Framing.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/domain/FramingTest.kt:zoomStaysBetweenOneAndFour`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
