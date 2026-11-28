# AgendaPro

## Identificação da aluna

- **Nome:** Luma Silva
- **Número:** 31

## Sobre o projeto

A AgendaPro é um sistema web desenvolvido para facilitar o gerenciamento e a organização de contatos pessoais e profissionais, oferecendo uma interface intuitiva e recursos de administração.

## Funcionalidades implementadas

- Cadastro e autenticação de usuários.
- Recuperação de senha.
- Controle de acesso por níveis de usuário.
- Ativação e desativação de contas pelo administrador.
- Cadastro, edição, visualização e exclusão de contatos.
- Organização dos contatos por categorias: Pessoal, Trabalho e Outros.
- Inclusão de fotos e informações dos contatos.
- Dashboard com informações gerais do sistema.
- Interface personalizada e responsiva.

## Tecnologias utilizadas

- PHP 8.4
- Laravel 13
- MySQL
- HTML
- CSS
- JavaScript
- Tailwind CSS
- Vite
- Git e GitHub

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone URL_DO_REPOSITORIO
```

### 2. Entrar na pasta do projeto

```bash
cd AgendaPro
```

### 3. Instalar as dependências do PHP

```bash
composer install
```

### 4. Configurar o ambiente

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure o arquivo `.env` com os dados do seu banco de dados MySQL.

### 5. Gerar a chave da aplicação

```bash
php artisan key:generate
```

### 6. Criar as tabelas do banco de dados

```bash
php artisan migrate
```

### 7. Instalar as dependências do JavaScript

```bash
npm install
```

### 8. Compilar os arquivos

```bash
npm run build
```

### 9. Iniciar o servidor

```bash
php artisan serve
```

Acesse o endereço indicado no terminal para utilizar a aplicação.

---

**Projeto AgendaPro — Desenvolvido com Laravel e MySQL.**