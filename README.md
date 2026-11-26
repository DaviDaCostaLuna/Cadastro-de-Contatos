Gestão de Contatos
Projeto de Garantia de Qualidade de Software (IBMR).

Como abrir
Abra o arquivo index.html no navegador. Os dados ficam no LocalStorage.

Como rodar os testes automatizados
Com o Node.js 18 ou superior, na pasta do projeto: node --test tests/validation.test.js

Funcionalidades
Cadastrar, listar, pesquisar, editar e excluir contatos, com validação de nome, e-mail, telefone e ano de nascimento e bloqueio de e-mail duplicado.

Limitações
Sem backend e sem banco de dados. A validação confere o formato, não a existência do telefone ou do e-mail.
