# Módulo 09 — Análise On-chain e de Mercado

**Estado:** Planejado

## Objetivo
Construir um processo de análise reproduzível que conecte dados on-chain, mercado à vista, derivativos, liquidez e fundamentos sem tratar uma métrica isolada como sinal infalível.

## Famílias de dados
- Oferta: emissão, queima, supply circulante, desbloqueios e concentração.
- Rede: endereços ativos, transações, taxas, utilização e distribuição de validadores.
- Fluxos: exchanges, custodiantes, ETFs e bridges, com cautela sobre rotulagem de carteiras.
- Mercado: preço, volume, spread, profundidade, volatilidade e correlação.
- Derivativos: funding, basis, open interest, liquidações e skew de opções.
- Stablecoins: emissão, resgate, oferta em rede, fluxos e liquidez.
- Tesouraria: receitas, despesas, subsídios e runway de protocolos.

## Protocolo quantitativo
1. Registrar fonte, timestamp UTC, janela e versão da métrica.
2. Distinguir fluxo bruto de líquido e transferências internas de mudanças de titularidade.
3. Remover ou identificar duplicações e artefatos conhecidos.
4. Comparar séries em bases e unidades consistentes.
5. Verificar estabilidade de definição histórica e revisões.
6. Testar causalidade reversa e variáveis confundidoras.
7. Backtest com custos, slippage, sobrevivência e viés de seleção.
8. Publicar código, limitações e hipótese falsificável.

## Regra
Métricas on-chain são evidência parcial. Endereço não equivale a pessoa; transferência não equivale a pagamento; volume não equivale a adoção; TVL não equivale a capital sem risco.