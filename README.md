# Arquitetura: pagamento de boletos (AWS)

Refinamento da arquitetura de pagamento de boletos (débito online via correspondente).

## Estrutura

| Pasta | Conteúdo |
|---|---|
| [`original/`](./original/) | Desenho original, sem alterações: draw.io, PNG e Excalidraw |
| [`docs/`](./docs/) | Análise, ADRs, backlog e plano de execução |
| [`diagramas/`](./diagramas/) | Diagrama refinado proposto (`.drawio` editável + `.png` exportados e conferidos visualmente das páginas 1 e 2) |

## Por onde começar

1. [`docs/arquitetura-pagamento-boletos-refinamento.md`](./docs/arquitetura-pagamento-boletos-refinamento.md): análise, achados A-01..A-21, máquina de estados e sequências, ADR-001 a ADR-013, backlog B-01 a B-30, checklist de descoberta, perguntas em aberto e referências verificadas.
2. [`docs/arquitetura-pagamento-boletos-plano.md`](./docs/arquitetura-pagamento-boletos-plano.md): plano das Ondas 0 e 1 + B-06/B-24/B-27 (tarefas T-01 a T-47, gates A–H, bloqueios externos e Definition of Done).
3. [`diagramas/arquitetura-pagamento-boletos-aws-refinada.drawio`](./diagramas/arquitetura-pagamento-boletos-aws-refinada.drawio): duas páginas — **1. Fluxo refinado** ([PNG](./diagramas/arquitetura-pagamento-boletos-aws-refinada-p1-fluxo.png)) e **2. Rede e segurança** ([PNG](./diagramas/arquitetura-pagamento-boletos-aws-refinada-p2-rede.png)). Abra no draw.io desktop ou em diagrams.net.

## Pendências externas

- Homologação SISPAG/EP9 (`B-01`): códigos de "não encontrada" na EP9 (`P-20`), códigos de replay/409/422 e de recusa do `POST simulação` (`P-21`), formato UUIDv5 e início da janela de 24 h.
- Validação com o negócio: semântica dos estados (`P-12`), NFRs e volumes reais (`ADR-013`).
- Checklist de descoberta do estado atual (`B-02`, itens 1–11 da seção 6.1 da análise, incluindo borda e egress TGW/NAT).
- DPO (site do Datadog / LGPD art. 33, ROPA/RIPD e payload persistido) e compliance (enquadramento nas Res. CMN 4.893/2021, 4.935/2021 e 5.274/2025 e Lei 9.613/1998).
# arquitetura-pagamento-boletos
