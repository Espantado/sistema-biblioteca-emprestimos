# Sistema de Biblioteca — Livros e Empréstimos

Projeto escrito em **linguagem C** (exercício/projeto da disciplina de Programação).

## O que o programa faz
Sistema completo de biblioteca: cadastra livros (código, título, autor, ano), lista,
busca, remove, registra **empréstimos** e **devoluções** e mostra quais livros estão
disponíveis ou emprestados. Os dados são gravados no arquivo `acervo.txt`, então as
informações persistem entre execuções.

## Menu principal
1. Cadastrar Livro
2. Listar Livros
3. Buscar Livro
4. Remover Livro
5. Registrar Empréstimo
6. Registrar Devolução
7. Listar Disponíveis e Emprestados
0. Sair

## Estrutura
- `Livro`: código, título, autor, ano e status (disponível/emprestado)
- `Emprestimo`: código do livro, nome do leitor e data (DD/MM/AAAA)
- Limites: `MAX_LIVROS 100` e `MAX_EMPRESTIMOS 100`

## Como compilar e rodar
```bash
gcc -o biblioteca sistema_de_biblioteca_livros_e_emprestimos.c
./biblioteca
```

## Observações
- Compila sem erros.
- Ao sair, os livros são salvos automaticamente no arquivo `acervo.txt`.
