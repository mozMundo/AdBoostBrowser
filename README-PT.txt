ADBOOST BROWSER — versão inicial 0.1.0

O que já existe:
- Aplicação Android com WebView.
- Barra de endereço/pesquisa.
- Navegação para trás.
- JavaScript e DOM Storage para compatibilidade web.
- Cookies ativados, incluindo cookies de terceiros, para fluxos que deles dependem.
- Diagnóstico básico de carregamento e erros JavaScript.

Importante:
Esta versão NÃO força a criação de anúncios, não gera impressões artificiais,
não clica em anúncios e não contorna regras/consentimento das redes publicitárias.
Ela apenas oferece uma base de navegador compatível. A presença de anúncios depende
do website, inventário, região, consentimento e políticas da rede.

Como abrir:
1. Instala um IDE Android no telemóvel que suporte projetos Gradle/Kotlin.
2. Extrai este ZIP para uma pasta.
3. Abre a pasta raiz (a que contém settings.gradle) no IDE.
4. Aguarda a sincronização do Gradle e instala os componentes SDK pedidos.
5. Executa o projeto no dispositivo.

Configuração:
- package: com.adboost.browser
- minSdk: 24
- compileSdk: 35
- Android Gradle Plugin: 8.7.3
- Kotlin Android plugin: 2.0.21

A versão Windows será um alvo separado; este projeto é a base Android.
