# Resultado e política de links

Código documentado `57179094f500dea3311c366f651c0a7de50658b9`. Requisitos: RN-0006, RN-0007.

## Finalidade

Apresentar conteúdo reconhecido e oferecer ações deliberadas sem executar protocolos perigosos.

## Atores

CodeResultScreen mostra texto selecionável e formato amigável; LinkPolicy decide se ação Abrir link pode aparecer.

## Pré-condições

Existe CodeOutcome Found ou NotFound. Texto do código não é considerado instrução da aplicação.

## Fluxo principal

Encontrado mostra texto integral, nome de formato e ações Copiar/Compartilhar. Apenas http ou https válidos recebem Abrir link; MainActivity revalida antes de ACTION_VIEW com CATEGORY_BROWSABLE.

## Validações

Política trim e comparação sem diferença de caso recusam espaços, javascript, intent, file e content. Protocolos recusados podem continuar como texto copiável.

## Alternativas e erros

NotFound oferece outra imagem e enquadrar no visor. Sem aplicativo de navegador disponível, runCatching evita falha da abertura.

## Permissões

Abertura só ocorre após toque explícito. Copiar usa clipboard; compartilhar usa seletor Android. Não se promete que destino HTTP é confiável ou seguro.

## Resultados

Nenhum link abre automaticamente. Rede e privacidade do navegador ou aplicativo escolhido ficam fora do processo offline deste app.

## Fontes e evidências

- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/domain/LinkPolicy.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/domain/LinkPolicy.kt)
- [app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/CodeResultScreen.kt](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/app/src/main/java/io/github/brunodossantosvaz/screenfakecam/ui/CodeResultScreen.kt)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/domain/LinkPolicyTest.kt:LinkPolicyTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
