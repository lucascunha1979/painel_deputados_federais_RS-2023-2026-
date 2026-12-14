# Painel v6 (teste): acrescenta Emendas (14/12/2026)
Arquivos: modelo_painel_v6.html (a partir do v5), gera_painel_html_v4.py (a partir do v3), painel_rs_v6_teste.html.
Uso: python3 -I gera_painel_html_v4.py PASTA_MOD2 SAIDA.html MODELO.html PASTA_BLOCO_B [PASTA_TEMAS|""] [PASTA_BLOCO_F] [PASTA_BLOCO_G]
Entradas novas: m4_emendas_deputado_municipio_funcao_*.csv (Bloco F); m4_emendas_municipios_pj_*.csv (Bloco G, opcional).
Novidades: aba "Emendas" por deputado (empenhado/liquidado/pago, por ano, por função, por tipo; parcela de Transferências Especiais; tabela por município quando houver Bloco G); página global #/emendas (tabela por deputado + busca "quanto foi para o município"); KPI no Resumo; notas em Sobre.
Verificação: total Zucco no painel = Python = R$108.623.026,92 empenhado / R$74.047.596,76 pago; 0 erros de console; sem overflow a 390 px. Um erro (índice de ordenação) foi achado e corrigido na própria v6. Busca por município testada com UMA linha fictícia injetada só em memória do navegador (não gravada); o painel gerado não contém dados fictícios.
Limites: autor ligado por nome idêntico; emendas de bancada/comissão/relator não atribuídas; Zucco sem linhas de 2023 (causa não verificada); município só vem do Bloco G (ainda não rodado); filtro por tema de votações aguarda Bloco D.

## Atualização (Bloco G recebido, 14/12/2026)
Entrada: modulo4_blocoG_20261214_160519.zip (m4_emendas_municipios_pj: 12.038 linhas; total PJ R$ 3.836.256.197,83 para os 31; PF só total, R$ 2.354.688,61, não exibido por deputado no painel). Gerar com 7º argumento = pasta do Bloco G.
Mudanças no modelo: filtro "Natureza jurídica" na tabela por município; busca por município com caixa "só prefeituras e fundos municipais" (marcada por padrão; naturezas "Município" e "Fundo Público da Administração Direta Municipal"). Município = o do FAVORECIDO, não necessariamente onde a obra foi aplicada.
Conferências (Python = painel): Zucco 252 linhas, R$ 85.472.020,78 (PJ, todos os UF), 116 municípios do RS; só prefeituras/fundos: 116 municípios, R$ 57.607.208,08. Coincidências numéricas com a captura do Fato Carimbado (R$85 mi; 116 prefeituras) NÃO são tratadas como equivalência: não sei qual deputado a captura mostra nem a regra do site.
Esclarecimento da usuária: "busca temática" = tema das proposições/votações (meio ambiente, saúde, educação…), não só emendas. Fonte prevista: API /proposicoes/{id}/temas (Bloco D, ainda não rodado). Função orçamentária das emendas é tema secundário.
