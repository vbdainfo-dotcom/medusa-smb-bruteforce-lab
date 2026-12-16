# 🛡️ Simulação de Ataque de Força Bruta em SMB com Medusa e Kali Linux

## 📌 Visão Geral
Este projeto documenta a simulação de um ataque controlado de **Força Bruta** e **Password Spraying** no protocolo **SMB** contra o alvo **Metasploitable 2**, utilizando **Kali Linux** e a ferramenta **Medusa**. O objetivo é demonstrar na prática como credenciais fracas em ambientes corporativos mal configurados podem ser comprometidas, validar o acesso obtido via `smbclient` e apresentar uma análise crítica sobre limitações e mitigações modernas.

> ⚠️ **Aviso Ético:** Todo o conteúdo foi executado em ambiente isolado de laboratório (rede host-only) para fins exclusivos de aprendizado em Ethical Hacking.

---

## 🏗️ 1. Preparação do Ambiente

| Máquina | Função | IP |
| :--- | :--- | :--- |
| Kali Linux | Atacante | `192.168.56.101` |
| Metasploitable 2 | Alvo | `192.168.56.102` |

**Verificação de conectividade e porta SMB:**
```bash
ping -c 4 192.168.56.102
nmap -p 445 -sV 192.168.56.102