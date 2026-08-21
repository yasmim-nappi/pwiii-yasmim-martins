# Como inicializar um projeto no Laravel Herd

## Pré-requisitos

- Ter o [Laravel Herd](https://herd.laravel.com/) instalado.
- Ter o PHP e o Composer configurados pelo Herd.
- Ter o Node.js e o npm instalados, caso o projeto use Vite.

## Criar um novo projeto

Abra o terminal e execute:

```bash
cd Users\NomeDoSeuUsuario\Herd
composer create-project laravel/laravel nome-do-projeto
```

Substitua `nome-do-projeto` pelo nome desejado.

## Adicionar o projeto ao Herd

No Laravel Herd, adicione ou selecione a pasta que contém o projeto. Como alternativa,
coloque o projeto na pasta padrão de sites do Herd.

O Herd disponibilizará o projeto em um endereço local semelhante a:

```text
http://nome-do-projeto.test
```

## Configurar o ambiente

Entre na pasta do projeto e configure o arquivo `.env`:

```bash
cd nome-do-projeto
cp .env.example .env
php artisan key:generate
```

No Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

## Instalar dependências do frontend

```bash
npm install
npm run dev
```

Mantenha o comando `npm run dev` em execução durante o desenvolvimento.

## Executar o projeto

Abra no navegador o endereço exibido pelo Herd, por exemplo:

```text
http://nome-do-projeto.test
```

## Comandos úteis

```bash
php artisan migrate       # Executa as migrações.
php artisan serve         # Servidor alternativo ao Herd.
php artisan make:controller #Cria controller.
php artisan route:list    # Lista as rotas da aplicação.
```
```
