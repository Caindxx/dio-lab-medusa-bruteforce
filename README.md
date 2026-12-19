# dio-lab-medusa-bruteforce
Objetivo é documentar em detalhes o que aprendi, com estudos, reflexões e exemplos de código para o curso de cybersegurança no santander (plataforma DIO)

Simulação de Ataques de Força Bruta com Kali Linux e Medusa

< Aviso Legal: Este projeto foi desenvolvido exclusivamente para fins educacionais e de auditoria de segurança em ambiente controlado (laboratório isolado), como parte do Bootcamp Santander Cibersegurança na DIO. Nenhuma técnica aqui documentada deve ser aplicada contra sistemas sem autorização prévia e explícita. >

Objetivo:
Documentar a simulação de ataques de força bruta e *password spraying* utilizando a ferramenta Medusa no Kali Linux contra ambientes intencionalmente vulneráveis (Metasploitable 2 e DVWA), além de apresentar medidas práticas de prevenção e mitigação.

---

1. Arquitetura do Ambiente de Laboratório
Para garantir total isolamento e segurança, o laboratório utiliza uma rede interna (Host-Only):

* Máquina Atacante: Kali Linux (VM) — ex.: `192.168.56.101`
* Máquina Alvo: Metasploitable 2 (VM) — ex.: `192.168.56.102`
* Aplicação Web Vulnerável: DVWA (rodando no Metasploitable 2)
* Modo de Rede (VirtualBox): `Host-Only Adapter` (sem exposição externa)

Reconhecimento Inicial (Nmap)
Antes dos testes de autenticação, mapeamos os serviços ativos no alvo:
```bash
nmap -sV -p 21,80,139,445 192.168.56.102
