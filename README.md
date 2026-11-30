## 💻 Calculadora de média acadêmica – UFMS (Ciência de Dados) 💻

Projeto pessoal para acompanhar minhas notas por disciplina e por semestre do curso de Tecnologia em Ciência de Dados (UFMS, EAD).

**Status:** em andamentoˎˊ˗

## O que é  ⸝⸝ ⟡

Uma calculadora feita no Notion, com uma tabela para cada semestre (1º ao 6º) e outra para as optativas. Cada disciplina registra as notas dos módulos e da avaliação presencial, e a tabela calcula a nota final em diferentes cenários ("conta com 2, 3, 4 ou 5 módulos").

🔗Página no Notion: https://sarahlawall.notion.site/Atividades-e-Provas-8a7c5a6043778316b3f2812c87b280ac?source=copy_link

## Dados ⸝⸝ ⟡

`dados/notas_por_disciplina.csv` reúne todas as tabelas em um único arquivo, exportado do Notion e padronizado para análise (nomes de colunas sem acento, decimais com ponto).

| Coluna | Descrição |
| --- | --- |
| `semestre` | 1º ao 6º semestre ou `optativas` |
| `disciplina` | Nome da disciplina |
| `carga_horaria` | Carga horária (preenchida só nas optativas) |
| `modulo_1` a `modulo_5` | Notas dos módulos |
| `modulo_recuperacao` | Nota do módulo de recuperação (opcional) |
| `avaliacao_presencial` | Nota da avaliação presencial |
| `nota` | Nota final registrada no Notion |
| `conta_com_N_modulos` | Nota final se a disciplina contasse N módulos |
| `status` | `avaliada`, `em andamento` ou `sem dados` (disciplinas ainda não cursadas) |

## Fórmula dos cenários ⸝⸝ ⟡

```
conta_com_N_modulos = 0,58 × (soma dos N primeiros módulos ÷ N) + 0,42 × avaliação presencial
```
## Ferramentas ⸝⸝ ⟡

Notion · CSV · (próximos passos: Power BI, Python/pandas)
