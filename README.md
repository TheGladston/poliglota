# 🗣️ Poliglota 2.0 - Leitor Neural Web

Uma aplicação web robusta de Text-to-Speech (TTS) desenvolvida para atuar como uma interface avançada para a Web Speech API.

⚠️ Nota Técnica: Este projeto não possui um motor de voz próprio (backend). Ele utiliza as vozes neurais já instaladas no navegador ou sistema operacional do usuário (como as vozes do Google no Chrome, Microsoft Azure no Edge ou Siri no Safari). O foco do projeto é entregar uma experiência de usuário (UX) superior e corrigir as limitações de controle de reprodução nativas dessas APIs.

<p align="center">
  <img src="./thumb.png" alt="Poliglota 2.0 Preview" width="100%">
</p>

## ✨ Funcionalidades

  - **Sintetização de Voz Neural:** Suporte a todas as vozes disponíveis no dispositivo/navegador (Google, Microsoft, Apple).
  - **Karaokê Visual (Highlighting):** Marcação em tempo real da palavra que está sendo lida, com *auto-scroll* suave.
  - **Interface Responsiva:** Design moderno construído com **Tailwind CSS**, adaptável a mobile e desktop.
  - **Temas:** Alternância nativa entre Modo Claro (Light) e Modo Escuro (Dark).
  - **Controles de Reprodução:** Play, Pause (Inteligente), Stop e barra de velocidade (0.5x a 2.0x).
  - **Utilitários:** Botões de copiar texto e limpar área de transferência.

## 🛠️ Destaques Técnicos & Soluções de Engenharia

Este projeto resolve dois problemas críticos da implementação padrão da `window.speechSynthesis` em navegadores baseados no Chromium:

### 1\. O Problema do "Corte" (Time-out)

**O Problema:** O Chrome possui um bug conhecido onde a API de fala interrompe a execução após cerca de 15 segundos se não houver interação, ou se o *Garbage Collector* limpar o objeto `Utterance`.
**A Solução:** Implementação de um **Watchdog (Keep-Alive)**. Um temporizador cíclico monitora o estado `speaking`. Se o navegador tentar "dormir", o script força uma micro-pausa e retomada imperceptível para resetar o contador interno do browser.

### 2\. O Problema da Pausa em Vozes Neurais (Smart Pause)

**O Problema:** As vozes neurais (online) do Google e Microsoft frequentemente quebram ou desconectam ao usar o método nativo `.pause()` por longos períodos, impedindo o `.resume()`.
**A Solução:** Implementação de um sistema de **Smart Pause**.

  - Ao pausar, o sistema não pausa o motor; ele cancela a fala (`.cancel()`) e salva o índice do último caractere lido (`charIndex`).
  - Ao continuar, o script "fatia" o texto original (`substring`) a partir do índice salvo e cria uma **nova** requisição de fala.
  - Para o usuário, a experiência é contínua; para o navegador, são novas requisições, evitando falhas de conexão.

## 🚀 Tecnologias Utilizadas

  * **HTML5 Semantic:** Estrutura e acessibilidade.
  * **JavaScript (ES6+):** Lógica de controle de estado, manipulação do DOM e Web Speech API.
  * **Tailwind CSS (via CDN):** Estilização utilitária, responsividade e sistema de cores.

## 📦 Como Usar

Não é necessário instalação de dependências (Node.js/NPM) pois o projeto foi desenhado para ser *agnóstico* e leve.

1.  Clone o repositório:
    ```bash
    git clone https://github.com/TheGladston/poliglota.git
    ```
2.  Abra o arquivo `index.html` em qualquer navegador moderno.
      * *Recomendação:* Use uma extensão como "Live Server" no VS Code para evitar restrições de CORS locais, embora funcione diretamente pelo arquivo.

## 🧠 Trecho de Código (Lógica do Smart Pause)

```javascript
function resumeSpeaking() {
    if (isSmartPaused) {
        isSmartPaused = false;
        // Retoma criando um novo chunk a partir do último ponto conhecido
        const fullText = els.textInput.value.trim();
        const resumeIndex = currentTextOffset + lastCharIndex;

        currentTextOffset = resumeIndex;
        speakChunk(fullText, resumeIndex);
    }
}
```

## 🤝 Contribuição

Contribuições são bem-vindas\! Sinta-se à vontade para abrir issues ou enviar Pull Requests para melhorias como:

  - [ ] Adicionar exportação de áudio (.mp3)
  - [ ] Suporte a leitura de arquivos PDF/EPUB.

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](https://www.google.com/search?q=LICENSE) para mais detalhes.

-----

Desenvolvido com 💙 por Gladston de Paula