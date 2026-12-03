# Hamburgueria Pão & Magia

Projeto acadêmico desenvolvido ao longo de um ano na disciplina **Técnicas Avançadas de Desenvolvimento Web (TADW)**. O sistema simula a operação de uma hamburgueria: clientes podem consultar o cardápio, montar pedidos e acompanhar vendas; usuários administrativos têm telas para gerenciar produtos, clientes, vendas e estoque.

> **Status:** projeto acadêmico em desenvolvimento. A integração de pagamento via PIX está implementada como fluxo experimental e depende de credenciais e ajustes de configuração; não considere o sistema pronto para produção.

## Funcionalidades

### Para clientes

- Cadastro e autenticação por e-mail e senha, além de login com Google.
- Cadastro de dados de cliente, incluindo telefone e endereço.
- Consulta do cardápio por categorias, visualização de produtos e pesquisa por nome.
- Carrinho baseado em sessão, com inclusão, remoção e resumo da compra.
- Finalização de pedido com taxa de entrega e seleção de endereço no mapa.
- Consulta do histórico de pedidos e seus status.
- Verificação de e-mail e fluxo de recuperação de senha por código.

### Para administração e equipe

- Cadastro, edição, listagem e inativação de produtos.
- Associação de produtos a ingredientes e controle de quantidades em estoque.
- Consulta e manutenção de clientes, usuários e vendas.
- Perfis de acesso representados no código pelos tipos `a` (administração), `b` (equipe) e `c` (cliente).

### Pagamentos

O projeto contém um serviço Node.js com Express que solicita a criação de pagamentos PIX ao Mercado Pago. O PHP exibe o QR Code e o código copia e cola; um webhook está previsto para atualizar o status da venda após confirmação. Essa integração exige configuração adicional e validação antes de qualquer uso real (veja [Configuração e segurança](#configuração-e-segurança)).

## Tecnologias

- **PHP 8.1 + Apache**, com `mysqli` para acesso ao banco.
- **MariaDB 10.5** para persistência relacional.
- **Node.js**, Express e SDK do Mercado Pago para o serviço de pagamento.
- **Google API Client para PHP** para autenticação Google.
- HTML, CSS e JavaScript; a interface também referencia Bootstrap, Font Awesome, Leaflet/OpenStreetMap e Google Fonts.
- Docker Compose para iniciar PHP/Apache, banco de dados e Adminer.

## Estrutura do repositório

```text
.
├── Dockerfile                 # Imagem PHP 8.1 com Apache e mysqli
├── docker-compose.yml         # PHP, MariaDB e Adminer
├── package.json               # Dependências Node do serviço PIX
├── codigo/
│   ├── controle/              # Conexão, funções de domínio e ações de cadastro/edição
│   │   ├── funcoes.php        # Acesso a dados e regras da aplicação
│   │   ├── conexao.php        # Conexão MySQL/MariaDB
│   │   └── tests/             # Scripts PHP de teste de funções
│   ├── public/                # Páginas PHP servidas pelo Apache
│   │   ├── css/               # Estilos das páginas
│   │   ├── assets/            # Imagens, ícones e imagens de produtos
│   │   ├── server.js          # Serviço Express para criação de PIX
│   │   ├── googlelogin.php    # Início do fluxo de login Google
│   │   └── webhook.php        # Recebimento de notificações de pagamento
│   ├── vendor/                # Dependências PHP instaladas pelo Composer
│   └── composer.json          # Dependência google/apiclient
├── documentacao/
│   ├── banco.sql              # Criação do schema e carga inicial
│   ├── inserts.sql            # Dados de exemplo para produtos e operação
│   ├── banco.png              # Diagrama/representação do banco
│   └── hamburgueria.mwb       # Modelo editável do MySQL Workbench
└── erros/                     # Anotações históricas de desenvolvimento
```

### Organização da aplicação

As páginas em `codigo/public/` formam a interface e incluem a página inicial (`index.php`), cardápio, carrinho, perfil e pedidos. Elas usam as funções de `codigo/controle/funcoes.php`, que concentra consultas e operações sobre produtos, usuários, vendas e estoque; os scripts em `controle/` recebem ações dos formulários. O banco organiza esses dados em tabelas como `usuario`, `cliente`, `produto`, `armazenamento`, `venda`, `item_venda`, `ingrediente` e `pagamento`.

O fluxo de compra usa a sessão PHP para manter o carrinho. Na finalização, a aplicação grava a venda e seus itens e encaminha para `pagamentoPix.php`; essa página chama o serviço Node em `/criar-pix`, que usa o SDK Mercado Pago. O arquivo `webhook.php` contém a lógica prevista para atualizar vendas quando o pagamento for aprovado.

## Como executar localmente

### Requisitos

- Docker e Docker Compose.
- Composer para instalar dependências PHP, se `codigo/vendor/` não estiver disponível ou atualizado.
- Node.js e npm para o serviço de pagamento.

### 1. Subir a aplicação PHP e o banco

Na raiz do repositório:

```bash
docker compose up --build
```

A aplicação PHP fica disponível em <http://localhost:83/public/index.php> e o Adminer em <http://localhost:8080>. O Compose publica o MariaDB na porta `3307` do host. O arquivo `documentacao/banco.sql` é montado como script de inicialização do banco; a imagem MariaDB executa esse tipo de script ao criar um banco novo.

A configuração atual de banco está definida em `docker-compose.yml` e `codigo/controle/conexao.php`. Para instalar/atualizar as dependências PHP no ambiente local, use Composer dentro de `codigo/`:

```bash
cd codigo
composer install
```

### 2. Serviço PIX (opcional)

Na raiz do repositório, instale os pacotes Node e inicie o serviço:

```bash
npm install
ACCESS_TOKEN="seu_access_token_de_teste" node codigo/public/server.js
```

O serviço escuta na porta `3000`. O token é lido de `ACCESS_TOKEN` via `dotenv`; crie um arquivo `.env` **fora de `codigo/public/`** se preferir não passá-lo na linha de comando. O fluxo PIX não estará utilizável até que as credenciais, a URL do serviço acessível pelo PHP e a URL pública do webhook estejam corretamente configuradas.

> O Compose não inclui o serviço Node. Além disso, `localhost` dentro do container PHP aponta para o próprio container, não para o host onde o Node esteja rodando. Para testar o pagamento com PHP em Docker, configure a comunicação entre os serviços/host e ajuste a URL usada por `pagamentoPix.php`.

## Banco de dados

O schema e os dados iniciais estão em `documentacao/banco.sql`; `documentacao/inserts.sql` contém dados de exemplo adicionais. O diagrama em imagem e o modelo editável do Workbench estão em `documentacao/`. As tabelas principais cobrem cadastro e perfil de clientes, catálogo, estoque/ingredientes, vendas/itens e pagamentos.

## Testes

Há scripts PHP em `codigo/controle/tests/` voltados a operações de cadastro, edição, pesquisa e listagem. Eles dependem de uma conexão e de dados de banco compatíveis; não há uma suíte configurada para execução automática no projeto. O script `test` do `package.json` é apenas um placeholder e termina com erro (“no test specified”).

## Configuração e segurança

**Antes de publicar, compartilhar ou executar o projeto fora de um ambiente descartável:**

- O histórico/código contém credenciais e tokens de serviços (incluindo integração Google, e-mail e pagamento) e credenciais de banco de desenvolvimento. **Revogue e gere novos segredos** nos respectivos provedores; não reutilize os valores já versionados.
- Mova Client ID/Client Secret do Google, credenciais SMTP, token do Mercado Pago e dados do banco para variáveis de ambiente ou um gerenciador de segredos. Não coloque arquivos `.env` sob `codigo/public/` nem os versione.
- Configure URLs de redirecionamento OAuth e webhook para seu ambiente e use credenciais de sandbox durante os testes.
- A URL de notificação do Mercado Pago no serviço Node é um exemplo (`https://seusite.com/webhook.php`) e o webhook PHP também precisa ser configurado com segurança e credenciais válidas.
- O endereço alterado no mapa da tela de finalização é atualizado visualmente no navegador; o código atual não o envia junto ao pedido nem o persiste no cadastro do cliente.
- Este repositório documenta uma aplicação didática: revise autenticação, autorização, validação, tratamento de uploads, configuração e integração de pagamentos antes de qualquer implantação pública.

## Contexto acadêmico

Projeto realizado como atividade prática de **Técnicas Avançadas de Desenvolvimento Web**, reunindo interface web, autenticação, persistência relacional, gerenciamento de pedidos e experimentação com integração de pagamento. Os dados e cadastros incluídos no SQL são destinados a desenvolvimento/demonstração.
