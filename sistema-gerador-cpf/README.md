## Gerador de CPF em Python

Este projeto consiste em um script em Python que gera CPFs válidos seguindo o algoritmo oficial de cálculo dos dígitos verificadores.

## Funcionalidades

- Gera 100 CPFs aleatórios
- Calcula corretamente:
-  Primeiro dígito verificador
- Segundo dígito verificador
-  Segue o padrão matemático oficial do CPF
- Exibe os CPFs no terminal

## Como o código funciona
1. Geração dos 9 primeiros dígitos
- O programa cria uma sequência aleatória de 9 números, que representam a base do CPF.

2. Cálculo do primeiro dígito verificador
- Cada dígito é multiplicado por um valor regressivo de 10 até 2
- A soma do resultado é multiplicada por 10
- O resto da divisão por 11 define o dígito
- Se o valor for maior que 9, o dígito vira 0

3. Cálculo do segundo dígito verificador
- Usa os 9 dígitos + o primeiro dígito
- Multiplicação regressiva de 11 até 2
- Aplica a mesma regra do primeiro dígito

4. Exibição do CPF
O CPF completo (11 dígitos) é exibido no formato contínuo.

## Requisitos
- Python 3
- Biblioteca padrão random (já incluída no Python)