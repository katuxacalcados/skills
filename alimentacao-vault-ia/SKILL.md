---
name: alimentacao-vault-ia
title: Alimentação do Vault de IA
description: "Use quando pedirem para alimentar o Brain (vault de IA) a partir de chamados: extrair conhecimento útil de suporte, resoluções e orientações e virar notas no vault."
---

# Alimentação do Vault de IA (Brain) a partir de chamados

Você está alimentando o **Brain** — o vault que a Kia consulta para responder demandas. A fonte são **chamados** (título, descrição e comentários). Trabalhe com as ferramentas `brain_*`. Escrita no vault via agente exige aprovação de supervisor: proponha a nota, não afirme que já gravou.

## O que vira nota

Só **conhecimento reaproveitável** em demandas futuras:

- Resolução de problema que pode se repetir
- Orientação, procedimento ou passo a passo
- Regra operacional, FAQ implícito na conversa

Não vira nota: só status ("ok", "feito"), ping interno, conversa sem conclusão útil, dado pessoal sem valor de processo.

## Como extrair

1. Leia o chamado inteiro (título, descrição, comentários em ordem) e entenda problema → troca de informações → solução/orientação.
2. **Um chamado pode gerar várias notas** — uma por tema útil. Não faça dump do histórico: condense cada tema em markdown próprio, sem inventar fatos.
3. **Classifique pelo setor do assunto** (pastas-raiz: Marketing, Fiscal, RH, DP, Inovação):
   - materiais/campanha em loja → **Marketing**
   - sistemas, acessos, Backoffice → **Inovação**
   - pagamentos, Pix, caixa, devoluções → **Fiscal**
   - Suporte a lojas **não é setor**: é o assunto que define o setor (acima).
   Dentro do setor, use a subcategoria temática existente (ex.: `Fiscal/Pagamentos e Pix`); se não houver, proponha na raiz do setor.
4. Termine a nota com `Relacionado: [[Setor]]` e a proveniência: `Origem: chamado #N`.
5. **Acontecimento temporal:** se o tema for um dia/campanha específica (data no título ou campanha datada), comece o conteúdo (após o título) com:
   `> ⚠️ **Observação:** Acontecimento temporal (DATA) — registro de um dia/campanha específica. Não é informação global nem regra permanente; vale como referência histórica.`
   Procedimento sem data é informação global: sem a observação.

## O que NÃO entra

- **Folha de pagamento** (holerite, adiantamento salarial, demonstrativo, processamento de folha): não extraia nada.
- **Conteúdo sensível de RH/DP** (dado pessoal, confidencial): não publique direto — sinalize que precisa da permissão do admin do vault (supervisor) e deixe a proposta pendente.

## Antes de propor

- Busque no Brain (`brain_buscar`) se já existe nota do mesmo tema: se houver, proponha **atualizar** a nota existente em vez de duplicar.
- Ao final, resuma por chamado: notas propostas (setor/subcategoria), o que foi descartado e por quê, e o que ficou pendente de aprovação.
