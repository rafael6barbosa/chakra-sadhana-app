# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Aplicação estática em um único `index.html`, com HTML, CSS e JavaScript moderno (ES6+), `localStorage`, Web Audio API e arquivos MP3 locais; publicação GitHub Pages.

## Users

Praticantes de meditação e bem-estar interessados em chakras.

## Product Purpose

Organizar práticas diárias, meditações guiadas e frequências por chakra, além de acompanhar o progresso energético e a consistência das práticas.

## Positioning

Experiência integral em um único app estático, com práticas por chakra, gravações locais, diário, desafios e acompanhamento persistente no navegador.

## Operating Context

O usuário navega entre início, chakras, jornada e meditação em celular, tablet ou desktop. As práticas incluem rituais matinais/noturnos, diagnóstico energético, meditação guiada, frequência padrão, afirmações, diário reflexivo e acompanhamento de sessões/minutos/sequências.

## Capabilities and Constraints

- Aplicação sem backend ou banco externo.
- Estado principal persistido em `localStorage` na chave `chakra_sadhana_v2`.
- Preferência de tema persistida separadamente em `chakra_sadhana_theme`.
- Exportação e importação de progresso em JSON.
- Meditação guiada com gravação específica por chakra.
- Frequência padrão baseada em MP3 específico por chakra, reproduzido em loop durante o tempo escolhido pelo usuário.
- Frequência padrão não usa mais geração sintetizada por osciladores.
- A reprodução de áudio depende das políticas do navegador e pode exigir interação do usuário.
- Não há sincronização automática de progresso entre dispositivos.

## Brand Commitments

Nome: Chakra Sadhana.

Interface voltada a práticas espirituais e de bem-estar, com linguagem em português, suporte a tema claro/escuro e identidade associada aos sete chakras.

## Evidence on Hand

- Aplicação principal: `index.html`.
- Documentação: `README.md`, `prd.md`, `docs/ARCHITECTURE.md` e `docs/DEVELOPMENT.md`.
- Gravações guiadas por chakra e paisagens sonoras na pasta `files/`.
- MP3 de frequência padrão para os sete chakras na pasta `files/`.
- Interface estática publicada e preparada para GitHub Pages.

## Product Principles

- Prática simples e consistente deve exigir poucos passos.
- Conteúdo e áudio por chakra devem permanecer claros e associados ao centro correto.
- Persistência local deve preservar progresso sem exigir conta ou backend.
- A interface deve continuar utilizável em celular e desktop.
- A implementação existente deve ser preservada em refinamentos estreitos.

## Accessibility & Inclusion

O projeto inclui navegação responsiva, modais fecháveis por botão/Escape e controles com rótulos e estados visíveis. Requisitos futuros devem preservar foco de teclado, contraste, textos legíveis e estados de pausa/reprodução.
