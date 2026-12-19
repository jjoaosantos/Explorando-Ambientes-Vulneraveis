# Análise de vulnerabilidades em serviços de rede: SMB, FTP e HTTP
Projeto prático utilizando Kali Linux e a ferramenta Medusa com o objetivo de simular cenários de ataque de força bruta e exercitar medidas de prevenção.

## 1. Objetivo
Documentar a execução de testes de segurança em um ambiente controlado de laboratório, com o objetivo de identificar vulnerabilidades relacionadas à autenticação, à exposição de serviços de rede e ao gerenciamento de credenciais.

A atividade utiliza ferramentas do Kali Linux, como Medusa e SMBClient, para demonstrar procedimentos de avaliação de segurança, registrar evidências e propor medidas de mitigação para os riscos identificados.

## 2. Ambiente utilizado
Os testes foram realizados em um ambiente virtualizado, utilizando uma máquina Kali Linux como estação de análise e um cliente Metasploitable 2 com endereço IP 192.168.56.102.

### Ferramentas utilizadas:
- **Kali Linux**: sistema operacional utilizado para os testes.
- **Medusa**: ferramenta de auditoria de autenticação, utilizada para avaliar a resistência dos serviços contra tentativas automatizadas de descoberta de credenciais.
- **SMBClient**: ferramenta utilizada para consultar e enumerar compartilhamentos de arquivos disponibilizados pelo protocolo SMB.
- **FTP**: serviço de transferência de arquivos avaliado quanto à segurança da autenticação.
- **HTTP**: serviço web submetido à avaliação do mecanismo de autenticação.
- **Cliente Metasploitable 2**: máquina virtual utilizada em ambiente de teste para praticar ataques e explorar vulnerabilidades.
- **DVWA**: do inglês, Damn Vulnerable Web Application, é uma aplicação web que contém falhas de segurança intencionais para fins educacionais.

## 3. Procedimentos realizados e evidências

### 3.1 Ataque de força bruta em FTP
<img width="1251" height="487" alt="1000343114" src="https://github.com/user-attachments/assets/e7bdc299-b6b7-45a0-b9a8-85d90f2ed2cc" />

Foi realizada um exploração de vulnerabilidade de brute force, utilizando listas de senhas fracas. As Wordlists baseiam-se em credenciais simples, são muito utilizadas pelos usuários, sendo facilmente descobertas e exploradas.

**Vulnerabilidade identificada**: fragilidade de senha fraca, facilitando o uso de Brute Force.

**Medidas de mitigação**:
- Utilizar senhas fortes.
- Registrar e monitorar eventos de autenticação.
- Restringir o acesso por endereço IP e regras de firewall.
- Desabilitar contas desnecessárias e acessos anônimos.

## 3.2 Ataque de Força Bruta em Formulários Web
<img width="1251" height="652" alt="1000343116" src="https://github.com/user-attachments/assets/b23cbd41-e7ec-4830-a9b6-1b927411710f" />

Essa avaliação testou o mecanismo de autenticação de uma aplicação web, utilizando o Medusa para verificar a resistência do formulário de login contra tentativas automatizadas de autenticação.

**Vulnerabilidade identificada**: fragilidade no mecanismo de autenticação, com possibilidade de ataques de força bruta e descoberta de credenciais.

**Medidas de mitigação**:
- Implementar limitação de tentativas de login (Rate Limiting).
- Adotar autenticação multifator (MFA).
- Utilizar senhas fortes e armazenamento seguro com algoritmos de hash apropriados.
- Registrar e monitorar eventos de autenticação.
- Utilizar HTTPS para proteger a comunicação entre cliente e servidor.

## 3.3 Enumeração SMB e Password Spraying
<img width="1257" height="349" alt="1000343113" src="https://github.com/user-attachments/assets/140374d5-2e24-44f0-93fb-20a7d00fbf00" />

Foi realizada uma avaliação do mecanismo de autenticação do serviço SMB utilizando a ferramenta Medusa. O procedimento permitiu identificar uma combinação de credenciais aceita pelo serviço, evidenciando a necessidade de políticas mais rigorosas de autenticação.

**Vulnerabilidade identificada**: exposição a ataques de força bruta e utilização de credenciais potencialmente fracas.

**Medidas de mitigação**:
- Implementar políticas de senhas fortes e complexas.
- Adotar mecanismos de bloqueio ou limitação de tentativas de autenticação.
- Monitorar registros de acesso e tentativas malsucedidas.
- Restringir o acesso ao serviço SMB somente a redes e usuários autorizados.


