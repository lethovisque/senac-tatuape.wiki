**icmp** - PING ---> teste

**http** - site nao seguro, aqueles que aparecem notificações de sites nao confiaveis

**https** - protocolo de internet seguro

**protocolo TCP** --> ele converte para exceder o site com todas as informações, e entrega tudo, sem nenhuma perca.

**protocolo UDP** --> responsavel pelas ligaçoes, entrega em tempo real, como programas de televisão. (ele pode perder pacote na viagem, mais de qualquer forma tem que ser entregue por ser em tempo real)

**SMTP** - é feito para envio de e-mail

**IMEP** - para receber o e-mail

**DHCP** - é configurado no roteador para enviar os IP das maquinas, para facilitar 

**DNS** - converte o IP para nome, ou até o inverso

**TFTP** - protocolo de transferencia de arquivo, é usado para essa transferencia de arquivos no computador

**NTP** - Sincronização dos horarios

---
Um pouco mais explicado:

**ICMP** – usado para testes de conectividade na rede, como o comando PING.


**HTTP** – protocolo para acesso a sites não seguros (os dados não são criptografados).


**HTTPS** – versão segura do HTTP, utiliza criptografia para proteger as informações transmitidas.


**TCP (Transmission Control Protocol)** – protocolo orientado à conexão. Garante que os dados cheguem completos, na ordem correta e sem perdas, retransmitindo pacotes quando necessário.


**UDP (User Datagram Protocol)** – protocolo sem conexão. Envia dados em tempo real, sem garantia de entrega ou ordem. Pode haver perda de pacotes, mas é ideal para aplicações como transmissões ao vivo, chamadas de voz e vídeos.


**SMTP (Simple Mail Transfer Protocol)** – utilizado para o envio de e-mails.


**IMAP (e não IMEP)** – utilizado para receber e gerenciar e-mails, mantendo as mensagens no servidor.


**DHCP (Dynamic Host Configuration Protocol)** – configurado no roteador/servidor para atribuir automaticamente endereços IP às máquinas da rede.


**DNS (Domain Name System)** – converte nomes de domínio em endereços IP e também pode fazer o processo inverso.


**TFTP (Trivial File Transfer Protocol)** – protocolo simples de transferência de arquivos, geralmente usado para configurações ou boot de dispositivos de rede.


**NTP (Network Time Protocol)** – responsável pela sincronização de horário entre computadores e servidores na rede.

todos os computadores obrigatopriamente tem que ter ip

---

### Camada OSI

_**As 7 Camadas do Modelo OSI (Do topo para a base):**_

7. Aplicação: Interface direta com o usuário e aplicativos (navegadores, e-mail).

6. Apresentação: Tradução, criptografia e compressão de dados para garantir que a sintaxe seja entendida.

5. Sessão: Estabelece, gerencia e finaliza conexões (sessões) entre aplicações.

4. Transporte: Garante a entrega confiável, controle de fluxo e correção de erros fim-a-fim (ex: TCP/UDP).

3. Rede: Determina o melhor caminho (roteamento) e endereçamento lógico (IP).

2. Enlace de Dados: Fornece transferência de dados sem erros e física, usando endereçamento MAC.

1. Física: Transmissão de bits brutos através de meios físicos (cabos, rádio, elétrico). 