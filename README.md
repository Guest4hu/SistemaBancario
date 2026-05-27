# 🏦 Sistema Bancário — Java OOP
---

## 📋 Sobre o Projeto

Simulação de um sistema bancário via terminal, onde o usuário pode realizar operações como depósito, saque, pagamento de boleto e consulta de cheque especial.

---

## 🚀 Funcionalidades

- Consultar saldo
- Consultar limite do cheque especial
- Depositar dinheiro
- Sacar dinheiro
- Pagar boleto
- Verificar se a conta está usando o cheque especial

---

## 🧠 Conceitos Praticados

- **Encapsulamento** — atributos privados com acesso controlado via getters
- **Records** — uso de `record` para modelar a entidade `Pessoa` de forma imutável
- **Tratamento de exceções** — separação entre camada de negócio (lança exceções) e camada de apresentação (captura e exibe mensagens)
- **Validações** — entradas validadas tanto na leitura do usuário quanto nas regras de negócio

---

## 🗂️ Estrutura do Projeto

```
ex1/
├── Pessoa.java          # Record imutável com nome e ID
├── ContaBancaria.java   # Regras de negócio (saldo, saque, depósito, cheque especial)
└── Teste.java           # Interface com o usuário via terminal
```

---

## ▶️ Como Rodar

**Pré-requisitos:** Java 16+ (necessário para `record`)




---

## 💡 Regras do Cheque Especial

O limite do cheque especial é calculado no momento da criação da conta:

| Saldo inicial | Limite do cheque especial |
|---|---|
| Menor que R$ 500 | R$ 50,00 |
| R$ 500 ou mais | 50% do saldo |

Ao utilizar o cheque especial, é cobrada uma **taxa de 20%** sobre o valor que exceder o saldo disponível.

**Exemplo:** saldo de R$ 100, saque de R$ 150:
- R$ 100 debitados normalmente (parte do saldo)
- R$ 50 do cheque especial + 20% de taxa = R$ 60
- **Total debitado: R$ 160 — saldo final: -R$ 60**
---

