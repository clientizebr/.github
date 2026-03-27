<div align="center">

# Clientize

**Plataforma SaaS para gestão de clientes, cobranças, assinaturas e agendamentos.**

[Site](https://clientize.com.br) · [Documentação](https://app.clientize.com.br/partners/docs) · [App Demo](https://github.com/clientizebr/app-demo)

</div>

---

## Plataforma de Extensões

A Clientize permite que desenvolvedores externos criem extensões (apps) que se integram diretamente ao painel administrativo. Extensões podem acessar dados dos clientes, criar cobranças, receber webhooks e renderizar UI dentro da Clientize via iframe.

### Para Desenvolvedores

| Recurso | Descrição |
|---------|-----------|
| 📖 [**Documentação**](https://app.clientize.com.br/partners/docs) | Guias completos: autenticação, API, webhooks, App Bridge |
| 🧪 [**App Demo**](https://github.com/clientizebr/app-demo) | App de exemplo funcional com session tokens, App Bridge e integração com API |
| 🤖 [**Claude Code Skill**](https://github.com/clientizebr/extension-development-skill) | Skill para o Claude Code que ensina a construir extensões |
| 🔌 [**App Bridge SDK**](https://app.clientize.com.br/js/app-bridge.js) | SDK JavaScript para comunicação iframe ↔ painel |

### Começando

1. Crie uma conta de parceiro em [app.clientize.com.br/partners](https://app.clientize.com.br/partners)
2. Crie seu app no portal de parceiros
3. Use o app demo como base para desenvolver sua extensão

#### Instale a skill do Claude Code para assistência durante o desenvolvimento:

```bash
curl -fsSL https://raw.githubusercontent.com/clientizebr/extension-development-skill/main/install.sh | bash
```

### Arquitetura

```
┌─────────────────────────────────────────────┐
│              CLIENTIZE                       │
│                                             │
│  API REST v1    OAuth2      Webhooks        │
│  40+ endpoints  Scopes      20+ eventos     │
│                                             │
│  App Store    App Bridge    Session Tokens   │
│  (instalar)   (iframe SDK)  (JWT)           │
└──────────────────┬──────────────────────────┘
                   │
        ┌──────────┴──────────┐
        │   Sua Extensão      │
        │   (qualquer stack)  │
        └─────────────────────┘
```

### Stack Recomendado

- **Frontend:** [shadcn/ui](https://ui.shadcn.com/) + [Tailwind CSS](https://tailwindcss.com/)
- **Backend:** qualquer linguagem (Node.js, Python, PHP, Go...)
- **App Bridge:** CDN — `<script src="https://app.clientize.com.br/js/app-bridge.js" defer></script>`

---

## Repositórios

| Repositório | Descrição |
|-------------|-----------|
| [app-demo](https://github.com/clientizebr/app-demo) | App de exemplo (Next.js) para testar a plataforma de extensões |
| [extension-development-skill](https://github.com/clientizebr/extension-development-skill) | Skill para o Claude Code com conhecimento completo da plataforma |

---

<div align="center">

**[clientize.com.br](https://clientize.com.br)**

</div>
