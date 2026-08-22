# IOS LAUNCHER — Projeto Android Nativo (Kotlin)

## O que já está pronto
- Tela de **Permissões** (primeira tela ao abrir), com todos os itens do app de referência:
  Câmera, Estado do telefone, Armazenamento, Acesso a notificações, Exibir sobre outros apps,
  Acessibilidade, Launcher padrão.
- Tela **Home**: relógio, grid de apps (5 colunas) e dock inferior — só aparecem apps com ícone
  real (sem "bagunça" de componentes internos do sistema).
- **Biblioteca de Apps** com busca em tempo real.
- Manifest já configurado com `category HOME` para o app poder virar o launcher padrão do Android.
- Serviços base (stub, sem coleta de dados) para acessibilidade e notificações, prontos pra você
  expandir com Dynamic Island / Control Center / Assistive Touch quando quiser.

## Opção A — Com um computador (Android Studio)
1. Baixe e instale o **Android Studio** (gratuito): https://developer.android.com/studio
2. Abra o Android Studio → **Open** → selecione a pasta `IOSLauncher`.
3. Deixe o Android Studio sincronizar o Gradle (baixa tudo automaticamente na primeira abertura).
4. Para testar: conecte um celular Android (ou use um emulador) e clique em **Run ▶**.
5. Para gerar o APK final: **Build → Generate Signed App Bundle / APK**, crie sua chave de
   assinatura (keystore) e siga o assistente.

## Opção B — 100% pelo celular, usando GitHub Actions
Esse projeto já vem com `.github/workflows/build.yml`, que faz o GitHub compilar o APK
sozinho, na nuvem. Você só precisa subir os arquivos, sem instalar nada.

1. **Crie uma conta grátis** em https://github.com (pelo navegador do celular).
2. Toque no **+** no canto superior direito → **New repository**. Dê um nome, ex: `ios-launcher`.
   Marque como **Private** se quiser (opcional) e crie.
3. Na página do repositório recém-criado, toque em **uploading an existing file** (ou
   "Add file" → "Upload files").
4. Extraia o `IOSLauncher.zip` no seu celular primeiro (use um app de arquivos como o "Files by
   Google", que tem opção de "Extrair"/"Descompactar").
5. Selecione **todos os arquivos e pastas** extraídos (incluindo a pasta `.github`) e envie pelo
   uploader do GitHub. Se o navegador não deixar selecionar pastas de uma vez, envie por partes
   (primeiro os arquivos da raiz, depois entre em cada pasta e envie o conteúdo dela, mantendo os
   mesmos nomes de pasta) — é mais chato, mas funciona.
6. Depois do upload, vá na aba **Actions** do repositório. Um build já deve estar rodando
   automaticamente (ou toque em **Run workflow** se não iniciar sozinho).
7. Aguarde o ícone ficar verde (geralmente 3-6 minutos). Toque no build concluído → role até
   **Artifacts** → baixe **IOSLauncher-debug-apk**. Ele vem como `.zip`; extraia e dentro está o
   `app-debug.apk`.
8. Transfira/abra esse `.apk` no celular e instale (pode precisar permitir "instalar de fontes
   desconhecidas" nas configurações do Android).

> Esse APK gerado pelo workflow é de **debug** (bom pra testar). Pra publicar na Play Store,
> você vai precisar de um APK/AAB **assinado com sua própria chave** — isso o GitHub Actions
> também pode fazer, mas exige configurar uma chave de assinatura como "secret" no repositório.
> Se quiser seguir esse caminho até a publicação, me avise que eu preparo o passo a passo disso
> também.

## Antes de publicar na Play Store — pontos de atenção
- **Nome e marca**: usar "iOS" no nome/ícone pode esbarrar em política de marca registrada da
  Apple. Apps semelhantes na Play Store usam nomes como "Launcher OS" para reduzir esse risco;
  vale considerar um nome próprio (ex: algo ligado à sua marca) em vez de "IOS LAUNCHER" literal.
- **Permissões sensíveis**: Câmera, Estado do telefone e Acessibilidade são permissões que o
  Google revisa com mais rigor. Você precisará preencher o formulário de declaração de uso
  dessas permissões no Play Console e ter uma política de privacidade publicada, mesmo não
  coletando dados.
- **Accessibility Service**: o Google exige uma justificativa clara de uso (vídeo/descrição) —
  hoje o serviço está vazio/inofensivo, então declare o uso real que você implementar.
- Nenhuma dessas permissões é ilegal ou "hack" — são as mesmas usadas por launchers legítimos
  publicados aos milhões na Play Store, contanto que a finalidade declarada bata com o uso real.

## Próximos passos que posso ajudar a implementar
- Múltiplas páginas de Home (swipe entre telas, tipo iOS).
- Widgets (relógio, clima).
- Control Center (atalhos deslizando do canto superior).
- Assistive Touch (bolha flutuante usando `SYSTEM_ALERT_WINDOW`).
- Wallpapers com preview e crop.
- Tela de bloqueio customizada.

É só pedir qual dessas você quer que eu monte em seguida.
