# 🛡️ Simulação de Malware de Captura de Dados em Python

## 📌 Resumo do Projeto
Simulação educacional, em ambiente isolado, do funcionamento básico de um **Ransomware** e de um **Keylogger** em Python, visando compreender o ciclo de execução dessas ameaças e aplicar boas práticas de proteção.

> ⚠️ **Aviso Ético:** Projeto exclusivo para fins de estudo em Segurança da Informação. Nunca execute em sistemas de terceiros.

---

## 🔄 Fluxo Executado

1. **Ambiente Controlado:** Diretório isolado (`~/laboratorio_malware/`), Python 3 e bibliotecas `cryptography`, `pynput` e `requests`.
2. **Módulo Ransomware:** Uso da biblioteca `Fernet` para gerar chave, criptografar arquivos de teste (extensão `.enc`) e posteriormente descriptografá-los com a chave correta.
3. **Módulo Keylogger:** Captura de teclas via `pynput`, gravação em `keys.log`, execução em segundo plano (invisível ao usuário via `nohup`/`disown`) e simulação de envio remoto (POST HTTP para servidor local controlado).
4. **Exportação de Dados:** Cópia do log para um "servidor simulado", demonstrando o conceito de exfiltração sem risco real.

---

## 🛡️ Proteção e Mitigações

- **Ransomware:** Backups offline (regra 3-2-1), antivírus/EDR atualizados, princípio do menor privilégio e monitoramento de alterações em massa de arquivos.
- **Keylogger:** Detecção comportamental (hooks de teclado), evitar softwares de fontes não confiáveis, gerenciadores de senha (evitam digitação), MFA e monitoramento de processos/conexões de saída.
- **Geral:** Não executar scripts desconhecidos, usar sandbox para análise e auditar permissões.

---

## 📁 Estrutura Recomendada

```text
📦 malware-captura-python-lab
 ┣ 📂 scripts/
 ┃ ┣ 📜 ransomware_simulado.py
 ┃ ┗ 📜 keylogger_simulado.py
 ┣ 📂 evidencias/
 ┃ ┗ 🖼️ prints_de_execucao.png
 ┣ 📜 requirements.txt
 ┗ 📜 README.md