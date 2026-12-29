# 🔐 Contador de logins falhados em Bash

> Script simples em Bash que lê um ficheiro de logs e conta as tentativas de login falhadas — o primeiro reflexo de um analista de segurança a olhar para os registos de um sistema.

<img width="1366" height="580" alt="Screenshot_2026-12-29_09_14_43" src="https://github.com/user-attachments/assets/f391ba3a-4de1-4595-abf9-32efa2742d71" />


---

## 🎯 Objetivo

Num sistema a sério, cada tentativa de entrada que falha deixa um registo numa linha de um ficheiro de logs. Quando alguém tenta arrombar uma conta, aparecem dezenas dessas linhas. Este script caça-as e **conta-as numa única linha de comando**.

---

## 🧰 Ferramentas

- **Bash** — para juntar os comandos num script
- **grep** — para filtrar e contar as linhas
- **Kali Linux**

---

## 📄 O ficheiro de logs (`acessos.log`)

Registo de exemplo, com acessos bem-sucedidos e falhados misturados:

```
Jan 10 08:15 login SUCCESS user josias
Jan 10 08:20 login FAILED user admin
Jan 10 08:21 login FAILED user admin
Jan 10 08:22 login FAILED user admin
Jan 10 09:05 login SUCCESS user maria
Jan 10 09:30 login FAILED user root
```

---

## 📜 O script (`contar.sh`)

```bash
echo "A contar os logins falhados..."
grep -c FAILED acessos.log
```

---

## ▶️ Como correr

```bash
bash contar.sh
```

### Resultado

```
A contar os logins falhados...
4
```

| Estado | Linhas |
| :--- | :---: |
| ❌ FAILED | 4 |
| ✅ SUCCESS | 2 |

---

## 🔎 Análise

As três falhas seguidas do utilizador `admin`, no mesmo minuto (`08:20`, `08:21`, `08:22`), são o padrão típico de um **ataque por força bruta**. Num sistema real, o passo seguinte seria investigar a origem desses acessos e bloquear o IP ao fim de X falhas seguidas.

---

## 💡 O que aprendi

- O `grep` filtra as linhas que contêm uma palavra; com a opção `-c` **conta-as** em vez de as mostrar.
- Um **script de Bash** é só um ficheiro com vários comandos que correm de uma vez.
- **Ler** um ficheiro (`cat`) é diferente de o **correr** (`bash`).

---

> ⚠️ Os dados são fictícios e servem apenas para treino.
