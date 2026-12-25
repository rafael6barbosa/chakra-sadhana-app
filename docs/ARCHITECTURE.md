# Arquitetura

## Visão geral

O Chakra Sadhana é uma SPA estática baseada em um único arquivo HTML. A interface, estilos e lógica JavaScript são carregados por `index.html`; os sete arquivos MP3 ficam em `files/`.

```text
Navegador
  ├── index.html
  │   ├── HTML da aplicação
  │   ├── CSS em :root e classes
  │   ├── catálogo e templates
  │   └── lógica JavaScript
  ├── localStorage
  └── arquivos MP3 no GitHub
```

## Navegação

A navegação usa quatro abas controladas pelo estado `currentTab`:

- `home`
- `chakras`
- `journey`
- `meditation`

O estado determina a aba ativa e a função de renderização chamada por `renderApp()`.

## Renderização

As principais funções de renderização são:

- `renderHomeView()`
- `renderChakrasView()`
- `renderJourneyView()`
- `renderMeditationView()`

Após alterar o HTML da aba ativa, `bindViewEvents()` conecta os eventos dos componentes. O pipeline adaptativo ajusta a densidade visual para a análise do conteúdo e do tamanho da tela.

## Estado

O estado padrão é criado por `createDefaultState()`. Ele é carregado por `loadState()` e persistido por `saveState()` na chave:

```text
chakra_sadhana_v2
```

As áreas principais são:

- aba atual e subabas
- desafio ativo e dias concluídos
- estado dos sete chakras
- rituais realizados
- sessões e minutos
- entradas do diário
- resultados do diagnóstico
- configurações locais

Se `localStorage` estiver indisponível, o estado é mantido em memória durante a sessão.

## Tema

O tema inicial é aplicado no `<head>` antes da primeira pintura. Sem preferência salva, a primeira visita começa no tema escuro. `themeManager` sincroniza o tema, o ícone SVG do botão e a meta `theme-color`; a escolha manual continua salva separadamente.

A preferência é salva separadamente em:

```text
chakra_sadhana_theme
```

## Áudio

Há dois grupos principais de áudio:

1. Paisagens sonoras e tons pontuais reproduzidos pelo `audioEngine`, usando HTML Audio ou Web Audio quando aplicável.
2. Gravações da meditação:
   - `CHAKRA_RECORDINGS`: áudio guiado específico de cada chakra.
   - `CHAKRA_FREQUENCY_TRACKS`: MP3 de frequência correspondente a cada chakra, hospedado na pasta `files/` do repositório.

A meditação guiada usa o arquivo correspondente ao chakra selecionado. A frequência padrão usa o MP3 correspondente com `loop = true` e segue a duração escolhida pelo usuário; não há mais geração de frequência padrão por osciladores no player de meditação.

O Chakra Raiz começa em 396 Hz com 9 minutos selecionados; os outros tempos continuam disponíveis. A escala Solfeggio permanece fixa entre 396 e 963 Hz, de acordo com o chakra selecionado. O player mantém controles para pausa, retomada, reinício, conclusão com registro e fechamento, sem alterar o formato de sessão salvo.

As reflexões ficam no bloco bilingue `REFLECTIONS`, com versões em português e inglês e suas atribuições. A reflexão inicial e a próxima escolhida no cartão da Home são sorteadas sem repetir a atual. Ao concluir uma meditação, uma nova reflexão também é sorteada; o cartão da Home e o modal usam essa mesma seleção em `state.quoteIndex` e mostram o idioma ativo. O botão Fechar encerra essa etapa.

O player carrega a frequência padrão sob demanda, ao iniciar a reprodução, e a repete até o fim do tempo escolhido. As gravações guiadas e as frequências são carregadas da pasta `files/` por uma URL raw do GitHub definida em `AUDIO_ASSET_BASE`. O navegador pode exigir uma interação inicial antes de reproduzir áudio. Os créditos de Rebecca Reads permanecem na tela de atribuição; a reprodução não usa o player ou a API do SoundCloud.

## Backup

O botão Exportar usa `JSON.stringify(state)` e cria um download JSON. O botão Importar lê o arquivo, valida a presença de `chakrasState` e mescla o conteúdo restaurado com os padrões.

O tema não é incluído no backup JSON porque é uma preferência de aparelho.

## Segurança e privacidade

Não há autenticação, backend, cookies de rastreamento ou envio de dados do usuário para serviços externos. Dados pessoais inseridos no diário permanecem no navegador do usuário.

## Limitações conhecidas

- O progresso não sincroniza automaticamente entre dispositivos.
- Usuários que bloquearem `localStorage` perdem os dados ao fechar a página.
- Navegadores com restrições de áudio podem exigir toque manual.
- A qualidade da síntese depende das APIs Web Audio disponíveis.
