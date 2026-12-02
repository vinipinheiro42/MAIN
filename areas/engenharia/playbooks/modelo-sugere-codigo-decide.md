---
id: ENG-MODELO-SUGERE
role: "Arquitetura padrão para automação com LLM que executa ações reais"
bot_origem: "AUTOMAÇÃO B2B, TRÁFEGO PAGO"
updated_at: "2026-12-02"
load_when: ["sinal", "decisao", "idempotente", "skip", "limite", "botao de parar"]
---
# O modelo sugere, o código decide
Skill viva: `modelo-sugere-codigo-decide`. Resumo:
- **Sinal:** eventos só sobre dados fechados, cada um com ID único.
- **Decisão:** a saída do modelo é um JSON de formato fixo; o que não fizer parse vira `SKIP`.
- **Execução:** idempotente pelo ID do sinal; o mesmo ID nunca gera duas ações.
- **Risco:** limites ficam **no código**, não no prompt; dado velho vira `SKIP`; existe botão de parar.
- **Log:** cada `SKIP` e cada ação registrados com o mesmo nível de detalhe.
Uso: régua de cobrança, orçamento de anúncio, qualquer ação com dinheiro, cliente ou publicação.
