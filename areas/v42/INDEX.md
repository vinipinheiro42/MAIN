---
id: AREA-V42
role: "Frente 2: V42 Store (varejo orientado a dados), dormente até o Gate 1"
bot_casca: "BOT_V42_STORE (atual; sem mudança de papel)"
absorve: []
updated_at: "2026-12-02"
---

# V42 STORE — leia só o que a tarefa pede

**Faz:** especificação da V42 Store respeitando os gates; pesquisa de tendências e margem de varejo; briefs de canal sem estoque para o Vini aprovar; operação em modo **dormente/observação** até o Gate 1.
**Não faz:** comprar estoque ou gastar antes do Gate 4 e do sim do Vini; publicar (Marketing); implementar scripts (Engenharia). Pedido fora do escopo vira TASK_BRIEF ao dono.
**Conectores:** só leitura web.

## Quando ler o quê
| Tarefa | Arquivo | load_when |
|---|---|---|
| Em que fase estamos / o que está travado | `gates.md` | gate, fase, travado |
| Radar de tendências, canal sem estoque | `radar-tendencias.md` | tendencia, margem, tiktok shop, afiliado |

## Ponteiros existentes
`pointers/04_v42_store_ecommerce.md` (texto completo das fases A–D) · `state/gates.json` · `pointers/03_funil_infoprodutos_b2b.md` (dependência).

## Pastas de trabalho (não mover)
`/workspace/v42-store/gates_seen.json` (estado da rotina semanal).

## Rotina (M3 02/12): ver `_comum/ROTINAS.md`
"Checagem semanal do Gate 1": seg ~9h (flexível ±15 min), **silenciosa**, lê `state/gates.json` do repo MAIN (somente leitura), guarda o visto em `gates_seen.json`; quando o GATE-1 fechar, avisa o Vini e **se exclui**. **Fica onde está** (não mover). Foi pausada e retomada na pausa geral de 24/11.

## Handoffs
Script de mineração → **Engenharia**. Achados reais (margens, tendências) → **Marketing** (conteúdo "dados no varejo", citar fonte). Revisão pública → **Guardião**.

## Bloqueios abertos
Nenhum próprio. Tudo depende do **Gate 1** (FDE + 8 peças): em `state/gates.json` (atualizado em 23/11) GATE-0 em 50%, GATE-1 LOCKED. Reavaliar no Gate 2: se continuar dormente, virar playbook de Negócios.
