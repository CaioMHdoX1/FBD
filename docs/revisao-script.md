# Revisão do script `curadoria_filmes.sql`

Revisão feita em 27/11/2026 com base no enunciado do Trabalho Final (CK0443).
Validado rodando o script num banco PostgreSQL vazio.

## Problemas encontrados e correções aplicadas

| # | Problema | Correção |
|---|---|---|
| 1 | **Script não rodava**: `;` após `(8,'L-008',...)` no INSERT de `LataArmazenamento` deixava 4 linhas soltas (erro de sintaxe). | Trocado `;` por `,`. |
| 2 | Lata `L-012` apontava para cópia 9, que não existia (erro de FK). | Criada a cópia 9 (`T-009`, 2º rolo do filme 1, sem intervenção). |
| 3 | Item 3: pergunta do INTERSECT não batia com a consulta; resultados vagos/errados. | Pergunta separada para 3a e 3b; resultados reais. |
| 4 | Item 4 sem "Resultado esperado". | Adicionado `97.22`. |
| 5 | Item 5: comentário dizia 8 linhas (são 9) e faltava `ORDER BY`. | Corrigido. |
| 6 | Item 6: resultado "(possível) ... etc.". | Resultado real. |
| 7 | Item 7 retornava vazio (ruim para explicar). | A nova cópia 9 não tem intervenção → retorna T-009. |
| 8 | Item 8: comentário vago. | Resultado real com a média (4,5 dias). |
| 9 | Item 9: resultado só "8 linhas". | Listadas as 8 linhas. |
| 10 | Item 10: comentário dizia "nenhum", mas retorna o filme 9. | Corrigido. |
| 11 | Item 11: consulta da view duplicada. | Removida a duplicata. |
| 12 | Trigger definido fora da seção dos itens. | Função + trigger movidos para o Item 12, com "Regra:" e teste comentado. |

Também: removido cabeçalho `-- Filmes` duplicado e renumeradas as seções.

## Resultados esperados (após as correções)

1. Intervenções 3, 4, 5, 6
2. Filmes 3, 4
3. 3a: 1, 3, 4, 5 · 3b: 1, 3, 5
4. 97.22
5. 9 linhas (filme 1 = 2, filmes 2–8 = 1, filme 9 = 0)
6. SC-01 = 4 latas, SC-03 = 2 latas
7. Cópia 9 (T-009)
8. Cópias 1 (T-001) e 3 (T-003)
9. 8 linhas
10. Filme 9 (Fragmentos de Fortaleza)
11. Cópias 2, 4, 5, 8
12. Teste de 44 dias é barrado com o erro do trigger

## Pendências de modelagem (a analisar pela equipe — não aplicadas)

- **Entidade fraca**: `CopiaFisica` e `LataArmazenamento` estão comentadas como fracas, mas têm PK própria (`SERIAL`). Opções: tornar `LataArmazenamento` fraca de verdade (PK `(id_copia, codigo_etiqueta)`, sem `id_lata`) ou adicionar um atributo multivalorado (ex.: telefones do restaurador). Deve bater com DER e esquema do PDF.
- Comentários `[NOVO CHECK]` / `[NOVO UNIQUE]` / `[NOVA CHAVE PARCIAL]` parecem resto de versões; considerar limpar.
