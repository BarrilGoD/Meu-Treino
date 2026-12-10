# Meu Treino — gerar o APK

O GitHub compila o APK de graça, você não precisa instalar nada no computador.

## 1. Subir o projeto no GitHub
1. Crie uma conta em github.com (se ainda não tiver).
2. Toque em **New repository**, dê o nome `meu-treino` e deixe **Private**. Não marque "Add a README".
3. Na página do repositório vazio, toque em **uploading an existing file**.
4. Descompacte o zip e arraste **todo o conteúdo da pasta** (inclusive a pasta `.github`, `keystore`, `www` e `assets`).
   - Pasta que começa com ponto (`.github`) fica oculta em alguns sistemas. Ative "mostrar arquivos ocultos".
   - Se o upload pelo navegador ignorar a `.github`, use o GitHub Desktop ou `git push`.
5. Toque em **Commit changes**.

## 2. Gerar o APK
1. Abra a aba **Actions** do repositório. O build começa sozinho (ou toque em **Gerar APK → Run workflow**).
2. Espere uns 5 a 10 minutos até aparecer o ✔ verde.
3. Abra a execução e, no fim da página, em **Artifacts**, baixe **MeuTreino-apk** (vem num .zip com o `app-debug.apk`).

## 3. Instalar no celular
1. Passe o `.apk` para o celular (ou baixe direto por ele).
2. Abra o arquivo. Se pedir, permita **instalar apps de fontes desconhecidas** para o app que você usou (Chrome, Arquivos...).
3. Instale e abra o **Meu Treino**.

## Seus dados
- Tudo fica salvo dentro do app, no celular.
- **Desinstalar o app ou limpar os dados dele apaga tudo.** Antes de fazer isso, use **Exportar backup** (aba Treino).
- Para trazer os dados do HTML antigo, use o `treino-exportar-backup.html` e depois **Importar backup** no app.

## Atualizar o app depois
Troque o arquivo `www/index.html` no GitHub e faça commit. O build roda de novo e gera um APK novo.
Instale por cima do antigo: seus dados continuam, porque todo build usa a mesma chave de assinatura (`keystore/debug.keystore`).
Não apague essa pasta, senão o Android vai exigir desinstalar o app antes de atualizar.
