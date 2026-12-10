# Evel · Loja virtual do ateliê

Vitrine online do **Ateliê Evel**, um ateliê 100% capixaba de moda feita à mão. O visitante vê o catálogo, escolhe tamanho e cor e fecha o pedido pelo **WhatsApp**. A dona do ateliê gerencia tudo (cadastro, edição e exclusão de peças, com fotos) por um **painel administrativo protegido por login**.

🔗 **Site no ar:** [evel-landing.vercel.app](https://evel-landing.vercel.app)
🔐 **Painel administrativo:** [evel-landing.vercel.app/admin/login](https://evel-landing.vercel.app/admin/login)
⚙️ **Repositório da API (back-end):** [juancunhaoliveira93-cloud/api-loja](https://github.com/juancunhaoliveira93-cloud/api-loja)

![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black)

---

## ✨ Funcionalidades

**Para o cliente (público)**
- Vitrine com todas as peças, preço, descrição e **carrossel de fotos** por produto.
- Escolha de **tamanho** (com a tabela de medidas do ateliê) e **cor**.
- Botão **"Comprar pelo WhatsApp"**, que abre a conversa já com a mensagem pronta (produto, tamanho e cor).
- Tela de espera amigável e **nova tentativa automática** quando a API está acordando (veja [Disponibilidade](#-disponibilidade-e-ping-periódico)).
- Layout responsivo (celular, tablet e desktop).

**Para a administradora (área restrita)**
- Login com e-mail e senha.
- **Cadastrar** produtos com até 8 fotos, tamanhos e cores (inclusive cores personalizadas).
- **Editar** produtos, adicionar novas fotos e remover as antigas.
- **Excluir** produtos.
- Sessão com expiração: ao vencer, o painel desloga e leva para o login automaticamente.

---

## 🧰 Tecnologias

### Front-end
| Tecnologia | Uso |
|---|---|
| **Angular 21** (standalone components) | Estrutura da aplicação e rotas |
| **TypeScript** | Linguagem |
| **Signals** (modo *zoneless*) | Estado reativo sem `zone.js` |
| **RxJS** | Requisições HTTP, nova tentativa e tempo limite |
| **Reactive Forms / Template-driven Forms** | Formulários do painel e escolha de tamanho/cor |
| **HttpClient + Interceptor** | Envio do token JWT nas rotas protegidas |
| **SCSS** | Estilização responsiva |
| **Vitest** | Testes unitários |

### Back-end
| Tecnologia | Uso |
|---|---|
| **Java 21 + Spring Boot 4** | API REST |
| **Spring Security + JWT** | Autenticação e autorização (perfil ADMIN); senhas com **BCrypt** |
| **MongoDB (Atlas)** | Banco de dados dos produtos |
| **Maven** | Build e gerenciamento de dependências |
| **Docker** | Empacotamento da API para o deploy |
| **Cloudinary** | Armazenamento e entrega das fotos |

### Infraestrutura
| Serviço | Uso |
|---|---|
| **Vercel** | Hospedagem do front-end (deploy automático a cada `push`) |
| **Render** | Hospedagem da API Spring Boot (Web Service com Docker) |
| **Cloudinary** | Hospedagem das imagens (CDN) |
| **cron-job.org** | Ping periódico para manter a API acordada |

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    V[Visitante / Admin] -->|navegador| F[Front-end Angular<br/>Vercel]
    F -->|HTTPS + JSON / multipart| A[API Spring Boot<br/>Render]
    A -->|dados dos produtos| M[(MongoDB Atlas)]
    A -->|upload e exclusão de fotos| C[Cloudinary]
    C -.->|URLs das imagens| F
    P[cron-job.org] -->|GET /api/produtos<br/>a cada 10 min| A
    F -->|abre conversa| W[WhatsApp]
```

### Rotas da API

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `POST` | `/api/auth/login` | Público | Autentica e devolve o token JWT |
| `GET` | `/api/produtos` | **Público** | Lista os produtos da vitrine |
| `POST` | `/api/produtos` | Admin | Cadastra produto (dados + fotos) |
| `PUT` | `/api/produtos/{id}` | Admin | Atualiza produto (dados, fotos novas e remoção de fotos) |
| `DELETE` | `/api/produtos/{id}` | Admin | Exclui produto |

---

## 🖼️ Como as imagens funcionam (Cloudinary)

O Cloudinary é usado **somente no back-end**. O front-end nunca conversa com ele diretamente e não guarda nenhuma chave.

1. No painel, a administradora escolhe as fotos e o front as envia para a **API** dentro de um `multipart/form-data`.
2. A API (`CloudinaryService`) envia cada foto ao **Cloudinary** e recebe de volta a **URL segura** e o **public id** da imagem.
3. A API grava no MongoDB só os **dados do produto e as URLs** das fotos (a imagem em si fica no Cloudinary).
4. A vitrine recebe essas URLs pela API e as exibe nas tags de imagem. As imagens são entregues pela **CDN** do Cloudinary, com carregamento rápido.
5. Ao **remover uma foto** ou **excluir um produto**, a API usa o *public id* para apagar a imagem do Cloudinary, sem deixar arquivos órfãos.

Por isso as credenciais do Cloudinary ficam apenas nas configurações da API (`application.properties` / variáveis de ambiente no Render):

```properties
cloudinary.cloud-name=...
cloudinary.api-key=...
cloudinary.api-secret=...
```

> ⚠️ Nunca publique essas chaves no GitHub. Configure-as como variáveis de ambiente no Render.

---

## 🔒 Segurança

- **JWT (JSON Web Token)** com data de expiração, gerado no login.
- Rotas de escrita (`POST`, `PUT`, `DELETE`) exigem o perfil **ADMIN**.
- A **listagem pública** de produtos não exige token e não passa pelo filtro de autenticação. Assim, um token vencido nunca derruba a vitrine.
- O front **não envia token** na listagem pública nem no login, **descarta tokens vencidos** automaticamente e redireciona para `/admin/login` quando a API recusa o token.
- **CORS** liberado apenas para o domínio do front-end.
- Senhas e chaves ficam em variáveis de ambiente, fora do código.

---

## ⏱️ Disponibilidade e ping periódico

A API roda no **plano gratuito do Render**, que **coloca o serviço para dormir após 15 minutos sem receber requisições**. Quando isso acontece, a primeira visita seguinte espera cerca de 1 minuto até a API "acordar" (*cold start*).

Para evitar essa espera durante o horário de maior movimento, o projeto usa o **[cron-job.org](https://cron-job.org)**, um serviço gratuito de tarefas agendadas:

| Configuração | Valor |
|---|---|
| URL chamada | `GET https://api-loja-9224.onrender.com/api/produtos` |
| Frequência | A cada **10 minutos** |
| Horário | Das **08h às 23h50** (fuso `America/Sao_Paulo`) |
| Madrugada | Desligado, para economizar as horas gratuitas do Render |

**Para que serve:** o ping mantém a API acordada durante o dia, e os clientes veem a vitrine carregar rápido. Como é só uma requisição de leitura a uma rota pública, ele não exige login nem altera nenhum dado.

**E se alguém acessar de madrugada?** O front-end está preparado para isso: mostra uma mensagem explicando que a vitrine está sendo preparada, **tenta novamente de forma automática** (até 3 vezes) e, se necessário, oferece o botão **"Tentar novamente"**.

> Para uma operação sem nenhum *cold start*, basta migrar a API para uma instância paga do Render. Nenhuma mudança de código é necessária.

---

## 🚀 Como executar localmente

### Pré-requisitos
- Node.js (versão compatível com Angular 21) e npm
- Java 21, para a API (o projeto inclui o Maven Wrapper, `./mvnw`)
- Conta no MongoDB (Atlas) e no Cloudinary, para rodar a API completa

### Front-end

```bash
git clone https://github.com/nataliapianca/evel-landing.git
cd evel-landing
npm install
ng serve
```

Acesse `http://localhost:4200/`.

Para testar a vitrine com a API local, ajuste a URL da API no `produto.service.ts` e no `auth.service.ts`.

### Back-end

```bash
git clone https://github.com/juancunhaoliveira93-cloud/api-loja.git
cd api-loja
# Copie o .env.example para .env, preencha as variáveis (MongoDB, JWT, Cloudinary) e carregue no terminal
set -a && source .env && set +a
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`. O passo a passo completo, com todas as variáveis de ambiente, está no [README da API](https://github.com/juancunhaoliveira93-cloud/api-loja).

### Outros comandos do front

```bash
ng build     # build de produção na pasta dist/
ng test      # testes unitários (Vitest)
```

---

## 🌐 Deploy

| Parte | Plataforma | Como publica |
|---|---|---|
| Front-end | Vercel | Automático a cada `push` na branch principal |
| API | Render | Automático a cada `push` na branch principal |
| Imagens | Cloudinary | Upload feito pela API |
| Ping | cron-job.org | Tarefa agendada (configuração no painel do serviço) |

---

## 📁 Estrutura do front-end

```
src/app/
├── admin/                    # Login, dashboard e AuthService
├── components/
│   ├── produtos/             # Vitrine pública
│   └── admin-produto/        # Cadastro e edição de produtos
├── core/
│   ├── interceptors/         # authInterceptor (token JWT)
│   └── services/             # ProdutoService, WhatsappService
└── shared/                   # Modelos e componentes reutilizáveis (carrossel)
```

---

## 💻 Autoria

Projeto desenvolvido por **Juan Carlos Oliveira da Cunha** para o **Ateliê Evel**.

🔗 [LinkedIn](https://www.linkedin.com/in/juancunhaoliveira) · [GitHub (API)](https://github.com/juancunhaoliveira93-cloud)
