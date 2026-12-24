# Desenvolvimento

## Pré-requisitos

- Navegador moderno
- Git
- Editor de código, como VS Code
- Python opcional para servidor local

## Abrir o projeto

1. Clone o repositório.
2. Abra a pasta no VS Code.
3. Inicie um servidor local ou abra `index.html`.

Com Python:

```powershell
python -m http.server 8080
```

Com a extensão Live Server:

1. Clique com o botão direito em `index.html`.
2. Selecione **Open with Live Server**.

## Estrutura

Todo o código da aplicação está em `index.html`.

- CSS: bloco `<style>` no início do arquivo
- Dados: constantes JavaScript próximas ao bloco de aplicação
- Estado: seção `ESTADO E PERSISTÊNCIA`
- Renderização: funções `render*View()`
- Eventos: `bindViewEvents()`
- Inicialização: `renderApp()` no final

## Testes manuais

Antes de publicar, valide:

1. Navegação pelas quatro abas
2. Diagnóstico dos sete chakras
3. Seleção de cada duração de meditação
4. Timer em segundo plano da frequência padrão
5. Pause, resume e stop da meditação guiada e da frequência padrão
6. Tema claro e escuro
7. Exportação e importação JSON
8. Rituais da manhã e da noite
9. Salvamento e restauração do diário
10. Responsividade em celular e desktop
11. Tecla `Esc` em modais
12. Reprodução das gravações guiadas dos sete chakras
13. Reprodução em loop dos sete MP3 de frequência padrão e término no tempo escolhido pelo usuário

## Dados locais durante testes

Use as ferramentas do navegador para verificar:

- `chakra_sadhana_v2`
- `chakra_sadhana_theme`

Para reiniciar o estado da aplicação, remova `chakra_sadhana_v2` no DevTools e recarregue a página. O tema pode ser removido separadamente.

## Publicação no GitHub Pages

Não é necessário gerar arquivos de build.

1. Faça o commit e push no branch `main`.
2. Confirme que `index.html` está na raiz do repositório.
3. Em **Settings > Pages**, selecione `main` e `/ (root)`.
4. Aguarde o deploy.
5. Teste novamente a URL publicada.

Alterações no MP3 podem demorar alguns minutos para propagar via CDN/GitHub.

## Fluxo de contribuição

```text
issue -> branch -> alteração -> teste manual -> pull request -> revisão -> merge
```

Use uma branch curta e específica, por exemplo:

```text
feature/backup-improvements
fix/mobile-audio
docs/deployment-guide
```
