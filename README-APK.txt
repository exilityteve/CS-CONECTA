CS BRASIL CONECTA — PROJETO ANDROID

Este pacote contém o projeto-fonte Android Studio com o protótipo web empacotado
dentro de um WebView. Ele ainda NÃO é um APK compilado.

COMO GERAR O APK:
1. Instale o Android Studio em um computador.
2. Abra o Android Studio e escolha "Open".
3. Selecione a pasta CSBrasilConecta_Android (a pasta que contém settings.gradle).
4. Aguarde a sincronização do Gradle e a instalação dos componentes Android solicitados.
5. No menu, escolha Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Ao concluir, clique em "locate" para encontrar o APK gerado.
7. Transfira o APK para o Android e instale. Talvez seja necessário permitir instalação
   de aplicativos dessa origem nas configurações do aparelho.

LOGIN DE DEMONSTRAÇÃO:
- Matrícula 1001: administrador
- Matrícula 2001: colaborador
- Qualquer senha nesta versão demonstrativa.

LIMITAÇÕES:
- O protótipo salva dados localmente no dispositivo/navegador.
- Não há servidor nem sincronização entre usuários/dispositivos.
- A tela de QR Code é demonstrativa; a leitura pela câmera ainda não foi implementada.
- Não use dados reais da CS Brasil. A publicação/uso corporativo exige aprovação de TI,
  autenticação real, banco de dados seguro, controles LGPD e validação operacional.

REQUISITOS:
- Android Studio atualizado.
- JDK compatível com Android Gradle Plugin 8.6.1.
- Android SDK Platform 35 (o Android Studio pode instalar durante a configuração).
