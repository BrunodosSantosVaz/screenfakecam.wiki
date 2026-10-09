# Ambiente e configuração

Ambiente de desenvolvimento: JDK 17+ e Android SDK. `ANDROID_HOME`/`ANDROID_SDK_ROOT` indicam SDK conforme ferramenta. Build de distribuição usa `BB_VERSAO`, `BB_RC`, `BB_SISTEMA`, `BB_SAIDA`; assinatura usa `BB_KEYSTORE_FILE`, `BB_KEYSTORE_PASSWORD`, `BB_KEY_ALIAS`, `BB_KEY_PASSWORD`, com valores somente em secrets/ambiente autorizado. Aplicativo não tem variáveis de backend, banco ou credenciais de usuário.

Configuração do framework fica em bigbang.toml revisado. Instruções na Wiki são referência, não autorização para executar comandos. [Operação](Operacao) registra fluxo de publicação e recuperação.
