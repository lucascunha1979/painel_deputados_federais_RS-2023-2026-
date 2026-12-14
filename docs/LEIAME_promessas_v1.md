# Promessas (programa de governo de Zucco), 14/12/2026
Entrada: entrada/plano_zucco_2026RS210002547857.pdf (enviado por Marta; 107 páginas; PDF com texto, sem OCR).
Passos: (1) pdftotext -layout -> plano_texto_v1.txt; (2) python3 -I extrai_propostas_v2.py plano_texto_v1.txt propostas_zucco_v2.csv; (3) painel v9: python3 -I gera_painel_html_v5.py PASTA_MOD2 SAIDA.html modelo_painel_v9.html PASTA_B "" PASTA_F PASTA_G propostas_zucco_v2.csv.
Regra do extrator: cada proposta começa numa linha "_" do PDF; título = linhas em maiúsculas seguintes; texto = linhas até o próximo "_"; eixo e área = títulos impressos no plano (páginas 6-106; mapa de páginas escrito no script). Sem IA, sem resumo, sem reclassificação.
Resultado: 456 propostas (= 456 marcadores "_" no texto), 29 áreas + projetos estratégicos (14, numerados). v1 do script deixava o rodapé "ZUCCO GOVERNADOR | SILVANA COVATTI VICE n" dentro de 456 textos e juntava "Concessões, PPPs" em Energia; v2 corrige (v1 mantido).
Não comparado: lista de 59 do Fato Carimbado (critério diferente: promessas "mensuráveis", com dependência e prazo). Não equiparar.
Limites: origem do PDF (TSE) não validada pelo site; o PDF é de 12/08/2026 (metadados); eventual versão posterior do plano não verificada; projetos estratégicos (pp. 101-106) seguem formato "Problema/Entregas" e entram com o texto inteiro.
Painel v9: modelo_painel_v9.html + gera_painel_html_v5.py (nova página #/promessas).

## Atualização v2 (14/12/2026) — campos "como no Fato Carimbado"
Pedido: a usuária mostrou cartões do site (tipo "ato do governo/depende do federal", prazo, "quem precisa agir", "como vai ser conferida", situação).
Disponível no plano: texto literal e página (já tínhamos). Feito por regra literal, sem IA: coluna "atores citados no texto" (União/governo federal, Assembleia/projeto de lei, municípios, Judiciário/MP/TCE, iniciativa privada/concessão): 59 citam municípios, 19 iniciativa privada, 14 União, 4 Judiciário/MP/TCE, 2 Assembleia. Isso é só menção no texto, NÃO é "depende de".
Testado e descartado: prazo por regex (1 achado em 456, falso positivo: "Política ... 2025-2030"); o plano quase não traz prazo. Script extrai_propostas_v4.py (v2 e v3 mantidos), saída propostas_zucco_v4.csv.
Não disponível sem curadoria: tipo de ação (ato do governo, lei, orçamento), "quem precisa agir" e "como será conferida" são interpretações do Fato Carimbado; não copiamos. Só poderíamos fazer com fontes oficiais verificadas uma a uma e critério próprio, a decidir com a usuária.
Situação: fixa "Não avaliada até a posse (6/1/2027)". Painel v10 (modelo_painel_v10.html, gera_painel_html_v6.py).

## Curadoria (14/12/2026): o que foi possível sem inventar
Pedido da usuária: curadoria de TODAS as áreas, com tipo de ação, quem precisa agir, como será conferida e prazo.
Feito (regra fixa, sem IA; extrai_propostas_v5.py, saída propostas_zucco_v5.csv): coluna "natureza pelo verbo" (primeiro verbo da proposta: aperfeiçoar 117, integrar/articular 61, planejar/avaliar/monitorar 51, ampliar 45, criar/implantar 37, apoiar/financiar 36, manter 23, concluir/executar 16, projeto estratégico 14, outros verbos 56). NÃO é tipo jurídico.
Achado: o texto das propostas quase não permite saber se é lei, decreto, obra ou orçamento (só 5 mencionam lei/projeto de lei, 1 decreto/portaria); verbos genéricos dominam. Prazo: nenhum confiável. Quem age: o plano diz (p.5) que as propostas são "voltadas àquilo que depende da ação do Governo do Estado"; citações de União, Assembleia etc. ficam na coluna de atores citados.
Planilha de trabalho: curadoria_promessas_v1.csv (456 linhas; campos instrumento, prazo, como conferir, fonte oficial, data de verificação em branco ou "não definido"). Só se preenche com fonte oficial verificada (DOE-RS, Assembleia, orçamento estadual, portal de transparência), proposta por proposta.
Painel v14 (gera_painel_html_v7.py + modelo_painel_v13.html) publicado como atualização do artefato.
