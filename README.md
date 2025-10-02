# Aplicativo de Gerenciamento de Tarefas

Este é um aplicativo simples de gerenciamento de tarefas desenvolvido com Laravel para fins educacionais.

## Pré-requisitos

- PHP 8.3 ou superior
- Composer
- SQLite (banco de dados padrão)
- Node.js e npm (para recursos do frontend)

## Configuração

1. Clone o repositório:
```
git clone https://github.com/seunomedeusuario/gerenciamento-de-tarefas.git
cd gerenciamento-de-tarefas
```

2. Instale as dependências do PHP:
```
composer install
```

3. Copie o arquivo `.env.example` para `.env`:
```
cp .env.example .env
```
A configuração padrão usa SQLite, portanto, nenhuma configuração adicional de banco de dados é necessária.

4. Gerar a chave do aplicativo:
```
php artisan key:generate
```

5. Executar migrações de banco de dados e propagar o banco de dados:
```
php artisan migrate --seed
```

6. Instalar e compilar os recursos do frontend:
```
npm install
npm run dev
```

7. Iniciar o servidor de desenvolvimento:
```
php artisan serve
```

O aplicativo agora deve estar em execução em `http://localhost:8000`.

##Recursos

- Criar, ler, atualizar e excluir tarefas
- Marcar tarefas como completas/incompletas
- Lista de tarefas paginada
- Validação de formulários

Este projeto tem fins educacionais para demonstrar as funcionalidades básicas do Laravel e as operações CRUD.
