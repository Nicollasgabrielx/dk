# Sistema de Pedidos

Estrutura:
```
sistema-pedidos/
├── index.html      → estrutura da página
├── css/style.css   → toda a estilização (cores, fontes, layout)
└── js/app.js       → lógica do painel admin, cardápio, bot e histórico
```

## Como abrir

1. Abra a pasta `sistema-pedidos` no VS Code (File → Open Folder).
2. Instale a extensão **Live Server** (Ritwick Dey) se ainda não tiver.
3. Clique com o botão direito em `index.html` → **Open with Live Server**.

Não abra o `index.html` direto no navegador com duplo clique (`file://`) — o
armazenamento usado pelo painel (pedidos, cardápio, aparência) depende de
`window.storage`, que só funciona no ambiente de artefato do Claude.ai.
Se for rodar isso fora do Claude (ex: localhost via Live Server), o
`window.storage` não vai existir e o app vai cair nos valores padrão sem
salvar nada — para persistência real fora do Claude, essa parte do código
(`loadKey` / `saveKey` em `js/app.js`) precisa ser trocada por
`localStorage`, um backend próprio, ou futuramente pela integração real com
o WhatsApp.

## Onde mexer em cada coisa

- **Cardápio inicial / textos do bot**: `js/app.js`, constantes `DEFAULT_MENU`
  e a função `handleCustomerMessage`.
- **Cores, fontes, layout**: `css/style.css` (usa variáveis CSS em `:root`).
- **Fluxo de pedidos / status**: funções `confirmPaymentManually`,
  `startPreparing`, `releaseOrder`, `markDelivered` em `js/app.js`.
