# Loja Games

Sistema para gerenciar produtos, estoque, clientes e vendas de uma loja de games. Inclui login de funcionários, painel, relatórios e exportação em PDF.

O código usa PHP, MySQLi e JavaScript, com páginas renderizadas no servidor.

## Executar localmente

1. Copie o projeto para `C:\xampp\htdocs\loja-games`.
2. Inicie Apache e MySQL no XAMPP.
3. Crie um banco local e importe `banco/loja_games (2).sql`.
4. Ajuste a conexão em `includes/config.php`.
5. Abra `http://localhost/loja-games/`.

O SQL público contém o esquema e produtos de exemplo, sem contas de funcionários, clientes ou vendas. Para testar o login, crie uma conta local com uma senha própria e o hash gerado por `password_hash` do PHP.

## Onde fica cada parte

- `produtos.php` e `estoque.php`: catálogo e estoque.
- `clientes.php` e `vendas.php`: clientes e registro de vendas.
- `relatorios.php`: consultas e relatórios.
- `includes/`: conexão, sessão e funções compartilhadas.

Versões antigas do repositório podem conter registros e hashes removidos do SQL atual. Contas que tenham sido usadas em um ambiente real precisam ser revisadas nesse ambiente.
