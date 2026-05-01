# 🗄️ Banco em Pânico: Missão ACID

> Jogo educacional interativo para aprender os conceitos de **ACID** em bancos de dados através de decisões em situações reais de produção.

---

## 🎮 Sobre o Jogo

**Banco em Pânico** coloca o jogador no papel de um engenheiro de dados sob pressão. Eventos críticos acontecem em tempo real — transações corrompidas, race conditions, crashes de servidor — e cabe ao jogador tomar as decisões certas para manter o sistema íntegro.

Cada fase ensina uma propriedade do ACID de forma prática e contextualizada, com feedback imediato e explicação do conceito envolvido.

---

## 🧠 Conceitos Ensinados

| Fase | Propriedade | O que você aprende |
|------|-------------|-------------------|
| **A** | Atomicidade | Uma transação é tudo ou nada. Commits parciais são proibidos. |
| **C** | Consistência | O banco deve sempre estar em um estado válido. Constraints nunca podem ser violadas. |
| **I** | Isolamento | Transações concorrentes não devem interferir entre si. Locks e serialização evitam race conditions. |
| **D** | Durabilidade | Dados comprometidos (committed) devem sobreviver a qualquer falha. WAL garante isso. |

---

## 🕹️ Como Jogar

1. Abra o arquivo `index.html` no navegador (funciona 100% offline)
2. Leia a introdução de cada fase — ela explica o conceito ACID do nível
3. Analise o **estado do banco** (estoque, pedidos, pagamentos) e o **log do sistema**
4. Leia o **card de evento** com o problema que está acontecendo
5. Escolha uma das ações disponíveis
6. Leia o **alerta de feedback** com calma — ele explica o porquê da sua decisão estar certa ou errada
7. Clique em **"Entendi, avançar →"** quando estiver pronto para continuar

> 💡 Não existe tempo limite. O objetivo é aprender, não correr.

---

## 🏆 Sistema de Pontuação

| Pontos | Situação |
|--------|----------|
| **+100 a +120** | Decisão correta |
| **-20 a -30** | Decisão arriscada (solução incompleta) |
| **-50 a -80** | Decisão errada (viola o princípio ACID) |

### Classificações Finais

| Pontuação | Título |
|-----------|--------|
| 380+ pts | 🏆 **Arquiteto de Sistemas** |
| 220–379 pts | 🥈 **Dev Backend** |
| 0–219 pts | 🎓 **Estagiário do Banco** |

---

## ⚙️ Funcionalidades Técnicas

- **Single file** — tudo em um único `index.html`, sem dependências externas
- **Offline-first** — funciona sem internet, ideal para GitHub Pages
- **Mobile-first** — layout responsivo, otimizado para telas verticais
- **Log lateral em tempo real** — terminal estilo CLI mostrando as operações do banco
- **Trilha sonora ambiente** — reprodução em loop de `assets/acid-producao-em-risco.mp3` com volume baixo
- **Botão de mute** 🔊/🔇 no header para controle do som
- **Modal de feedback bloqueante** — o jogador só avança após ler e confirmar o aprendizado

---

## 📁 Estrutura do Código

```
index.html
├── <style>             — CSS completo (variáveis, layout, animações)
│   ├── Layout          — Header, #layout (main + log lateral)
│   ├── System Panel    — Stats do banco, badge de transação
│   ├── Log Panel       — Terminal lateral direito
│   ├── Event Card      — Card do cenário atual
│   ├── Action Buttons  — Grid de ações do jogador
│   └── Feedback Modal  — Overlay centralizado com overlay + blur
│
├── <body>              — HTML semântico
│   ├── #header         — Título, pontuação, fases ACID, status do sistema
│   ├── #layout         — Contêiner flex: main + log-panel
│   │   ├── #main       — Stats, event-area, actions-area
│   │   └── #log-panel  — Terminal de logs ao vivo
│   ├── #feedback-overlay — Modal de feedback centralizado
│   ├── #phase-screen   — Tela de transição entre fases
│   └── #end-screen     — Tela final com ranking
│
└── <script>
    ├── PHASES[]        — Dados das fases (cenários, avaliações, logs)
    ├── state {}        — Estado global do jogo (estoque, pontuação, fase...)
    ├── Game IIFE       — Motor do jogo (render, avaliação, progressão)
    └── AudioEngine     — Gerador de áudio procedural via Web Audio API
```

---

## 🚀 Deploy no GitHub Pages

1. Crie um repositório no GitHub
2. Adicione o `index.html` na raiz
3. Vá em **Settings → Pages → Branch: main → / (root)**
4. Aguarde o deploy e acesse a URL gerada

Não é necessário nenhuma configuração adicional.

---

## 🛠️ Expansão e Customização

O jogo foi projetado para ser facilmente expandido. Para adicionar novos cenários, basta adicionar um objeto no array `scenarios` dentro da fase correspondente em `PHASES[]`:

```javascript
{
  id: 'a2',                          // ID único
  icon: '⚡',                        // Emoji do card
  title: 'Novo Cenário',             // Título
  desc: 'Descrição do problema...',  // Contexto
  question: 'O que você faz?',       // Pergunta ao jogador
  acidTag: 'A',                      // A | C | I | D
  actions: [
    { id: 'minha_acao', label: 'Minha ação', icon: '🔒', correct: true },
    { id: 'errada',     label: 'Ação errada', icon: '🙈', wrong: true },
  ],
  evaluate(actionId, state) {
    if (actionId === 'minha_acao') {
      return {
        type: 'ok',              // ok | warn | err
        title: 'Correto!',
        msg: 'Explicação...',
        concept: 'ATOMICIDADE: ...',
        points: 100,
        log: [{ t: 'ok', m: '> Operação bem-sucedida' }]
      };
    }
    // outras ações...
  }
}
```

---

## 📚 Referências para Aprofundamento

- [PostgreSQL Docs — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [MySQL Docs — InnoDB and ACID](https://dev.mysql.com/doc/refman/8.0/en/mysql-acid.html)
- [Martin Fowler — Patterns of Enterprise Application Architecture](https://martinfowler.com/books/eaa.html)
- [Wikipedia — ACID (computer science)](https://en.wikipedia.org/wiki/ACID)

---

## 📄 Licença

MIT — livre para usar, modificar e distribuir.
