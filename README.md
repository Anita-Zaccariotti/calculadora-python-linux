# Calculadora em Python executada por Shell Script

## Sobre o projeto

Este projeto foi desenvolvido com o objetivo de praticar conceitos de Linux, Shell Script e Python.

A calculadora foi criada em Python e permite ao usuário realizar operações aritméticas e relacionais por meio de um menu interativo. Para facilitar sua execução, foi criado um arquivo Shell Script responsável por preparar o ambiente e executar o programa.

## Arquivos do projeto

### exerciciomodulo1.py

Arquivo principal do projeto. Contém toda a lógica da calculadora desenvolvida em Python.

### calculadora.sh

Arquivo Shell Script utilizado para:

1. Atualizar os pacotes do sistema Linux;
2. Instalar o Python 3, caso necessário;
3. Executar a calculadora desenvolvida em Python.

## Como executar o projeto

Primeiramente, conceda permissão de execução ao arquivo:

```bash
chmod +x calculadora.sh
```

Defina as permissões solicitadas:

```bash
chmod 744 calculadora.sh
```

Execute o script:

```bash
./calculadora.sh
```

## Funcionamento da calculadora

Ao iniciar o programa, o usuário escolhe entre dois tipos de operações:

### Operações aritméticas

- Soma
- Subtração
- Multiplicação
- Divisão
- Potenciação

Após selecionar a operação desejada, o usuário informa dois números e o programa apresenta o resultado.

### Operações relacionais

Também é possível comparar dois números utilizando os operadores:

- Menor que
- Menor ou igual a
- Maior que
- Maior ou igual a
- Igual a
- Diferente de

O programa informa se a condição escolhida é verdadeira ou falsa.

## Tratamento de erros

O código utiliza estruturas `try` e `except` para evitar falhas quando o usuário digita valores inválidos ou opções inexistentes, tornando a aplicação mais segura e amigável.

## Tecnologias utilizadas

- Linux
- Shell Script (Bash)
- Python 3
- GitHub