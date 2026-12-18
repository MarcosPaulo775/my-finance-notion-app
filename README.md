# My Finance Notion App

Aplicativo pessoal de finanças em **Flutter para Android**, usando o **Notion** como armazenamento e sem servidor próprio.

> **Status:** em desenvolvimento. Ainda não há APK nem versão estável publicada.

## Documentação

- [Site de documentação](https://marcospaulo775.github.io/my-finance-notion-app/)
- [Como obter o token e conectar o Notion](https://marcospaulo775.github.io/my-finance-notion-app/guia-notion.html)
- [Releases](https://github.com/MarcosPaulo775/my-finance-notion-app/releases): os APKs serão publicados aqui quando estiverem prontos.

## Estrutura

- `docs/`: site estático publicado no GitHub Pages.
- `.github/workflows/pages.yml`: publicação automática da documentação.
- O código Flutter será adicionado durante a implementação.

## Desenvolvimento

Depois que a base Flutter estiver disponível:

```sh
flutter pub get
flutter analyze
flutter test
```

Não versione tokens, chaves de assinatura, dados financeiros ou configurações privadas. Consulte [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

Distribuído sob a [licença MIT](LICENSE).
