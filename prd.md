# PRD — Chakra Sadhana Web App

**Versão:** 2.0  
**Status:** Refinado para Desenvolvimento  
**Tipo:** Aplicação Web SPA (Client-Side Only)

## 1. Visão Geral

### Produto
**Chakra Sadhana**

### Proposta de Valor
Plataforma web para desenvolvimento espiritual, equilíbrio energético dos sete chakras e construção de consistência meditativa através de práticas diárias, meditações guiadas, diagnóstico energético, acompanhamento de progresso e gamificação.

### Plataforma
- SPA (Single Page Application)
- HTML5, CSS3 e JavaScript Vanilla (ES6+)
- 100% client-side
- Sem backend
- Sem banco de dados externo
- Desktop, tablet e mobile

### Persistência
- localStorage
- Chave localStorage: `chakra_sadhana_v2`
- Primeira execução inicia sem progresso, sessões, minutos ou rituais registrados
- Exportação de backup (.json)
- Importação de backup (.json)
- Recuperação total de progresso

---

## 2. Objetivos

### Objetivos do Produto
- Incentivar prática meditativa diária
- Promover evolução energética dos chakras
- Aumentar engajamento através de gamificação
- Fornecer experiência offline-first

### Objetivos do Usuário
- Diagnosticar chakras
- Praticar meditações livres e guiadas
- Registrar evolução
- Manter streaks
- Utilizar diário reflexivo

---

## 3. Navegação Principal

### Abas
1. Home
2. Chakras
3. Journey
4. Meditation

---

## 4. Home

### Recursos
- Saudação dinâmica
- Active Challenge
- Day Streak
- Best Streak
- Minutes
- Sessions
- Energy Center Map
- Daily Sadhana Rituals (Morning / Evening)
- Affirmation of the Day
- Ambient Soundscapes
- Weekly Momentum
- Recent Practice
- Wisdom Quotes

---

## 5. Chakras

### Visualizações

#### Cards
- Nome
- Sânscrito
- Frequência
- Mantra
- Indicador energético

#### Diagram
- Sushumna Nadi
- Ida Nadi
- Pingala Nadi
- Ascend (1→7)
- Ground (7→1)

#### Timeline & Diagnosis
- Quiz de 14 perguntas
- Resultado por chakra
- Recomendações automáticas

---

## 6. Chakra Detail View

### Cabeçalho
- Cor temática
- Mandala
- Nome
- Sânscrito
- Localização
- Begin Meditation
- Instalar PWA / Exportar Guia

### Conteúdo
- Descrição
- Mantra Focus
- Balanced Traits
- Physical Symptoms

### Healing Affirmations Carousel
- Swipe horizontal
- Navegação por setas
- Contador (1/10)
- Botão Internalizar
- Web Speech API
- Feedback ao concluir ciclo

### Chakra Quote
- Citação inspiracional

### Daily Balance Challenge
- Exercício de 2 minutos
- Mini timer integrado

### Zen Journal
- Prompt reflexivo
- Textarea
- Save Reflection
- Histórico em localStorage

---

## 7. Journey

### KPIs
- Total Minutes
- Total Sessions
- Current Streak
- Best Streak

### Recursos
- Energy Balance Map
- Chakra Progress
- Monthly Heatmap
- Badges
- Challenges
- Learning Path

### Status
- Blocked (0–39%)
- Active (40–74%)
- Awakened (75–100%)

---

## 8. Meditation

### Chakra Cards
- Nome
- Sânscrito
- Frequência
- Elemento
- Glândula
- Mantra

### Durações
- 5 min
- 10 min
- 15 min
- 20 min
- 30 min

### Modos

#### Start Meditation
- Timer regressivo
- Som contínuo de fundo sintonizado à frequência do chakra selecionado
- Controles independentes para pausar/retomar o som de fundo e a narração guiada
- Frequências Solfeggio
- Web Audio API
- Sino inicial/final

#### Guided Meditation
Fases:
1. Postura e aterramento
2. Respiração consciente
3. Visualização
4. Mantra
5. Integração

### Session Player
- Timer
- Pause
- Resume
- Stop
- Guia visual de respiração
- Seleção de voz local em português disponível no dispositivo, sem enviar texto a serviços externos

---

## 9. Regras de Negócio

### Energia Global
Composição conceitual:
- Quiz (40%)
- Minutos praticados (40%)
- Consistência (20%)

### Streak
Incrementa quando:
- Há uma sessão concluída
OU
- Todos os rituais do turno forem concluídos

---

## 10. Arquitetura de Dados

```javascript
chakra_sadhana_v2 = {
  userProfile: {},
  chakras: [],
  activeChallenge: {},
  dailyRituals: {},
  sessionHistory: [],
  reflections: [],
  badges: [],
  quizResults: {},
  settings: {}
}
```

---

## 11. Requisitos Não Funcionais

- Mobile First
- PWA
- Offline First
- Acessibilidade
- Performance < 2 segundos
- Sem compartilhamento de dados com terceiros

---

## 12. Critérios de Sucesso

✅ Diagnóstico dos chakras
✅ Meditações livres e guiadas
✅ Registro automático de progresso
✅ Streaks e conquistas
✅ Backup e restauração
✅ Diário espiritual
✅ Funcionamento offline
