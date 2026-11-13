# ◈ ADAMAS-IA — Frontend

Interface do **ADAMAS-IA**, assistente de estudos técnico com IA. Este módulo contém os templates HTML e os
arquivos estáticos (CSS/JavaScript), servidos pelo backend Flask.

> Faz parte do projeto **ADAMAS-IA**. O backend está em [`../backend-adamas-ia`](../backend-adamas-ia)
> (ou no repositório *ADAMAS-IA-Backend*). O repositório *ADAMAS-IA-FullStack* reúne os dois.

---

## ✦ Stack

- **HTML5**, **CSS3** e **JavaScript** puro (sem build, sem `npm`)
- **Three.js** (r128) via CDN, para o rubi 3D em WebGL
- **Web Speech API** para reconhecimento e síntese de voz (Chrome e Edge)

## ✦ Estrutura

```
frontend-adamas-ia/
├── templates/
│   ├── index.html      # Interface principal (chat, sidebar, placar, dashboard)
│   └── login.html      # Tela de login e cadastro
└── static/
    ├── script.js       # Lógica da interface, voz, placar e dashboard
    └── style.css       # Identidade visual do ADAMAS
```

## ✦ Funcionalidades da interface

- Chat com indicador visual de modo (consulta / sabatina)
- Placar em tempo real durante a sabatina
- Dashboard de desempenho histórico com gráfico de evolução
- Comando de voz (fala e leitura das respostas) — atalho `Ctrl+M`
- Upload e gerenciamento de documentos na sidebar
- Exportação da sessão em `.txt`

## ✦ Como executar

Este módulo **não roda sozinho**: as páginas dependem das rotas do backend (`/chat`, `/upload`, `/login`, …).

O backend Flask localiza este frontend em **`../frontend-adamas-ia/`**. Ao usar este repositório isoladamente,
posicione-o **ao lado** do backend, com exatamente este nome de pasta:

```
pasta-do-projeto/
├── backend-adamas-ia/         # clone de ADAMAS-IA-Backend
└── frontend-adamas-ia/        # este repositório
```

Depois, siga as instruções do README do backend. A única dependência externa em tempo de execução é o
Three.js, carregado por CDN (requer conexão com a internet).

## ✦ Licença

MIT. Veja [LICENSE](LICENSE).
