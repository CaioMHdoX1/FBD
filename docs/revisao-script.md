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

## Correções de modelagem (29/11/2026)

| # | Problema | Correção |
|---|---|---|
| 1 | **Linha 1 do `.sql` começava com `amar`** (lixo de digitação): o script quebrava no primeiro `CREATE TABLE`. | Removido. |
| 2 | **Entidade fraca contraditória**: `CopiaFisica` e `LataArmazenamento` eram desenhadas como fracas, mas tinham PK própria. | `CopiaFisica` agora é forte (PK `id_copia`, tombo `UNIQUE`). `LataArmazenamento` é a única fraca: sem `id_lata`, PK `(id_copia, codigo_etiqueta)`. DER, esquema, regras (3, 4 e 7), SQL, README e slides ajustados. |
| 3 | Item 6 usava `COUNT(l.id_lata)`. | Passou a `COUNT(*)`. |
| 4 | PDF: esquema relacional começava no fim da página 2. | PDF refeito: regras na pág. 1, DER sozinho na pág. 2, esquema sozinho na pág. 3. |
| 5 | Cardinalidades misturadas (`0..N`/`0..1` no autorrelacionamento). | Tudo em `1` / `N`; autorrelacionamento com os papéis "sequência" (N) e "anterior" (1). |
| 6 | Comentários `[NOVO CHECK]`, `[NOVO UNIQUE]`, `[NOVA CHAVE PARCIAL]` e comentário errado de "entidade fraca" em `CopiaFisica`. | Removidos/corrigidos. |

Script revalidado do zero em PostgreSQL 16, sem erro; os 12 resultados esperados continuam iguais. O trigger barra o teste de 44 dias e a PK da lata barra `(id_copia, codigo_etiqueta)` repetido.

## Para a apresentação (perguntas prováveis)

- **Por que `LataArmazenamento` é fraca?** Não existe sem a cópia e não tem identificador próprio: `codigo_etiqueta` só identifica a lata dentro de uma cópia (a mesma etiqueta pode repetir em cópias diferentes). A PK é composta `(id_copia, codigo_etiqueta)`.
- **Por que `CopiaFisica` não é fraca?** Tem identificador próprio (número de tombo, único em todo o acervo), então é forte. `(id_filme, numero_rolo)` é só uma restrição `UNIQUE` adicional.
- **Por que `IntervencaoRestauracao` tem `id_intervencao`?** No DER é um relacionamento ternário (cópia, restaurador, equipamento) com atributos. No esquema vira tabela, e o id próprio existe porque a mesma combinação pode se repetir em datas diferentes.
