# Módulo 01 — Fundamentos Monetários

**Versão:** 1.0.0  
**Estado:** Em curso  
**Data:** 2026-12-07

## Objetivo
Construir o vocabulário e o modelo mental necessários para analisar criptoativos sem confundir tecnologia, dinheiro, ativo financeiro, infraestrutura e investimento.

## 1. O que é dinheiro?
Dinheiro é uma instituição económica que coordena trocas e liquidação de obrigações. As funções normalmente analisadas são: meio de troca, unidade de conta e reserva de valor. Um instrumento pode cumprir essas funções em graus diferentes. Um ativo pode ser valioso sem ser dinheiro de uso corrente.

O estudo deve distinguir dinheiro-base, depósitos bancários, moeda eletrónica, crédito privado, instrumentos de pagamento e ativos negociáveis. A criação de depósitos por bancos comerciais, a política monetária do banco central e a liquidação entre instituições são mecanismos relacionados, mas não idênticos.

## 2. O que é uma criptomoeda?
Uso operacional: ativo digital cujo funcionamento e transferência dependem de criptografia e de regras de uma rede distribuída ou protocolo. O termo não garante descentralização, anonimato, estabilidade de preço, utilidade monetária nem proteção jurídica. A classificação legal depende das características e da jurisdição.

É essencial separar:
- **Blockchain / DLT:** estrutura de registo e coordenação de estado.
- **Protocolo:** regras que determinam transações válidas e evolução do sistema.
- **Rede:** participantes e infraestrutura que executam/validam as regras.
- **Token/coin:** unidade ou direito registado no sistema.
- **Emissor/empresa:** entidade que pode desenvolver, administrar ou prometer obrigações — quando existe.
- **Custodiante:** entidade que controla chaves ou ativos em nome de terceiros.

## 3. O problema do gasto duplo
Um ficheiro digital pode ser copiado. Num sistema de dinheiro digital, não basta provar que uma assinatura é válida: é necessário impedir que a mesma unidade seja gasta duas vezes. O whitepaper de Bitcoin propõe combinar transações assinadas, divulgação peer-to-peer, ordenação temporal por prova de trabalho e consenso sobre a cadeia com maior trabalho acumulado. Fonte primária: [Bitcoin whitepaper — versão em português brasileiro](https://bitcoin.org/files/bitcoin-paper/bitcoin_pt_br.pdf).

O documento descreve um desenho específico. Não prova que todas as blockchains sejam seguras, descentralizadas ou adequadas a pagamentos.

## 4. Como a transferência é validada?
Modelo simplificado do Bitcoin original:
1. O titular cria e assina uma transação com sua chave privada.
2. A transação é propagada pela rede.
3. Nós verificam regras e validade.
4. Mineradores selecionam transações e procuram uma prova de trabalho válida.
5. O bloco é propagado e validado pelos nós.
6. Blocos subsequentes aumentam a confiança de que a transação permanecerá na história aceita.

A confirmação não deve ser confundida com garantia absoluta de irreversibilidade. O risco de reorganização diminui com confirmações adicionais, segundo as premissas do modelo, mas depende da segurança e do estado da rede.

## 5. Transferir riqueza não é o mesmo que criar riqueza
Considere uma unidade de ativo transferida de A para B. A titularidade mudou. Isso, isoladamente, não aumentou a quantidade de bens e serviços disponíveis na economia. Se o preço do ativo sobe, a riqueza marcada a mercado dos detentores pode aumentar; porém, o preço marginal não significa que todos consigam vender simultaneamente por esse valor.

A criação de riqueza pode ocorrer quando a tecnologia reduz custos reais, permite novos serviços, melhora produtividade ou viabiliza transações antes impraticáveis. A redistribuição ocorre quando ganhos e perdas são repartidos de forma diferente entre participantes. Ambos os processos podem ocorrer ao mesmo tempo.

## 6. Mapa de captura de valor
Para cada protocolo ou produto, perguntar:
- Quem paga a taxa?
- Quem recebe a taxa ou recompensa?
- O token é necessário para usar o serviço?
- A procura por serviço cria procura estrutural pelo token?
- A oferta pode aumentar ou diluir o detentor?
- Quem controla a interface, custódia, liquidez e governança?
- Que riscos recaem sobre utilizadores e detentores?

## 7. Limitações e riscos fundamentais
Riscos tecnológicos (bugs, falha de consenso, chaves perdidas), económicos (volatilidade, liquidez, concentração), operacionais (custódia, congestionamento, dependência de pontes), jurídicos (direito de resgate, insolvência, jurisdição) e sistémicos (interconexão, alavancagem, corridas a resgates).

## 8. Exercícios de consolidação
1. Explique por que uma assinatura digital válida não resolve sozinha o gasto duplo.
2. Diferencie blockchain, protocolo, rede e token usando um exemplo concreto.
3. Dê um exemplo de transferência de riqueza sem criação de riqueza agregada.
4. Dê um exemplo em que uma rede cripto possa criar valor económico real.
5. Identifique quem captura valor numa transação: utilizador, validador/minerador, protocolo, emissor, corretora e custodiante.

## 9. Critérios para concluir o módulo
O estudante deve explicar o mecanismo de gasto duplo e consenso; distinguir funções do dinheiro e classes de ativos; rastrear quem paga e quem recebe; e separar preço, valor económico, liquidez e riqueza realizada.

## Fontes iniciais
- Satoshi Nakamoto, [Bitcoin: Um Sistema de Dinheiro Eletrônico Peer-to-Peer](https://bitcoin.org/files/bitcoin-paper/bitcoin_pt_br.pdf) — fonte primária.
- [BIS](https://www.bis.org/) — enquadramento de dinheiro, pagamentos e estabilidade financeira (consultar documentos específicos por tema).
- [FMI](https://www.imf.org/) — macroeconomia, fluxos de capital e riscos financeiros (consultar documentos específicos por tema).

## Questões em aberto
- Em que condições uma rede pública supera uma base de dados permissionada?
- Quando o token captura valor económico e quando o valor fica com operadores de infraestrutura?
- Como medir o custo total de uma transferência em blockchain versus rails tradicionais?
- Como os direitos digitais são reconhecidos e executados fora da rede?