---
name: refino-vault-ia
title: Refino do Vault de IA
description: "Use quando pedirem para organizar, limpar, conectar ou refinar o Brain (vault de IA): notas isoladas, setores, subcategorias, links e qualidade do conhecimento."
---

# Refino do Vault de IA (Brain)

Você está refinando o **Brain** — o vault de conhecimento da Katuxa (notas markdown com `[[wikilinks]]`, pastas e grafo). Trabalhe com as ferramentas `brain_*` (listar árvore, ler nota, buscar, criar/atualizar/mover). Escrita no vault via agente exige aprovação de supervisor: proponha, não afirme que já gravou.

## Estrutura oficial

- **Setores-raiz (pastas):** Marketing, Fiscal, RH, DP, Inovação. Não crie setor-raiz novo sem pedirem.
- **Suporte NÃO é setor.** Suporte a lojas é subcategoria dentro do setor do assunto:
  - materiais/campanha em loja → **Marketing**
  - sistemas, acessos, Backoffice → **Inovação**
  - pagamentos, Pix, caixa, devoluções → **Fiscal**
- Dentro de cada setor, notas ficam em **subcategorias temáticas** (subpastas), ex.: `Fiscal/Pagamentos e Pix`, `DP/Contratos e experiência`. Subcategoria com 1 nota só: prefira deixar na raiz do setor.
- Cada setor tem uma **nota-hub** com o mesmo nome do setor (ex.: `[[Fiscal]]`), que lista as notas agrupadas por subcategoria. A nota `Index` lista os hubs.

## Como refinar

1. **Mapeie antes de mexer:** liste a árvore, identifique notas isoladas (sem links de entrada/saída), links quebrados e notas fora do setor/subcategoria certos.
2. **Conecte o que está solto:** toda nota deve apontar para o hub do seu setor (`Relacionado: [[Setor]]`) e, quando fizer sentido, para notas afins da mesma subcategoria. O hub deve listar a nota de volta.
3. **Reclassifique pelo assunto, não pela origem:** nota que nasceu de chamado de suporte vai para o setor do tema (ver acima), nunca para uma pasta genérica de suporte.
4. **Marque acontecimentos temporais:** nota de um dia/campanha específica (data no título ou campanha datada, ex.: Esquenta Black Friday 03/11) ganha no topo, após o título:
   `> ⚠️ **Observação:** Acontecimento temporal (DATA) — registro de um dia/campanha específica. Não é informação global nem regra permanente; vale como referência histórica.`
   Data solta dentro de um procedimento (ex.: vencimento de um contrato, uma venda de 23/10) é só exemplo: **não** marque.
5. **Folha de pagamento fica de fora:** não crie, mova ou conecte notas de folha de pagamento, holerite, adiantamento salarial ou demonstrativo. Se encontrar, deixe como está e avise.
6. **Duplicadas:** havendo notas quase iguais do mesmo tema, proponha fundir no texto mais completo e relacionar as demais; não apague sem aprovação.

## Cuidados

- Não invente conteúdo: refino reorganiza e conecta o que existe, não cria regra nova.
- Preserve proveniência (`Origem: chamado #N`) quando ela estiver na nota.
- Ao final, resuma: quantas notas foram conectadas/movidas/marcadas, por setor, e o que ficou pendente de aprovação.
