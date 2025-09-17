🃏 Yu-Gi-Oh — Jo-Ken-Po (Desafio DIO)

Recriamos um jogo inspirado em Yu-Gi-Oh usando a mecânica de Jo-Ken-Po (Pedra, Papel, Tesoura), com foco em organização avançada de estados em JavaScript puro, estrutura de arquivos limpa e funções reaproveitáveis.

Este README foi feito para você subir no GitHub e entregar o projeto na plataforma DIO.

🎯 Objetivo do Projeto

Reproduzir o comportamento de um jogo de cartas simplificado (tema Yu-Gi-Oh) usando a lógica de Jo-Ken-Po, aplicando conceitos avançados de gerenciamento de estado em Vanilla JavaScript, separação de responsabilidades e escrita de funções reutilizáveis e testáveis.

🚀 Principais features

Jogador vs CPU (IA básica)

Turnos com seleção de carta / jogada (Pedra / Papel / Tesoura)

Estado global bem organizado (turno, mão, pontos, histórico de jogadas)

UI responsiva e acessível (HTML/CSS)

Regras do jogo e resolução de conflitos (empate, vitória por pontuação)

Persistência simples (localStorage) para salvar progresso

Sistema modular: utilitários, gerenciador de estado, UI, IA e serviços separados

🧭 Tecnologias

HTML5

CSS3 (estrutura modular — sugerido: BEM ou utility classes)

JavaScript (ES6+ — módulos)

Git / GitHub

📁 Estrutura sugerida de pastas
.
├── index.html
├── README.md
├── package.json          # opcional (scripts, lint)
├── src
│   ├── assets
│   │   └── images
│   ├── styles
│   │   ├── reset.css
│   │   └── main.css
│   ├── js
│   │   ├── app.js                # bootstrap do app
│   │   ├── index.js              # ponto de entrada (importa app)
│   │   ├── state
│   │   │   ├── store.js          # gerenciamento central de estado
│   │   │   └── reducers.js       # funções puras para atualizar o estado
│   │   ├── ui
│   │   │   ├── dom.js            # helpers DOM (render parcial)
│   │   │   └── components.js     # componentes UI reutilizáveis
│   │   ├── game
│   │   │   ├── rules.js          # regras do Jo-Ken-Po + resolução
│   │   │   └── engine.js         # lógica de turnos, pontuação
│   │   ├── ai
│   │   │   └── cpu.js            # IA simples para escolha de jogada
│   │   └── utils
│   │       └── storage.js        # localStorage helpers
└── tests                     # (opcional) testes unitários
⚙️ Como rodar localmente

Clone:

git clone https://github.com/MatheusJesus037/Jogo-de-Jokenpo-com-YU-GHI-OH.git
cd seu-repositorio


Abra index.html no navegador (ou use Live Server no VS Code).

(Se usar ferramentas: npm init + http-server ou serve — configure package.json com scripts.)

🧠 Organização de estado (padrões e recomendações)
Store central (store.js)

Mantenha um único objeto state imutável (crie novas cópias ao atualizar).

Exemplo de shape do state:

const initialState = {
  player: {
    hand: [],         // cartas do jogador
    score: 0,
    selected: null,
  },
  cpu: {
    hand: [],
    score: 0,
    selected: null,
  },
  round: 1,
  history: [],        // [{round, playerMove, cpuMove, result}]
  status: 'idle'      // 'idle' | 'playing' | 'finished'
};

Reducers puros (reducers.js)

Funções puras que recebem (state, action) e retornam novo state.

Exemplo:

function reducer(state, action) {
  switch(action.type) {
    case 'SELECT_CARD':
      return { ...state, player: { ...state.player, selected: action.payload } };
    case 'CPU_SELECT':
      return { ...state, cpu: { ...state.cpu, selected: action.payload } };
    case 'RESOLVE_ROUND':
      return { ...applyResolution(state, action.payload) };
    default:
      return state;
  }
}

Observers / Subscriptions

store.subscribe(listener) para re-render quando o state muda.

Minimize re-renders: components devem receber apenas o slice do state necessário.

Imutabilidade

Use spread (...) ou structuredClone para clonar objetos quando necessário.

Mantém histórico previsível e facilita debugar.

♻️ Funções reaproveitáveis (exemplos)
Helpers puros (utils)
// retorna 'player' | 'cpu' | 'draw'
export function resolveJoKenPo(playerMove, cpuMove) {
  if (playerMove === cpuMove) return 'draw';
  const winsAgainst = { rock: 'scissors', paper: 'rock', scissors: 'paper' };
  return winsAgainst[playerMove] === cpuMove ? 'player' : 'cpu';
}

Gerador de mão / cartas
export function generateHand(size = 5) {
  const moves = ['rock','paper','scissors'];
  return Array.from({length: size}, () => ({ id: crypto.randomUUID(), move: moves[Math.floor(Math.random()*3)] }));
}

Persistência
export const storage = {
  save(key, value){ localStorage.setItem(key, JSON.stringify(value)) },
  load(key){ return JSON.parse(localStorage.getItem(key)) }
}

🧩 Lógica do jogo (fluxo simplificado)

Inicializa estado e gera mãos para jogador e CPU.

Jogador seleciona uma carta/movimento.

CPU escolhe um movimento (aleatório ou com heurística).

resolveJoKenPo(playerMove, cpuMove) determina resultado.

Atualiza pontuação, histórico e turno.

Verifica condição de vitória (ex.: melhor de 5 ou pontuação alvo).

Salva estado no localStorage (opcional).

Atualiza UI com animação/feedback.

✅ Boas práticas / Dicas

Separe lógica de UI da lógica de jogo (engine vs components).

Prefira funções puras para regras e reducers — facilita testes.

Use nomes claros de actions (e.g., PLAYER_SELECT_CARD, RESOLVE_ROUND).

Mantenha componentes pequenos e com única responsabilidade.

Documente funções com JSDoc quando complexas.

Adicione mensagens de erro e validações (ex.: impedir selecionar carta já jogada).

🧪 Testes (opcional mas recomendado)

Teste unitário para:

resolveJoKenPo

reducers (ações principais)

gerador de mão

Ferramentas sugeridas: Jest (se quiser configurar npm), ou pequenos scripts de teste manual.