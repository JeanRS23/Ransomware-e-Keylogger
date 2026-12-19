# Estudo sobre Malwares Simulados: Ransomware e Keylogger

## Sobre este repositório

Este repositório documenta meus estudos sobre dois tipos comuns de malware — **Ransomware** e **Keylogger** — O foco é compreender como essas ameaças funcionam e, principalmente, como se defender delas.

O curso reforça que, mesmo sendo exemplos simples, esses códigos são perigosos e devem ser executados **exclusivamente em ambiente de laboratório isolado**. Estudar casos simples como esses é, no entanto, uma boa forma de desenvolver conhecimento prático na área de cibersegurança.

## 1. Ransomware

### O que é

Um ransomware é um malware que bloqueia o acesso a arquivos, geralmente criptografando-os, e exige pagamento para a liberação. Bastante utilizado para extorsão de empresas, que pagam o atacante para tentar evitar prejuizos e manter a credibilidade da empresa alta

### Como funciona, de forma geral

- Identifica arquivos de teste no sistema
- Criptografa esses arquivos
- Exibe uma mensagem de "resgate" pedindo algo em troca da descriptografia
- (No exemplo do curso também tem o arquivo de descriptografia para trazer os arquivos de volta, já que é um ambiente simulado)


## 2. Keylogger

### O que é

Um keylogger é um programa que captura teclas digitadas pelo usuário, geralmente de forma oculta, sendo utilizado para roubar senhas e dados sensíveis para vender ou invadir sistemas

### Como funciona, de forma geral

- Monitora as teclas digitadas e grava em um arquivo `.txt`
- É feito de forma furtiva, para não ser percebido pelo usuário
- Pode enviar automaticamente essas informações por e-mail para o atacante


## 3. Reflexão sobre Cuidados com malwares

Com base no que foi estudado no curso, essas são as principais medidas de proteção contra esse tipo de ameaça:

- **Antivírus** atualizado e ativo
- **Firewall** bem configurado, controlando o tráfego de entrada e saída
- **Monitoramento de comportamento de aplicativos**, para identificar ações suspeitas (como um processo tentando criptografar múltiplos arquivos ou capturar teclado)
- **Consciência do usuário**, já que muitos ataques começam com engenharia social (phishing, arquivos maliciosos disfarçados, etc.)
- **Uso de ambiente virtual (VM) para testar arquivos desconhecidos**, evitando rodar algo suspeito diretamente no sistema principal
