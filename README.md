# ⏱️ FocusTimer

Temporizador de foco estilo Pomodoro feito com HTML, CSS e JavaScript puro.

O projeto foi desenvolvido como estudo de frontend em 2023, com foco em manipulação do DOM, organização do JavaScript em módulos, controle de estado da interface e uso de sons no navegador.

🚀 **Demonstração:** https://raulztvieira.github.io/FocusTimer/

## ✨ Funcionalidades

- ⏲️ Temporizador configurado inicialmente para 25 minutos
- ▶️ Iniciar e pausar a contagem
- ✏️ Ajustar os minutos diretamente no mostrador, até o limite de 60
- 🔄 Reiniciar para o tempo configurado
- 🔊 Som ao interagir com os controles
- 🔔 Som de aviso ao terminar a contagem
- 🎵 Música de fundo em loop, com opção de ligar e desligar
- 🌙 Tema escuro e tema claro
- ♿ Textos de apoio para leitores de tela nos botões
- 📱 Layout responsivo e centralizado

## 🛠️ Tecnologias

- HTML5
- CSS3, com variáveis, Grid, Flexbox e `clamp()`
- JavaScript com módulos ES
- Audio API do navegador
- Phosphor Icons

## 💻 Como executar

Clone o repositório:

```bash
git clone https://github.com/raulztvieira/FocusTimer.git
cd FocusTimer
```

Como o projeto usa módulos JavaScript, o ideal é abrir com um servidor local. Por exemplo, com a extensão Live Server do VS Code ou com Python:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000` no navegador.

## 📁 Estrutura do projeto

```text
FocusTimer/
├── assets/
│   ├── bg-audio.mp3
│   ├── button-press.wav
│   ├── favicon.svg
│   └── kichen-timer.mp3
├── src/
│   ├── ac/
│   │   ├── actions.js
│   │   ├── elements.js
│   │   ├── events.js
│   │   ├── index.js
│   │   ├── sounds.js
│   │   ├── state.js
│   │   └── timer.js
│   ├── main.js
│   └── toggle-mode.js
├── index.html
├── LICENSE
└── style.css
```

## 📚 O que foi praticado neste projeto

- Separar o JavaScript por responsabilidade: estado, elementos da tela, eventos, ações, contagem e sons
- Usar `import` e `export` com módulos ES
- Controlar a interface com classes de estado, como `running`, `music-on` e `light`
- Trabalhar com eventos de clique, foco, teclado e perda de foco
- Editar um valor diretamente na tela com `contenteditable`
- Reproduzir sons e música em loop com a Audio API
- Criar tema claro e escuro com variáveis CSS
- Incluir textos de apoio para leitores de tela

## ⚠️ Limitações atuais

Este é um temporizador de foco simples, não um sistema Pomodoro completo. Ele ainda não possui ciclos automáticos de foco e pausa, lista de tarefas, histórico de sessões, salvamento das preferências ou notificações do sistema.

## 🔭 Próximas melhorias possíveis

- Adicionar ciclos de foco, pausa curta e pausa longa
- Salvar tema e tempo preferido no navegador
- Melhorar a acessibilidade com estados `aria-pressed`, aviso de fim da contagem e foco visível para teclado
- Tornar a contagem mais precisa mesmo com a aba em segundo plano
- Adicionar captura de tela ao README

## 👤 Autor

Desenvolvido por **Raul Vieira Gonçalves** como projeto de estudo e portfólio de frontend.

💼 LinkedIn: https://www.linkedin.com/in/raul-vieira-goncalves

## 🎧 Créditos dos áudios

Os arquivos de áudio em `assets/` vieram do material do curso **Explorer, da Rocketseat**, usado no desenvolvimento deste projeto de estudo. Os direitos dos áudios pertencem aos respectivos autores.

## 📄 Licença

O código deste projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes. Os arquivos de áudio em `assets/` não estão cobertos pela licença MIT.
