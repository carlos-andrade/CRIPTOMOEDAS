# Módulo 02 — Bitcoin: Arquitetura e Economia

**Versão:** 0.1.0  
**Estado:** Planejado; leitura primária iniciada em 2026-12-07

## Questão central
O Bitcoin resolve um problema de coordenação e gasto duplo sem uma autoridade central de emissão ou liquidação. A partir disso, devemos avaliar separadamente: (1) a robustez técnica do protocolo; (2) sua utilidade como sistema de pagamentos; (3) sua função potencial como ativo monetário; e (4) o retorno de investimento de quem o detém.

## Leitura obrigatória
- [Whitepaper em português brasileiro](https://bitcoin.org/files/bitcoin-paper/bitcoin_pt_br.pdf)
- [Whitepaper original em inglês](https://bitcoin.org/bitcoin.pdf)

## Mapa de leitura
1. Resumo: sistema peer-to-peer e gasto duplo.
2. Transações: cadeia de assinaturas e propriedade por chaves.
3. Servidor de timestamp: ordenação temporal.
4. Prova de trabalho: custo de reescrita e consenso probabilístico.
5. Rede: propagação, validação e seleção da cadeia.
6. Incentivo: subsídio de bloco e taxas.
7. Economia da oferta: emissão programada, halvings e limite protocolar.
8. Segurança: mineração, hashrate, dificuldade, reorganizações e ataques.
9. Escalabilidade: camadas, canais e compromissos de confiança.
10. Privacidade: pseudonimato e análise de grafos.

## Análise inicial do mecanismo
O whitepaper define uma moeda eletrônica como uma cadeia de assinaturas digitais. Isso estabelece a autorização de transferência, mas não impede por si só que o mesmo saldo seja gasto em duas transações concorrentes. A proposta combina divulgação pública das transações, um servidor de timestamp distribuído e prova de trabalho. Os nós verificam as regras; a cadeia com maior trabalho acumulado constitui a história aceita segundo as regras do sistema.

A segurança é condicional, não metafísica: depende de hipóteses sobre poder computacional honesto, conectividade, validação independente e incentivos. O whitepaper apresenta análise probabilística de um atacante tentando alcançar a cadeia honesta. Não se deve traduzir isso como impossibilidade absoluta de reorganização.

## Economia e transferência de riqueza
- A emissão inicial recompensa o trabalho de mineração e distribui unidades sem emissor central.
- As taxas remuneram a inclusão de transações e podem ganhar importância relativa com a redução do subsídio.
- A escassez protocolar não garante procura, estabilidade de preço ou poder de compra.
- A valorização beneficia detentores na marcação a mercado, mas pode não ser realizável para todos ao preço marginal.
- Mineração também envolve custos de energia, equipamento, financiamento e risco operacional.

## Hipóteses a testar
- A oferta previsível pode aumentar a atratividade do ativo como reserva de valor em determinados regimes monetários.
- A neutralidade de liquidação pode ser valiosa para alguns utilizadores, mas custos, volatilidade e experiência de uso limitam a função de meio de troca.
- O aumento da adoção pode elevar utilidade, mas também concentração de custódia e exposição a intermediários.

## Contrapontos obrigatórios
- Escassez não é sinónimo de valor intrínseco.
- A volatilidade prejudica a função de unidade de conta.
- A rede pública oferece transparência de transações, não anonimato garantido.
- A descentralização precisa ser medida por dimensões: validação, mineração, desenvolvimento, custódia, liquidez e governança.

## Próximas tarefas
- Ler integralmente o whitepaper e produzir notas por secção.
- Confirmar a regra de emissão no código e documentação do Bitcoin Core.
- Mapear os principais componentes da mineração e custos de segurança.
- Comparar transferência on-chain com soluções de segunda camada e sistemas bancários.
- Separar tese monetária, tese tecnológica e tese de investimento.