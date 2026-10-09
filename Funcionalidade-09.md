# Build, contratos e distribuição

Código documentado `57179094f500dea3311c366f651c0a7de50658b9`. Requisitos: RF-ENTREGA.

## Finalidade

Compilar aplicativo Android e produzir APK assinado verificável a partir de uma única versão do projeto.

## Atores

Gradle Wrapper e AGP montam Kotlin/Compose; empacotador Android e CI preparam assinatura e pacote; dono autoriza publicação.

## Pré-condições

JDK 17+, Android SDK e versões fixadas em libs.versions.toml/wrapper. minSdk 26, targetSdk 36, compileSdk 37; version.properties contém versão.

## Fluxo principal

Gradle compila, executa lint/ktlint, unidades, aceites e Kover; assembleRelease reduz código e recursos. packaging/android/build.sh exige ambiente de assinatura e gera artefato no BB_SAIDA; framework verifica hash e SBOM.

## Validações

Lock estrito app/gradle.lockfile fixa dependências de release e artefatos Maven. applicationId e namespace identificam app; versão e versionCode são derivados de uma fonte. Assinatura nunca é versionada.

## Alternativas e erros

Falta de SDK, segredo, lock compatível ou retorno válido interrompe build. A atualização não recompila nem sobrescreve APK v0.3.2; preservar binário evita uma release desnecessária.

## Permissões

Keystore e senhas vêm de secrets explícitos da CI; só automações autorizadas publicam. Permissões do manifest permanecem sem câmera/internet/armazenamento amplo.

## Resultados

Produção usa APK v0.3.2 assinado com SHA-256 publicado. Tests de lock, arquitetura, cobertura e ícone continuam ativos; ensaio físico completo e custódia externa do keystore não são afirmados.

## Fontes e evidências

- [app/build.gradle.kts](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/app/build.gradle.kts)
- [app/gradle.lockfile](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/app/gradle.lockfile)
- [app/proguard-rules.pro](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/app/proguard-rules.pro)
- [build.gradle.kts](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/build.gradle.kts)
- [gradle.properties](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/gradle.properties)
- [gradle/libs.versions.toml](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/gradle/libs.versions.toml)
- [gradle/wrapper/gradle-wrapper.jar](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/gradle/wrapper/gradle-wrapper.jar)
- [gradle/wrapper/gradle-wrapper.properties](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/gradle/wrapper/gradle-wrapper.properties)
- [gradlew](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/gradlew)
- [gradlew.bat](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/gradlew.bat)
- [packaging/android/build.sh](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/packaging/android/build.sh)
- [settings.gradle.kts](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/settings.gradle.kts)
- [version.properties](https://github.com/BrunodosSantosVaz/screenfakecam/blob/57179094f500dea3311c366f651c0a7de50658b9/version.properties)
- Cenário existente `app/src/test/java/io/github/brunodossantosvaz/screenfakecam/infrastructure/ReleaseDependencyLockTest.kt:ReleaseDependencyLockTest`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
