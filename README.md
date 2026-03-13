# Desafio Controle de Fluxo - Java

Este projeto foi desenvolvido como parte de um desafio de programação em **Java**, com foco em **controle de fluxo, tratamento de exceções e entrada de dados via terminal**.

O programa solicita dois números inteiros ao usuário e realiza uma contagem baseada na diferença entre eles. Caso o primeiro número seja maior que o segundo, uma exceção personalizada é lançada.

---

## 📋 Funcionalidades

- Entrada de dados via terminal
- Validação de parâmetros
- Uso de **exceção personalizada**
- Estrutura de repetição (`for`)
- Tratamento de erros com `try/catch`

---

## 🧠 Lógica do Programa

1. O usuário informa dois números inteiros:
   - **Parâmetro 1**
   - **Parâmetro 2**

2. O programa valida:
   - Se `parametroUm > parametroDois`, uma exceção chamada `ParametrosInvalidosException` é lançada.

3. Caso os parâmetros sejam válidos:
   - É calculada a diferença entre os números.
   - O programa imprime no console uma sequência de contagem baseada nessa diferença.

Exemplo:
```bash

Digite o primeiro número:
3
Digite o segundo número:
7

Saída:

Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
Imprimindo o número 4

```
---

## 🛠️ Tecnologias Utilizadas

- **Java**
- **Scanner (java.util.Scanner)** para entrada de dados
- **Tratamento de exceções**
- **Estruturas de controle de fluxo**

---

## 📂 Estrutura do Projeto


📦 controle-fluxo
┣ 📜 Contador.java
┗ 📜 ParametrosInvalidosException.java


---

## ⚠️ Regra de Negócio

O **segundo parâmetro deve ser maior que o primeiro**.

Caso contrário, o programa exibirá a mensagem:


O segundo parâmetro deve ser maior que o primeiro


---

## ▶️ Como Executar o Projeto

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git

Acesse a pasta do projeto:

cd seu-repositorio

Compile o programa:

javac Contador.java

Execute:

java Contador
```
---
## 🎯 Objetivo do Desafio

Praticar conceitos fundamentais da linguagem Java, incluindo:

Controle de fluxo

Entrada de dados

Tratamento de exceções

Organização de código

## 👨‍💻 Autor

Desenvolvido por Mauricio R.C.

---
