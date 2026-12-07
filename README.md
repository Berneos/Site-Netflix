# 📺 Site-Netflix

Site de estudo inspirado na interface da Netflix, feito no **1º ano do Ensino Médio Técnico em Informática** por Breno Martins de Souza e Daniel de Jesus Leal. O objetivo era praticar HTML, CSS, Bootstrap e os primeiros passos com PHP e MySQL.

> Todos os direitos sobre a marca Netflix e sobre os filmes e séries cujas imagens aparecem no site pertencem aos seus donos. Este projeto foi feito apenas para estudo e não está ligado à Netflix.

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.php` | Página inicial |
| `planos.php` | Planos de assinatura |
| `cadastrar.php` | Cadastro de assinante (grava no MySQL) |
| `login.php` | Login (consulta o MySQL) |
| `perfil.php` / `logout.php` | Página aberta após o login, e saída |
| `filmes*.php`, `series*.php`, `documentarios*.php` | Catálogo por categoria |

## Tecnologias

- HTML5, CSS3 e Bootstrap
- JavaScript e jQuery
- PHP
- MySQL

## Como executar

### Pré-requisitos

- [XAMPP](https://www.apachefriends.org/) (Apache + PHP + MySQL)

### Passos

1. Copie a pasta do projeto para `htdocs` do XAMPP, com o nome `Site-Netflix`.
2. No painel do XAMPP, inicie o **Apache** e o **MySQL**.
3. Para usar cadastro e login, crie o banco no phpMyAdmin (`http://localhost/phpmyadmin`):

   ```sql
   CREATE DATABASE netflix;
   USE netflix;

   CREATE TABLE assinantes (
     id INT PRIMARY KEY NOT NULL AUTO_INCREMENT,
     email VARCHAR(50) NOT NULL UNIQUE,
     senha VARCHAR(25) NOT NULL,
     nome VARCHAR(50) NOT NULL,
     telefone VARCHAR(11) NOT NULL,
     cpf VARCHAR(11) NOT NULL UNIQUE,
     plano VARCHAR(8)
   );
   ```

   A conexão está em `config.php`: usuário `root`, sem senha, banco `netflix` (padrão do XAMPP).

4. Acesse `http://localhost/Site-Netflix` no navegador.

Sem o banco, as páginas abrem normalmente, mas cadastro e login não funcionam.

## Limitações conhecidas

Este foi um dos meus primeiros projetos, e o código mostra isso:

- As consultas SQL montam a string com os dados do formulário, o que permite *SQL injection*.
- As senhas ficam no banco em texto puro.

Hoje eu usaria *prepared statements* (`mysqli_prepare`) e `password_hash` / `password_verify`. O projeto fica aqui como registro da minha evolução e não deve ser usado como base para um sistema real.

## Status

Concluído no contexto de estudos, sem planos de continuar.

## Autores

| Pessoa | Links |
|---|---|
| Breno Martins de Souza | [GitHub](https://github.com/Berneos) · [LinkedIn](https://www.linkedin.com/in/brenomartinsdev/) |
| Daniel de Jesus Leal | [GitHub](https://github.com/Danieu1706) · [LinkedIn](https://www.linkedin.com/in/daniel-leal-756996309) |

## Licença

Nenhuma. Projeto educacional.
