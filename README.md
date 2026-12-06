# 🤖 Assistente de Cadastro e Gerenciamento de Produtos

## 📌 Sobre o projeto

Este projeto consiste no desenvolvimento de um agente de Inteligência Artificial para cadastro e gerenciamento de produtos em um banco de dados, utilizando automação com n8n, modelo Gemini e Supabase.

O assistente permite que o usuário interaja por meio de um chat em linguagem natural para realizar operações de gerenciamento de produtos de forma prática e intuitiva.

## 🎯 Objetivo

Desenvolver um agente inteligente capaz de executar operações CRUD (Create, Read, Update e Delete), integrando ferramentas de automação e banco de dados.

### ⚙️ Tecnologias utilizadas

* n8n: criação e orquestração do workflow de automação.
* Google Gemini: modelo de Inteligência Artificial responsável pela interpretação das solicitações dos usuários.
* Supabase: banco de dados utilizado para armazenar e gerenciar os produtos.

### 🚀 Funcionalidades

O agente oferece quatro operações principais:

* Create (Criar): cadastro de novos produtos com nome, preço, código EAN e quantidade em estoque.
* Read (Consultar): consulta de produtos cadastrados por meio de seu identificador (ID).
* Update (Atualizar): atualização das informações de produtos existentes.
* Delete (Excluir): exclusão de produtos mediante confirmação do usuário.

### 🗄️ Estrutura dos dados

A tabela produtos, no Supabase, utiliza os seguintes campos:

Campo	Tipo
id	bigint
created_at	timestamptz
produto	text
preco	numeric
ean	text
estoque	integer

### 🔄 Funcionamento do workflow

1. O usuário envia uma solicitação pelo chat.
2. O Chat Trigger recebe a mensagem.
3. O agente de IA interpreta a intenção do usuário.
4. O Gemini auxilia na interpretação e seleção da ferramenta adequada.
5. O n8n executa a operação correspondente no Supabase.
6. O resultado é apresentado ao usuário no chat.

O workflow utiliza memória simples para manter o contexto da interação.

## 💬 Teste o agente

Acesse o chat público e experimente as funcionalidades do assistente:

[Acessar o chat e testar o agente]([SEU_LINK](https://ludmilaalcarvalho.app.n8n.cloud/webhook/ea9d8ea5-bbd2-4550-a7f2-b9de4a5a34b3/chat)
Sugestões de testes:

* Cadastre um novo produto.
* Consulte um produto pelo ID.
* Atualize o preço ou a quantidade em estoque.
* Solicite a exclusão de um produto e confirme a operação.

## 📁 Arquivo do projeto

O repositório contém o arquivo JSON exportado do workflow do n8n:

assistente_de_cadastro_e_gerenciamento_de_produtos.json

Esse arquivo permite importar a estrutura do fluxo para outra instância do n8n. Para executá-lo, é necessário configurar as próprias credenciais do Gemini e do Supabase.

🔐 Segurança

As credenciais e chaves de acesso utilizadas na integração com os serviços externos devem ser configuradas diretamente no ambiente do n8n. Não compartilhe chaves secretas ou informações sensíveis no repositório.

👩‍💻 Autoria

Projeto desenvolvido como atividade prática de aplicação de Inteligência Artificial, automação de processos e integração com banco de dados.

Tecnologias: n8n | Google Gemini | Supabase
