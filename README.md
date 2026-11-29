# Pragma — House Burguer

Sistema de gestão administrativa para a **House Burguer**: pedidos, histórico, cardápio, estoque, relatórios, sessões de negócio e gestão de usuários em um único painel.

A aplicação é uma SPA React consumindo uma API Laravel autenticada por token (Sanctum). O painel funciona em tema claro/escuro, com layout responsivo e navegação lateral retrátil.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Stack](#stack)
- [Requisitos](#requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Configuração](#configuração)
- [Contas de demonstração e permissões](#contas-de-demonstração-e-permissões)
- [Fluxos principais](#fluxos-principais)
- [API](#api)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Comandos úteis](#comandos-úteis)
- [Validação e testes](#validação-e-testes)
- [Documentação adicional](#documentação-adicional)
- [Equipa e suporte](#equipa-e-suporte)

---

## Funcionalidades

### Gestão de pedidos
- Pedidos em tempo real com cards, detalhe completo e painel fullscreen para editar, alterar status e excluir.
- Status suportados: `pending`, `development`, `preparing`, `ready`, `delivered`, `cancelled`, `not_delivered` e `late`.
- Filtros agrupados em **Todos / Novos / Completo**, filtro por status e busca por número, cliente ou atendente.
- Ao excluir um pedido, o estoque é devolvido, as movimentações de ingredientes são removidas e o histórico é preservado até a exclusão.
- Histórico de pedidos por sessão, com visualização em cards, lista ou tabela, filtro por status/data, ordenação e exportação.

### Cardápio e estoque
- CRUD de produtos com categorias, preço, status, receita de ingredientes e adicionais.
- Cálculo automático de disponibilidade a partir do status e do estoque da receita.
- Exclusão de produto **arquiva** o registro (campo `deleted_at`): ele sai do cardápio, mas continua aparecendo nos pedidos antigos.
- Ingredientes com reposição de estoque, validade, alertas de estoque baixo/próximo da validade/em falta e histórico de movimentações.
- Busca e ordenação em ambos os módulos, com estados vazios e feedback em linha.

### Usuários e acesso
- CRUD de usuários com cargo (`atendente`/`chefe`), nível de acesso (`basico`/`completo`), status ativo/inativo e avatar.
- Login por token, logout e recuperação de senha por código de 6 dígitos enviado por e-mail (validade de 15 minutos).
- Perfil do usuário com edição de dados, credenciais e foto.
- O nível **basico** é somente leitura no cardápio/estoque e não vê Relatórios nem Usuários.

### Relatórios e painel
- Indicadores: faturamento, pedidos concluídos, saídas (produção + despesas) e lucro estimado, com comparação ao dia anterior.
- Fluxo de caixa por hora (24h) com vendas e custos, faturamento por categoria (rosca), produtos mais vendidos, alertas de estoque e atividades recentes.
- Registro de despesas direto no painel.
- Assistente de IA que responde sobre vendas, estoque, pedidos e ações do sistema; funciona com Google Gemini ou em modo local com dados reais quando a API externa não está disponível.

### Interface
- Popups de confirmação de exclusão padronizados, com foco por teclado, `Tab` preso no diálogo, `Esc` para fechar e foco restaurado ao sair.
- Botões com estados de hover, foco, pressionado e desabilitado, evitando duplo envio durante requisições.
- Sidebar fixa, toolbar consistente, notificações, documentos legais (Termos de Uso e Política de Privacidade) e temas claro/escuro.

---

## Stack

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, Vite 8, TypeScript 7, Tailwind CSS 4, Axios, Lucide Icons, Oxlint |
| Backend | Laravel 13, PHP 8.3+, Sanctum 4, MySQL (SQLite também suportado via `.env`) |
| E-mail | SMTP (Gmail) para recuperação de senha; filas do Laravel para jobs assíncronos |
| IA | Google Gemini (`GEMINI_API_KEY`) com fallback local em `Ai/` |

---

## Requisitos

- **Node.js** 20.19+ (recomendado LTS 22+) e npm
- **PHP** 8.3+ com extensões padrão do Laravel (pdo, mbstring, openssl, etc.)
- **Composer** 2+
- **MySQL** 8+ (ou SQLite para um ambiente local simples)
- Opcional: conta Gmail com senha de aplicativo para envio de e-mails e chave de API do Gemini para o assistente

---

## Instalação e execução

### 1. Backend (API)

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Configure o banco no `backend/.env`. Para MySQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pragma_db
DB_USERNAME=root
DB_PASSWORD=sua_senha
```

Em seguida:

```bash
php artisan migrate --seed
php artisan serve
```

A API fica disponível em `http://127.0.0.1:8000/api`.

> O seed padrão cria apenas os dois usuários de demonstração. Produtos, ingredientes e pedidos podem ser criados pela interface.

### 2. Frontend (painel)

```bash
cd frontend
npm install
npm run dev
```

O painel abre em `http://127.0.0.1:5173`. A URL da API está em `frontend/src/Services/api.ts` (`baseURL`); altere-a quando a API não estiver em `127.0.0.1:8000`.

### 3. Serviços opcionais

```bash
# Jobs em segundo plano (fila configurada como database)
cd backend && php artisan queue:work

# Pré-visualização do build de produção
cd frontend && npm run preview
```

---

## Configuração

Variáveis mais relevantes do `backend/.env`:

| Variável | Descrição |
|---|---|
| `APP_URL` | URL base da aplicação |
| `DB_*` | Conexão com o banco de dados |
| `QUEUE_CONNECTION` | Driver da fila (`database` por padrão) |
| `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | Envio de e-mail (use `log` para testar sem SMTP) |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Remetente dos e-mails |
| `GEMINI_API_KEY` | Chave do Google Gemini; vazia ativa o modo local da IA |
| `GEMINI_MODEL` | Modelo usado pelo agente de IA |

> Nunca commite o `.env` com credenciais reais. Use `.env.example` como referência.

---

## Contas de demonstração e permissões

Após `php artisan migrate --seed`:

| E-mail | Senha | Nível | Cargo |
|---|---|---|---|
| `completo@pragma.com` | `password123` | completo | chefe |
| `basico@pragma.com` | `password123` | basico | atendente |

**Alterar senhas e e-mails antes de usar em produção.**

| Nível | Acesso |
|---|---|
| `completo` | Todas as telas e ações: pedidos, cardápio, estoque, relatórios, usuários, despesas e abertura/fechamento do negócio |
| `basico` | Consulta de pedidos, cardápio e estoque; sem Relatórios, Usuários, criação de produtos, reposição de estoque, despesas ou gestão da sessão |

---

## Fluxos principais

1. **Abrir o negócio:** clique no status da loja no topo do painel. A sessão aberta recebe os novos pedidos.
2. **Criar pedido:** em *Gestão de Pedidos*, use **Adicionar**, escolha produtos/adicionais, informe o cliente e confirme. O estoque é baixado pela receita de cada item.
3. **Acompanhar e atualizar:** cards mostram o status; o detalhe permite editar, mudar status e excluir. Itens entregues/cancelados não podem ser excluídos.
4. **Repor estoque:** em *Estoque*, use a ação de reposição de um ingrediente. As movimentações alimentam alertas e relatórios.
5. **Fechar o negócio:** encerra a sessão; ela passa a constar em *Históricos de pedidos* com vendas, pedidos e itens.
6. **Consultar resultados:** em *Relatórios*, veja indicadores, gráficos, ranking de produtos, despesas e perguntas ao assistente de IA.

---

## API

Base: `http://127.0.0.1:8000/api`. Autenticação: `Authorization: Bearer <token>` (obtido em `POST /login`).

| Grupo | Endpoints |
|---|---|
| Autenticação | `POST /login`, `POST /logout`, `GET /user`, `POST /password/forgot`, `POST /password/verify`, `POST /password/reset` |
| Perfil | `GET /profile`, `PUT /profile`, `POST /profile/avatar` |
| Usuários | `GET/POST /users`, `GET/PUT/DELETE /users/{id}` |
| Ingredientes | `GET/POST /ingredients`, `GET/PUT/DELETE /ingredients/{id}`, `POST /ingredients/{id}/restock` |
| Produtos | `GET/POST /products`, `GET/PUT/DELETE /products/{id}`, `GET/POST /products/{id}/addons`, `PUT/DELETE /products/{id}/addons/{addon}` |
| Pedidos e sessões | `GET/POST /orders`, `GET/PUT/DELETE /orders/{id}`, `PATCH /orders/{id}/status`, `GET /orders/history`, `GET /store/sessions`, `GET/PUT /store/status` |
| Relatórios | `GET /reports/dashboard`, `GET/POST /expenses`, `DELETE /expenses/{id}` |
| IA e notificações | `POST /ai/ask`, `GET /notifications`, `POST /notifications/read-all`, `POST /notifications/{id}/read` |

Filtros úteis: `GET /products?category=&search=`, `GET /ingredients?filter=low|expiring|out&search=`, `GET /orders?status=`.

---

## Estrutura do projeto

```
.
├── Ai/                       # Agente de IA, handbook e consultas de negócio
│   ├── Agent.php
│   ├── BusinessData.php
│   ├── Handbook.php
│   └── Tools.php
├── backend/                  # API Laravel
│   ├── app/Http/Controllers/ # Auth, Orders, Products, Stock, Users, Reports, IA...
│   ├── app/Models/           # Product, Ingredient, Order, User, StoreSession...
│   ├── database/migrations/
│   ├── database/seeders/
│   ├── routes/api.php
│   └── tests/
└── frontend/                 # Painel React + Vite
    ├── src/pages/            # Login, Orders, History, Products, Stock, AdminPanel, Reports, Profile
    ├── src/components/       # Cards, detalhes, sidebar, toolbar, modais
    ├── src/components/ui/    # Modal, DeleteConfirmModal, StatusBadge, SegmentedControl...
    ├── src/context/          # Tema e notificações
    ├── src/hooks/            # Auto-dismiss, mobile, foco
    ├── src/lib/              # Status, formatação, exportação, sons
    ├── src/Services/api.ts   # Cliente Axios (baseURL da API)
    └── src/styles/
```

---

## Comandos úteis

| Comando | Local | Finalidade |
|---|---|---|
| `npm run dev` | `frontend/` | Servidor de desenvolvimento (Vite) |
| `npm run build` | `frontend/` | Type-check (`tsc -b`) + build de produção |
| `npm run lint` | `frontend/` | Lint com Oxlint |
| `npm run preview` | `frontend/` | Serve o build gerado |
| `php artisan serve` | `backend/` | Servidor da API |
| `php artisan migrate --seed` | `backend/` | Banco + usuários de demonstração |
| `php artisan queue:work` | `backend/` | Processamento da fila |
| `composer test` | `backend/` | Testes com PHPUnit |

---

## Validação e testes

Antes de enviar alterações, valide os dois lados:

```bash
cd frontend && npx tsc -b && npx vite build
cd backend && composer test
```

Também vale conferir no navegador os fluxos de login, pedidos, exclusões, filtros, gráficos e os temas claro/escuro. Use **Cmd/Ctrl + Shift + R** para descartar o cache do Vite após mudanças recentes.

---

## Documentação adicional

- `backend/README.md` — notas específicas do Laravel
- `Ai/Agent.md` — comportamento e ferramentas do assistente de IA
- `frontend/README.md` — configuração do template Vite/React

## Equipa e suporte

Isabella Avelina · Isadora Burgos · Pedro-William

E-mail: ippsolutionpragma@gmail.com
