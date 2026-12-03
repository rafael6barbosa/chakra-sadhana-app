# Chakra Sadhana

Aplicação web para prática de meditação, equilíbrio dos sete chakras e acompanhamento de consistência espiritual. Funciona diretamente no navegador, sem backend ou banco de dados externo.

**Aplicação:** https://rafael6barbosa.github.io/chakra-sadhana-app/  
**Documentação técnica:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)  
**PRD original:** [prd.md](prd.md)

## Recursos

- Diagnóstico energético de 14 perguntas para os sete chakras
- Informações, mantras, afirmações e desafios para cada chakra
- Meditações com timer, respiração guiada e gravações específicas
- Reprodução de som ambiente sintetizado com a Web Audio API
- Rituais matinais e noturnos
- Acompanhamento de minutos, sessões, sequências e progresso
- Calendário mensal, desafios e trilha de aprendizagem
- Diário reflexivo, tema claro/escuro e ajuste de escala de frequência
- Backup e restauração completos em JSON
- Interface responsiva para celular, tablet e desktop

## Tecnologias

- HTML5
- CSS3
- JavaScript moderno (ES6+)
- Web Audio API
- Web Speech API
- `localStorage`
- GitHub Pages

Não há dependências npm, processo de compilação ou servidor de aplicação obrigatório.

## Executar localmente

### Opção 1: abrir diretamente

Abra `index.html` em um navegador moderno. Alguns recursos de áudio podem exigir interação do usuário antes da primeira reprodução.

### Opção 2: servidor local

No Windows, com Python instalado:

```powershell
python -m http.server 8080
```

Acesse `http://localhost:8080`.

Alternativamente, use a extensão **Live Server** do VS Code.

## Estrutura do projeto

```text
chakra-sadhana-app/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── ARCHITECTURE.md
│   └── DEVELOPMENT.md
├── files/
│   ├── Chakra_1_Raiz.mp3
│   ├── Chakra_2_Sacral.mp3
│   ├── ...
│   └── Chakra_7_Coroa.mp3
├── index.html
├── prd.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
└── README.md
```

## Dados e privacidade

O progresso fica no navegador na chave `localStorage` `chakra_sadhana_v2`. A preferência visual fica separada na chave `chakra_sadhana_theme`.

O projeto não envia o diário, respostas do diagnóstico ou histórico de prática para servidores. As gravações guiadas são carregadas diretamente do repositório GitHub quando iniciadas.

- Use **Exportar** para baixar um backup JSON.
- Use **Importar** para restaurar um backup.
- Limpar os dados do site remove o progresso salvo no navegador.

## Publicação

A publicação atual usa GitHub Pages a partir da raiz do branch `main`:

1. Abra **Settings > Pages** no repositório.
2. Selecione **Deploy from a branch**.
3. Escolha `main` e a pasta `/ (root)`.
4. Aguarde a publicação e acesse a URL exibida pelo GitHub.

Consulte [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) para o fluxo completo de manutenção.

## Contribuição

Contribuições são bem-vindas. Consulte [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir uma issue ou pull request.

## Segurança

Para reportar uma vulnerabilidade ou problema de segurança, leia [SECURITY.md](SECURITY.md).

## Licença

Este projeto ainda não possui um arquivo de licença. Isso significa que os direitos autorais permanecem com os respectivos autores até que uma licença seja definida. Não reutilize ou distribua o conteúdo além do permitido por esse repositório sem autorização.
