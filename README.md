# 🦷 OralCare — Atendimento Online

Uma atendente virtual com IA (a "Sofia") para uma clínica odontológica no Japão: explica tratamentos, preços com e sem seguro de saúde e ajuda a marcar consulta, em português, japonês e inglês.

**🔗 Abrir o app:** [https://xqs8r4pmg2-dotcom.github.io/Oralcare-/](https://xqs8r4pmg2-dotcom.github.io/Oralcare-/)

<img src="screenshot.jpg" alt="Tela do OralCare no celular" width="300">

## O que ele faz

- Chat com assistente virtual de IA
- Explica os tipos de seguro aceitos (Kokumin Hoken, Shakai Hoken) e o atendimento particular
- Tabela rápida de tratamentos e preços (consulta, limpeza, clareamento, facetas, aparelho, implante)
- Botões de atalho: agendar consulta, limpeza com seguro, clareamento, aparelho
- Troca de idioma com bandeirinhas: 🇧🇷 português, 🇯🇵 japonês, 🇬🇧 inglês
- Botão para falar com uma pessoa pelo WhatsApp
- Feito para o celular

## Como usar

1. Abra o link acima no celular.
2. Escolha o idioma pela bandeirinha.
3. Toque num atalho ou escreva sua pergunta.
4. No iPhone, dá para tocar em **Compartilhar → Adicionar à Tela de Início** e usar como um app.

## Tecnologia

- HTML, CSS e JavaScript puro, num único arquivo (`index.html`)
- Site publicado no GitHub Pages
- O chat conversa com um servidor próprio na Cloudflare (Workers), que fala com a IA (Claude). As chaves ficam guardadas no servidor, não no código.

---

### In English

OralCare is an AI receptionist chat for a dental clinic in Japan. It explains treatments, prices with or without Japanese health insurance, and takes appointment requests in Portuguese, Japanese and English. Single-file HTML/JS front end on GitHub Pages, with a Cloudflare Worker back end that talks to Claude.
