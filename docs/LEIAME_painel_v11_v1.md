# Painel v11 (14/12/2026): filtro por tema nas votações
Entrada nova: modulo4_blocoD_20261214_174615.zip (m4_proposicoes_temas: 945 linhas, 432 de 530 proposições com tema, 30 temas; diag funcionarios).
Gerar: python3 -I gera_painel_html_v6.py PASTA_MOD2 SAIDA.html modelo_painel_v11.html PASTA_B PASTA_D PASTA_F PASTA_G propostas_zucco_v4.csv
Conferência (Python = painel): votações de Plenário com tema 1.144 de 1.163; Meio Ambiente 122, Saúde 76, Educação 65. Nota nova em "Sobre os dados".
Equipe (funcionarios): dataset oficial funcionarios.csv (3,46 MB, HTTP 200) com colunas ponto, codGrupo, grupo, nome, cargo, lotacao, atoNomeacao, dataNomeacao, dataInicioHistorico, dataPubNomeacao, funcao, uriLotacao; não tem valor de salário nem deputado explícito (lotacao é texto a investigar); contém NOMES: só agregados poderiam entrar. Não usado ainda.
v12: tabela de promessas reorganizada (4 colunas; área sob o título; situação só na nota)

## Módulo 2 completo (zip modulo2_20261214_180045.zip), painel v13
O zip trouxe arquivos das duas rodadas (142741 e 180045) na mesma pasta; usada só a rodada 180045 (pasta dados_zip_modulo2_20261214_v2).
Comparação com a rodada 142741: despesas 88.657 -> 91.265 (+2.608, todas do Sanderson, id 204416; 31 deputados); proposições 13.817 -> 15.006; discursos 5.193 -> 6.140; frentes 8.673 -> 10.044; órgãos 242 -> 266; histórico 318 -> 384; votos e presença idênticos (29.641; 21.965). Além do Sanderson, três deputados passaram a ter proposições/discursos/frentes que faltavam na rodada anterior: Bohn Gass (id 160538), Heitor Schuch (178964) e Osmar Terra (73692); causa da falha anterior não verificada.
Conferência: painel (Sanderson) 2.608 despesas, R$ 2.165.903,97 em valor líquido normalizado, 786 proposições, 134 discursos; sem erro de console; ranking mostra 31 de 31.
Gerar: python3 -I gera_painel_html_v6.py dados_zip_modulo2_20261214_v2 painel_rs_v13_teste.html modelo_painel_v12.html PASTA_B PASTA_D PASTA_F PASTA_G propostas_zucco_v4.csv
