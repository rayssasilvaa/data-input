cat << 'EOF' > README.md
# Data Input

## 🇧🇷 Português

Este é um projeto simples desenvolvido em **Java** com o objetivo de praticar manipulação de datas e tratamento de exceções.

O sistema funciona no **terminal**, onde o usuário informa sua data de nascimento e escolhe como deseja visualizar o tempo decorrido até a data atual.

### Funcionalidades

* Entrada de data de nascimento no formato \`dd/MM/yyyy\`
* Cálculo da diferença de tempo em:
  * Dias
  * Meses
  * Anos
* Validação para impedir datas futuras
* Mensagem de erro para formato inválido
* Tratamento de exceções utilizando \`try\`, \`catch\` e \`finally\`

### Tecnologias utilizadas

* Java
* API \`java.time\`
  * \`LocalDate\`
  * \`DateTimeFormatter\`
  * \`ChronoUnit\`
* Scanner para entrada de dados

### Exemplo de uso

\`\`\`
Escreva sua data de nascimento: (dd/MM/yyyy)
> 01/01/2000

Escreva sua opção escolhida para exibição: (DIA, MES, ANOS)
> ANOS

Se passaram: 25 anos!
\`\`\`

### Objetivo do projeto

Este projeto foi desenvolvido para praticar:

* Manipulação de datas em Java
* Cálculo de diferença entre datas
* Estruturas de decisão (\`switch-case\`)
* Tratamento de exceções
* Entrada de dados com \`Scanner\`

---

## 🇺🇸 English

This is a simple project developed in **Java** with the goal of practicing date manipulation and exception handling.

The system runs in the **terminal**, where the user enters their birth date and chooses how to display the time elapsed until the current date.

### Features

* Input birth date in \`dd/MM/yyyy\` format
* Calculate time difference in:
  * Days
  * Months
  * Years
* Validation to prevent future dates
* Error message for invalid format
* Exception handling using \`try\`, \`catch\`, and \`finally\`

### Technologies Used

* Java
* \`java.time\` API
  * \`LocalDate\`
  * \`DateTimeFormatter\`
  * \`ChronoUnit\`
* Scanner for user input

### Usage Example

\`\`\`
Enter your birth date: (dd/MM/yyyy)
> 01/01/2000

Choose display option: (DIA, MES, ANOS)
> ANOS

25 years have passed!
\`\`\`

### Project Objective

This project was developed to practice:

* Date manipulation in Java
* Calculating differences between dates
* Decision structures (\`switch-case\`)
* Exception handling
* User input with \`Scanner\`

---

Project created for study and Java programming practice.
EOF
