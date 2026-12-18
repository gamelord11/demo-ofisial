# A Casa Sombria — Android

Este repositório contém o jogo web original empacotado para Android com Capacitor.

## Gerar o APK pelo GitHub

1. Crie um repositório no GitHub.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório (incluindo `www/`, `package.json`, `package-lock.json`, `capacitor.config.json` e `.github/`).
3. Abra a aba **Actions** e selecione **Gerar APK Android**.
4. Clique em **Run workflow** (ou aguarde a execução automática após enviar para `main`/`master`).
5. Quando terminar com sucesso, abra a execução e baixe o artefato **A-Casa-Sombria-APK**. Dentro dele estará `app-debug.apk`.

O APK gerado é de teste/instalação direta (debug), não é um APK assinado para publicação na Play Store.

## Desenvolvimento local

Requer Node.js 20+, Java 21 e Android SDK. Execute:

```bash
npm ci
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

O jogo original e seus arquivos ficam em `www/`; mantenha as pastas `audio`, `img`, `lib`, `2d` e `3d` juntas para não quebrar os caminhos relativos.
