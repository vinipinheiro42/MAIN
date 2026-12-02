---
id: CARREIRA-CV
role: "Adaptar CV a uma vaga sem inventar"
updated_at: "2026-12-02"
load_when: ["cv", "curriculo", "adaptar"]
---
# CV por vaga
- **Skill:** `candidatura-adaptada` (adaptar CV e preencher formulário). Fonte única: `/workspace/linkedin/cv.txt` e `/workspace/jobsearch/applications/cv-en.md`.
- Estrutura: banco mestre → módulos por cargo (FDE, FDDS, AI Eng, DE, DS, AE) → CV da vaga. Saída em `/workspace/curriculos/<vaga>/` (`src/`, `.docx`, `.pdf`, `png/`).
- Regras: nenhuma experiência, métrica ou ferramenta inventada; onde falta número, `[preencher]`; projeto de portfólio rotulado como portfólio; inglês declarado B2.
- Cuidado conhecido: títulos do CV e do LinkedIn divergem (ver `cv-en.md`); alinhar antes de qualquer candidatura.
- CVs públicos não levam nomes de empregadores além do que o CV real já mostra ao recrutador, e não levam dado interno; CVs privados (`priv_cvs/`) podem ter a trajetória completa e **não** são versionados (PDF ignorado no git).
- Revisão: Guardião confere cada afirmação contra `cv.txt` antes do sim do Vini.
