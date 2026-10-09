# Captura e gravação de foto

Código documentado `84dad435d16e169d16721bec724ca3ac1c6c3069`. Requisitos: RN-0003, RN-0004, RN-0005.

## Finalidade

Salvar uma nova foto do enquadramento somente após pressionar o obturador.

## Atores

Shutter calcula região; PhotoStore grava; pessoa confirma destino no sistema quando necessário.

## Pré-condições

Imagem e framing disponíveis; destino URI autorizado no Android 8/9, ou MediaStore no Android 10 ou superior.

## Fluxo principal

press pede visibleRegion e save recorta bitmap, comprime JPEG com qualidade 92. Android 10+ insere em Pictures/ScreenFakeCam com IS_PENDING, escreve e libera item. Android 8/9 usa CreateDocument image/jpeg.

## Validações

Recorte é limitado à imagem. Stream inexistente ou compressão falha reprova gravação. Nome usa data e hora ScreenFakeCam_yyyyMMdd_HHmmss.jpg.

## Alternativas e erros

Falha retorna null; inserção parcial em MediaStore é excluída. Cancelar Save As não grava. O arquivo original não recebe escrita.

## Permissões

Não requer permissão ampla de armazenamento. URI do destino é escolhida pela pessoa ou criada via MediaStore para a nova foto.

## Resultados

Retorna SavedPhoto com URI e dimensões. Exporta região do bitmap já amostrado; não captura câmera real, não intercepta outros aplicativos e não registra ACTION_IMAGE_CAPTURE.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/application/Shutter.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/application/Shutter.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPhotoStore.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/84dad435d16e169d16721bec724ca3ac1c6c3069/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPhotoStore.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/AndroidPhotoStoreTest.kt:savesTheRegionAsANewJpegWhereTheUserChose`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
