# Meu Comércio (Pi_1ano)

**Sistema de gestão para pequenas lojas.**

Projeto integrador do curso técnico em Desenvolvimento de Sistemas (Senac), reunindo as disciplinas de Algoritmos, Programação Orientada a Objetos, Banco de Dados e Requisitos.

Pequenos comércios costumam controlar estoque, vendas e produtos no caderno ou em planilhas, e perdem o controle do que entra, do que sai e de quem comprou. O **Meu Comércio** resolve isso com um sistema que roda no próprio computador do lojista: o **gestor** cadastra produtos, controla o estoque e acompanha os pedidos, e o **cliente** escolhe produtos, monta o carrinho e acompanha suas compras.

---

## Sumário

1. [Funcionalidades](#funcionalidades)
2. [Requisitos do sistema](#requisitos-do-sistema)
3. [Tecnologias](#tecnologias)
4. [Como rodar](#como-rodar)
5. [Banco de dados](#banco-de-dados)
6. [Estrutura do projeto](#estrutura-do-projeto)
7. [API](#api)
8. [Regras de negócio e validações](#regras-de-negócio-e-validações)
9. [Documentação (UML e SQL)](#documentação-uml-e-sql)
10. [Limitações conhecidas](#limitações-conhecidas)
11. [Equipe e licença](#equipe-e-licença)

---

## Funcionalidades

### Cliente
- Criar a própria conta e entrar no sistema
- Ver os produtos, buscar por nome e ver o que está esgotado ou acabando
- Montar o carrinho e finalizar o pedido
- Acompanhar os próprios pedidos e cancelar os que ainda estão pendentes
- **Meu histórico:** ver tudo o que ele mesmo fez no sistema

### Gestor
- **Painel geral** com atalhos e resumo de produtos e pedidos
- **Produtos:** cadastrar, editar, excluir e dar entrada de estoque
- **Clientes:** cadastrar, editar e excluir
- **Pedidos:** criar pedidos para um cliente, concluir, cancelar e excluir
- **Histórico:** ver as ações de **todos** os usuários, com filtro por usuário, item, ação e data

### Histórico
Toda ação importante (entrar, criar, editar, excluir, estocar, concluir e cancelar) é gravada com **quem** fez, **o quê**, **em qual item** e **quando**. O gestor vê tudo; o cliente vê apenas o próprio histórico.

---

## Requisitos do sistema

Do documento de requisitos do projeto:

**Requisitos funcionais**

| # | Requisito |
|---|-----------|
| RF1 | O sistema deve permitir o cadastro e login de usuário |
| RF2 | O sistema deve permitir o gerenciamento de produtos, clientes e pedidos |
| RF3 | O sistema deve permitir a alteração do status do pedido |
| RF4 | O sistema deve validar dados |
| RF5 | O sistema deve calcular valores totais dos pedidos |

**Requisitos não funcionais**

| # | Requisito | Como é atendido |
|---|-----------|-----------------|
| RNF1 | Encriptar senhas | Senhas guardadas com hash PBKDF2-SHA256 e sal aleatório (`Services/SenhaHasher.cs`) |
| RNF2 | Disponível de acordo com a vontade do gerente | O gestor liga e desliga o sistema (`dotnet run` / `Ctrl+C`) |
| RNF3 | Rodar localmente | Servidor em `http://localhost:5000` |
| RNF4 | Conectar-se ao banco de dados e à interface | API em C# conectada ao banco via Entity Framework Core e à tela HTML via JSON |

---

## Tecnologias

| Parte | Tecnologia |
|-------|------------|
| Linguagem | C# (.NET 10) |
| Servidor / API | ASP.NET Core (Minimal API) |
| Acesso ao banco | Entity Framework Core 10 (migrations) |
| Banco de dados | MySQL 8 (ou SQLite, veja [Banco de dados](#banco-de-dados)) |
| Interface | HTML, CSS e JavaScript puro, em um único arquivo (`wwwroot/index.html`) |
| Senhas | PBKDF2 (`Rfc2898DeriveBytes`) |

---

## Como rodar

### O que instalar

- [.NET SDK 10](https://dotnet.microsoft.com/download) (confira com `dotnet --version`)
- [MySQL 8](https://dev.mysql.com/downloads/mysql/) em execução na sua máquina (não precisa se usar SQLite)
- [Git](https://git-scm.com/) e o VS Code (opcional)
- Ferramenta do Entity Framework (só se for criar ou aplicar migrations à mão):
  `dotnet tool install --global dotnet-ef`

### Passo a passo

```bash
# 1. Baixar o projeto
git clone https://github.com/Josuejose11/Pi_1ano.git
cd Pi_1ano

# 2. (MySQL) Abra Data/AppDbContext.cs e ajuste usuário e senha do seu MySQL
#    (veja a seção "Banco de dados")

# 3. Rodar
dotnet restore
dotnet run
```

Ao iniciar, o sistema **cria o banco e as tabelas sozinho** (aplica as migrations) e cadastra o gestor inicial.

Depois é só abrir **http://localhost:5000** no navegador.

### Primeiro acesso

| Perfil | E-mail | Senha |
|--------|--------|-------|
| Gestor | `gestor@outlook.com` | `gestor123` |

Para testar como cliente, use "Criar conta" na tela de entrada. O e-mail precisa ser `@gmail.com`, `@hotmail.com`, `@outlook.com` ou `@yahoo.com`, e a senha precisa ter de 6 a 10 caracteres.

### Modo demonstração (sem servidor)

Se você abrir o arquivo `wwwroot/index.html` direto no navegador (duplo clique), a tela funciona sozinha, guardando os dados no próprio navegador. Serve para mostrar o visual sem instalar nada. Os dados desse modo **não** vão para o banco de dados.

O HTML descobre sozinho em qual modo está: ele chama `/api/ping`; se o servidor C# responder, usa o banco de verdade.

---

## Banco de dados

A conexão fica em `Data/AppDbContext.cs`, no método `OnConfiguring`.

**MySQL (padrão do projeto)**

```csharp
optionsBuilder.UseMySQL(
    "Server=localhost;Database=sistema_pedidos;user=root;password=SUA_SENHA;"
);
```

**SQLite (alternativa, não precisa instalar banco)**

```csharp
optionsBuilder.UseSqlite("Data Source=sistema_pedidos.db");
```

> **Importante:** as migrations são específicas de cada banco. Se trocar de MySQL para SQLite (ou o contrário), apague a pasta `Migrations/` e o banco antigo e gere de novo:
> ```bash
> dotnet ef migrations add Inicial
> dotnet run
> ```

**Usando o script SQL em vez das migrations:** o arquivo [`docs/banco_de_dados.sql`](docs/banco_de_dados.sql) cria o mesmo banco (tabelas, chaves, índices, views e dados de exemplo) para MySQL. Use o script **ou** as migrations, nunca os dois no mesmo banco.

### Tabelas

| Tabela | Para que serve |
|--------|----------------|
| `Usuarios` | Clientes e gestores (coluna `Tipo`), e-mail único, senha em hash |
| `Produtos` | Nome, preço e estoque |
| `Pedidos` | Data, status, valor total e o cliente dono do pedido |
| `ItensPedido` | Itens de cada pedido, com o preço copiado na hora da compra |
| `Historico` | Registro de quem fez o quê e quando |

---

## Estrutura do projeto

```
Pi_1ano/
├── Program.cs                 # liga o servidor, registra serviços e rotas
├── Pi_1ano.csproj             # pacotes e versão do .NET
├── wwwroot/
│   └── index.html             # toda a interface (cliente e gestor)
├── Models/                    # classes que viram tabelas
│   ├── Usuario.cs
│   ├── Produto.cs
│   ├── Pedidos.cs             # Pedido e ItemPedido
│   └── Historico.cs
├── Data/
│   ├── AppDbContext.cs        # conexão e relacionamentos do banco
│   └── DbInicial.cs           # aplica migrations e cria o gestor inicial
├── Services/                  # regras de negócio
│   ├── ProdutosService.cs
│   ├── PedidoService.cs
│   ├── UsuarioService.cs
│   ├── HistoricoService.cs
│   └── SenhaHasher.cs
├── Validators/                # validação de dados
│   ├── ProdutosValidator.cs
│   └── UsuarioValidator.cs
├── API/                       # rotas que o HTML chama
│   ├── LoginEndpoints.cs
│   ├── ProdutoEndpoints.cs
│   ├── ClienteEndpoints.cs
│   ├── PedidoEndpoints.cs
│   ├── HistoricoEndpoints.cs
│   └── Resposta.cs
├── Migrations/                # histórico de criação do banco (Entity Framework)
└── docs/
    ├── UML.md                 # diagramas UML
    ├── diagramas/             # imagens PNG e código-fonte dos diagramas
    └── banco_de_dados.sql     # script do banco (MySQL)
```

**Como as camadas conversam:** `index.html` → `API/` → `Services/` (+ `Validators/`) → `AppDbContext` → banco de dados.

---

## API

Todas as respostas são JSON. Em caso de erro, o formato é sempre `{ "erro": "mensagem" }`, com o status HTTP correspondente (400 dado inválido, 401 login incorreto, 403 sem permissão, 404 não existe, 409 conflito).

O HTML envia o cabeçalho `X-Usuario-Id` (id de quem fez login) em todas as chamadas. É por ele que o servidor sabe quem executou cada ação para gravar o histórico e decidir o que cada perfil pode ver.

| Método | Rota | O que faz |
|--------|------|-----------|
| GET | `/api/ping` | Diz se o servidor está no ar |
| POST | `/api/login` | Entra no sistema (`email`, `senha`, `tipo`) |
| GET | `/api/produtos` | Lista os produtos |
| GET | `/api/produtos/buscar?nome=` | Busca produtos por nome |
| POST | `/api/produtos` | Cadastra produto |
| PUT | `/api/produtos/{id}` | Edita nome, preço e estoque |
| DELETE | `/api/produtos/{id}` | Exclui (só se não estiver em nenhum pedido) |
| POST | `/api/produtos/{id}/estoque` | Soma unidades ao estoque |
| GET | `/api/clientes` | Lista clientes, com a quantidade de pedidos de cada um |
| POST | `/api/clientes` | Cria cliente (também usada no "Criar conta") |
| PUT | `/api/clientes/{id}` | Edita (senha em branco mantém a atual) |
| DELETE | `/api/clientes/{id}` | Exclui (só se não tiver pedidos) |
| GET | `/api/pedidos?clienteId=` | Lista pedidos (filtra por cliente, se informado) |
| POST | `/api/pedidos` | Cria pedido (`clienteId` e lista de `itens`) |
| PUT | `/api/pedidos/{id}/status` | Muda para `Concluído` ou `Cancelado` |
| DELETE | `/api/pedidos/{id}` | Exclui o pedido |
| GET | `/api/historico?nome=&tipo=&acao=&de=&ate=&limite=` | Lista o histórico (gestor: tudo; cliente: só o próprio) |
| GET | `/api/historico/buscar?nome=` | Busca por nome de usuário (só gestor) |
| POST | `/api/historico` | Anotação manual no histórico (só gestor) |

Não existe alterar nem apagar histórico, de propósito.

---

## Regras de negócio e validações

**Pedidos**
- Ao criar um pedido, o estoque de cada produto é **baixado**; se faltar estoque, o pedido não é criado.
- O mesmo produto repetido no pedido vira uma linha só, com a quantidade somada.
- O preço do produto é **copiado** para o item na hora da compra: mudar o preço depois não altera pedidos antigos.
- O total é a soma de `quantidade × preço` de cada item.
- Status: `Pendente` → `Concluído` ou `Cancelado`. Depois de concluído ou cancelado, não muda mais.
- Cancelar um pedido **devolve** os itens ao estoque.
- O banco recusa excluir um cliente que tem pedidos e um produto que aparece em pedidos.

**Validações**
- Nome: precisa ter ao menos uma letra; espaços repetidos são removidos e a primeira letra vira maiúscula.
- E-mail: único no sistema e de um dos provedores `@gmail.com`, `@hotmail.com`, `@outlook.com` ou `@yahoo.com`.
- Senha: de 6 a 10 caracteres, guardada apenas como hash.
- Preço: maior que zero e com no máximo 2 casas decimais.
- Estoque: número inteiro.

---

## Documentação (UML e SQL)

| Arquivo | Conteúdo |
|---------|----------|
| [`docs/UML.md`](docs/UML.md) | Classes, modelo conceitual, camadas, casos de uso, estados do pedido e sequência de "finalizar pedido" |
| [`docs/diagramas/`](docs/diagramas/) | Imagens PNG e código-fonte (`.mmd`) dos diagramas |
| [`docs/banco_de_dados.sql`](docs/banco_de_dados.sql) | Script MySQL com tabelas, chaves, índices, views e dados de exemplo |

![Diagrama de classes](docs/diagramas/classes.png)

---

## Limitações conhecidas

Projeto de curso, feito para rodar localmente. Para uso em produção faltaria:

- **Autenticação real.** O servidor confia no cabeçalho `X-Usuario-Id`, que pode ser forjado. O correto é o login devolver um token (JWT) ou cookie de sessão e o servidor validar a cada chamada.
- **Proteção das rotas por perfil.** Hoje as rotas de gestão (produtos, clientes, status de pedido) não conferem se quem chamou é gestor; só o histórico faz essa checagem.
- **Controle de concorrência.** Dois pedidos feitos ao mesmo tempo para o último item do estoque podem passar.
- **HTTPS e configuração por ambiente.** A conexão com o banco e a porta estão fixas no código.
- **Testes automatizados.**

---

## Equipe e licença

Desenvolvido por **Josué José Fernandes** ([@Josuejose11](https://github.com/Josuejose11)) e [@PedroFelipeLima](https://github.com/PedroFelipeLima), alunos do curso técnico do Senac.

Distribuído sob a licença MIT. Veja o arquivo [`LICENSE`](LICENSE).