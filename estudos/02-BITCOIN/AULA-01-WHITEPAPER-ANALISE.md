# Aula 01 — Leitura Guiada do Whitepaper de Bitcoin

**Versão:** 1.0.0  
**Data:** 2026-12-07  
**Fonte principal:** Satoshi Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System* (2008), https://bitcoin.org/bitcoin.pdf

## Objetivo
Explicar o problema que o Bitcoin pretende resolver e os mecanismos centrais apresentados no whitepaper, separando o texto original da interpretação técnica e das limitações do modelo.

## 1. Problema de partida
O documento propõe pagamentos eletrónicos peer-to-peer sem depender de uma instituição financeira para impedir gasto duplo. O problema não é apenas enviar dados ou uma ordem de pagamento: é impedir que uma unidade digital seja validamente gasta em duas transações concorrentes.

O modelo tradicional descrito por Nakamoto usa uma entidade central (mint) para observar as transações e determinar qual gasto é válido. A alternativa proposta é publicar transações e criar consenso distribuído sobre uma história comum.

## 2. Transações e assinaturas digitais
O whitepaper descreve a moeda eletrónica como uma cadeia de assinaturas digitais: cada titular assina a transferência para a chave pública do próximo titular, vinculando a transação anterior.

**Interpretação:** a assinatura prova autorização associada à chave privada correspondente; não prova por si só que o mesmo valor não foi gasto noutra transação. A prevenção do gasto duplo depende do mecanismo global de ordenação e consenso.

**Cuidado técnico:** esta é a representação conceptual do whitepaper. A implementação atual do Bitcoin utiliza transações baseadas em UTXOs e scripts/condições de gasto, não uma moeda-ficheiro que passa literalmente de carteira em carteira. Ver documentação de transações: https://developer.bitcoin.org/devguide/transactions.html.

## 3. Timestamp server
O documento propõe agrupar itens, calcular um hash e incluir o hash anterior no seguinte. A ligação temporal torna verificável a ordem publicada e faz com que alterações antigas se propaguem para os hashes subsequentes.

Um hash é uma impressão digital criptográfica; não é, isoladamente, uma prova de que o conteúdo é verdadeiro. A prova de ordenação e resistência a alterações vem da combinação entre encadeamento, prova de trabalho, propagação e regras de validação.

## 4. Proof of Work
O minerador procura um nonce que faça o hash do cabeçalho do bloco satisfazer o alvo de dificuldade. Encontrar a prova exige tentativas computacionais; verificar a prova é barato comparativamente.

O trabalho acumulado cria o custo de reescrever a história: um atacante que queira substituir um bloco antigo precisa refazer a prova desse bloco e dos posteriores e ultrapassar o trabalho da cadeia honesta.

O whitepaper chama a isto “one-CPU-one-vote” como simplificação conceptual. Na prática, a mineração moderna usa hardware especializado e pools; por isso, poder de hash, propriedade do hardware, localização, pools e concentração são dimensões distintas e precisam de análise empírica.

**Precisão terminológica:** “cadeia mais longa” no texto original significa a cadeia com maior trabalho acumulado, não apenas maior quantidade de blocos. Nós completos rejeitam blocos e transações inválidos mesmo que tenham sido minerados.

## 5. Rede
Fluxo descrito no documento:
1. Transações novas são propagadas aos nós.
2. Cada minerador seleciona transações para um bloco candidato.
3. Mineradores procuram uma prova de trabalho.
4. O bloco encontrado é propagado.
5. Nós verificam a prova, as transações e as regras, incluindo ausência de gasto prévio dos outputs consumidos.
6. Nós que aceitam o bloco constroem sobre ele.

Blocos concorrentes podem surgir temporariamente. A cadeia que acumula mais trabalho passa a ser seguida pelos nós, podendo ocorrer reorganizações. Confirmações adicionais aumentam a segurança probabilística, mas não produzem uma garantia matemática de irreversibilidade absoluta.

## 6. Incentivos
O whitepaper apresenta a transação especial de criação de moedas como incentivo para mineradores e mecanismo de distribuição inicial. Também descreve taxas de transação: a diferença entre valor de inputs e outputs pode remunerar o minerador.

A ideia económica é alinhar a remuneração com a manutenção da rede. O documento conjectura uma transição futura em que as taxas poderiam financiar o incentivo quando a emissão predeterminada cessasse. Essa é uma hipótese de desenho do autor, não prova de que o mercado futuro de taxas será suficiente para todo cenário de segurança.

## 7. Merkle tree e SPV
Uma árvore de Merkle permite resumir transações num hash raiz incluído no cabeçalho do bloco. Uma prova de inclusão pode demonstrar que uma transação integra o conjunto comprometido pelo bloco sem exigir que o utilizador receba todas as transações.

O Simplified Payment Verification (SPV) proposto usa cabeçalhos e provas de Merkle. O próprio whitepaper reconhece que SPV não verifica por si só todas as regras de transação e é mais vulnerável quando um atacante domina a rede. Operadores que exigem validação independente podem executar nós completos.

## 8. Combinar e dividir valor
O whitepaper descreve múltiplos inputs e outputs para combinar valores anteriores e dividir o montante entre pagamento e troco. Na implementação Bitcoin, os outputs não gastos formam o conjunto UTXO; inputs posteriores consomem esses outputs.

## 9. Privacidade
O modelo proposto separa identidades reais de chaves públicas e sugere reutilizar menos as chaves. Contudo, todas as transações são públicas. O documento reconhece que inputs utilizados em conjunto podem ser associados ao mesmo controlador. Portanto, Bitcoin é pseudónimo, não anónimo por padrão.

## 10. Cálculo de risco de reorganização
O whitepaper modela a probabilidade de um atacante alcançar a cadeia honesta. Para uma aproximação simplificada, com probabilidade de sucesso por bloco do atacante q, da rede honesta p=1-q, e défice z, se p>q:

q_z = (q/p)^z.

Exemplo ilustrativo: q=0,10, p=0,90, z=5 resulta em aproximadamente 0,00001694 como probabilidade, ou 0,001694%. Esta é a aproximação de ruína do jogador; o whitepaper também apresenta uma análise mais completa que considera o progresso potencial do atacante durante o período de espera.

O cálculo depende das hipóteses do modelo e não deve ser tratado como estimativa atual de risco de ataque.

## 11. Conclusão do whitepaper
A proposta combina assinaturas digitais, publicação de transações, prova de trabalho, consenso distribuído e incentivos. A segurança é condicional: depende de os participantes honestos controlarem a maior parte do poder computacional relevante e de os nós verificarem as regras.

## 12. Implicações para a transferência de riqueza
- A rede permite transferir controlo sobre outputs sem solicitar autorização de um banco central de registo.
- O titular da chave controla a capacidade de autorizar gastos, mas assume responsabilidade operacional pela chave.
- A emissão e as recompensas de mineração distribuem novas unidades segundo regras do protocolo.
- Taxas remuneram espaço de bloco e podem transferir receita dos utilizadores para mineradores.
- A valorização de mercado pode redistribuir riqueza entre coortes de detentores, mas não é garantida pela arquitetura técnica.
- A transparência pública pode facilitar auditoria e simultaneamente permitir análise de cadeia e perda de privacidade.

## 13. O que o whitepaper não prova
1. Que o Bitcoin será estável como unidade de conta.
2. Que o preço aumentará ou preservará poder de compra.
3. Que a adoção será universal.
4. Que a mineração permanecerá sempre suficientemente distribuída.
5. Que SPV oferece o mesmo nível de validação que um nó completo.
6. Que a economia de taxas futuras será suficiente em qualquer cenário.
7. Que pseudonimato equivale a anonimato.

## 14. Exercícios
1. Por que uma assinatura digital não resolve sozinha o gasto duplo?
2. Qual é a diferença entre hash, assinatura e prova de trabalho?
3. Por que a cadeia com maior trabalho acumulado é relevante?
4. O que um nó completo verifica que um cliente SPV não verifica integralmente?
5. Quem paga e quem recebe o subsídio de bloco e as taxas?
6. Por que a arquitetura não garante valorização do bitcoin?
7. Em que sentido o Bitcoin é pseudónimo e não anónimo?

## Referências
- Nakamoto, S. (2008). https://bitcoin.org/bitcoin.pdf
- Bitcoin Developer Guide — Transactions: https://developer.bitcoin.org/devguide/transactions.html
- Bitcoin.org — Vocabulary: https://bitcoin.org/en/vocabulary

## Estado da aula
**Conteúdo explicado:** resumo/introdução, transações, timestamp server, proof of work, rede, incentivos, Merkle/SPV, inputs/outputs, privacidade e cálculo probabilístico.  
**Próxima aula:** economia monetária do Bitcoin — emissão, subsídio, halving, limite de oferta e sustentabilidade da segurança.
