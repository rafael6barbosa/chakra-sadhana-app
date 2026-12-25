# Contribuindo

Obrigado por considerar uma contribuição para o Chakra Sadhana.

## Ambiente

Este projeto não possui dependências externas ou etapa de compilação. A aplicação principal é o arquivo `index.html`.

Use um navegador moderno e um servidor local opcional:

```powershell
python -m http.server 8080
```

## Antes de começar

- Verifique issues existentes para evitar trabalho duplicado.
- Para mudanças grandes, abra uma issue antes de implementar.
- Preserve o funcionamento totalmente client-side.
- Não adicione serviços externos que coletem dados pessoais.
- Mantenha o suporte para desktop, tablet e celular.

## Alterando conteúdo

Os principais dados estáticos ficam em `index.html`:

- Catálogo dos chakras: `CHAKRAS_CATALOG`
- Rituais: `RITUALS_TEMPLATES`
- Desafios: `CHALLENGES`
- Perguntas do diagnóstico: `DIAGNOSTIC_QUESTIONS`
- Trilhas de aprendizagem: `LEARNING_PATH_WEEKS`
- Trilhas sonoras: `SOUNDTRACKS`
- URLs das gravações guiadas: `CHAKRA_RECORDINGS`
- URLs dos áudios de frequência: `CHAKRA_FREQUENCY_TRACKS`

Ao alterar o formato do estado persistido, preserve a compatibilidade com backups antigos.

## Qualidade visual

Teste em pelo menos:

- Navegador com tema claro
- Navegador com tema escuro
- Tela estreita em formato móvel
- Tela larga em desktop

Verifique também:

- Navegação por teclado
- Estados de foco visível
- Tecla `Esc` para fechar modais
- Preferência por movimento reduzido
- Reprodução e pausa de áudio

## Persistência

Use `saveState(state)` após alterações relevantes em `state`. Não remova ou renomeie a chave `chakra_sadhana_v2` sem uma estratégia de migração.

Não coloque dados pessoais em arquivos versionados.

## Pull requests

- Faça commits pequenos e descritos.
- Explique o problema e a solução.
- Liste como a mudança foi testada.
- Inclua capturas de tela para alterações visuais.
- Não inclua arquivos temporários ou dados locais.
- Atualize o README, o PRD ou a documentação técnica quando o comportamento mudar.
