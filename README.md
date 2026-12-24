# Chakra Sadhana

Aplicação web para prática de meditação, equilíbrio dos sete chakras e acompanhamento de consistência espiritual. Funciona diretamente no navegador, sem backend ou banco de dados externo.

**Aplicação:** https://rafael6barbosa.github.io/chakra-sadhana-app/  
**Documentação técnica:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)  
**PRD original:** [prd.md](prd.md)

## Recursos

- Diagnóstico energético de 14 perguntas para os sete chakras
- Informações, mantras, afirmações e desafios para cada chakra
- Meditação guiada com timer, respiração guiada e gravação específica de cada chakra
- Frequência padrão em MP3 correspondente ao chakra selecionado, reproduzida em loop pelo tempo definido pelo usuário
- Timer baseado no relógio real, com pausa e retomada
- Paisagens sonoras e sons pontuais, com suporte da Web Audio API
- Rituais matinais e noturnos
- Acompanhamento de minutos, sessões, sequências e progresso
- Calendário mensal, desafios e trilha de aprendizagem
- Diário reflexivo, tema claro/escuro com ícones de alternância e frequências Solfeggio fixas por chakra
- Backup e restauração completos em JSON
- Interface responsiva para celular, tablet e desktop
- Textos da interface em capitalização normal, sem títulos inteiros em caixa alta

## Direção visual

A interface usa um tema escuro inicial, superfícies discretas e tipografia Figtree hospedada no projeto. Cada chakra mantém sua cor semântica, sempre acompanhada pelo nome e pela frequência correspondente. A tela inicial prioriza a escolha da prática; rituais, sons, histórico e métricas ficam disponíveis em seguida. O tema claro continua disponível e a preferência visual permanece salva no aparelho.

## Estado atual da meditação

- **Meditação guiada:** reproduz a gravação específica do chakra e usa o conteúdo guiado associado.
- **Frequência padrão:** reproduz o MP3 de frequência correspondente ao chakra em loop.
- A escala de frequência permanece fixa entre 396 e 963 Hz; cada chakra mantém sua frequência Solfeggio.
- A meditação raiz inicia selecionada em 396 Hz e oferece 9 minutos por padrão; as opções anteriores continuam disponíveis para os sete chakras.
- O temporizador da frequência padrão usa o tempo selecionado pelo usuário; os MP3 têm aproximadamente 3 minutos e 33 segundos e podem reiniciar durante sessões mais longas.
- O player oferece pausa, retomada, reinício, conclusão com registro e fechamento; fechar a janela encerra a reprodução ativa.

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
│   ├── Chakra_7_Coroa.mp3
│   ├── nonenothingnowhere-396-hz-root-chakra-156263.mp3
│   ├── nonenothingnowhere-417-hz-sacral-chakra-156264.mp3
│   ├── nonenothingnowhere-528-hz-solar-plexus-156266.mp3
│   ├── nonenothingnowhere-639-hz-heart-chakra-156267.mp3
│   ├── nonenothingnowhere-741hz-throat-chakra-balancing-fostering-honest-expressions-157686.mp3
│   ├── nonenothingnowhere-852hz-third-eye-awakening-unleashing-intuition-clairvoyance-157687.mp3
│   └── nonenothingnowhere-963hz-crown-chakra-healing-vibrational-harmonics-for-awakening-157688.mp3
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

O projeto não envia o diário, respostas do diagnóstico ou histórico de prática para servidores. As gravações guiadas e os MP3 de frequência padrão podem ser carregados do repositório GitHub ou da pasta local `files/` quando iniciados.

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
