# dio-medusa-bruteforce-lab
# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático de Cibersegurança desenvolvido no desafio da DIO

## Escopo e Ambiente
- **Origem:** Kali Linux (rede interna / Host-Only)
- **Alvo de laboratório:** Metasploitable 2 (IP interno fictício/local de teste)
- **Escopo coberto:**
  - Conceitos de força bruta, *password spraying* e *credential stuffing*
  - Comparativo de ferramentas (Hydra, Ncrack, John, WPScan, Patator e Medusa)
  - Preparação de wordlists de teste
  - Simulação com Medusa e enumeração/validação SMB (`smbclient`)
  - Limitações técnicas e contramedidas

## Execução (Exemplo de Laboratório)
```bash
# Teste controlado em alvo autorizado (substitua <IP_LAB> pelo IP da VM)
medusa -h <IP_LAB> -U wordlists/users_exemplo.txt -P wordlists/passwords_exemplo.txt -M ssh -t 4

# Validação de compartilhamento SMB em laboratório
smbclient -L //<IP_LAB>/ -N
