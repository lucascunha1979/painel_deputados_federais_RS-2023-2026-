# Painel dos deputados federais do RS (2023–2026)

Painel de pesquisa sobre os 31 deputados federais do Rio Grande do Sul na legislatura 57. **Não é um site oficial** e não dá nota nem pontuação a ninguém: cada tabela mostra uma medida isolada, com a fonte.

Abra o arquivo `index.html` no navegador (ele é independente, sem servidor). Para ver online, ative o GitHub Pages em *Settings → Pages → Deploy from a branch → main / (root)*.

## O que tem
- Deputados: despesas da cota parlamentar, votações nominais do Plenário (com filtro por tema), proposições, discursos, presença, órgãos e frentes.
- Emendas individuais (2023–2026): empenhado, liquidado e pago, por deputado, por área e por município do favorecido (só pessoa jurídica).
- Votos sobre o "próprio benefício": lista de 14 votações da Câmara adotada do Fato Carimbado; classificação editorial deles, não validada aqui.
- Promessas: 456 propostas do programa de governo "O Rio Grande pode mais" (Zucco, governador eleito), com o texto literal e a página do PDF. O painel não avalia cumprimento.

## Fontes
- Câmara dos Deputados, Dados Abertos (API e arquivos CSV anuais), coleta de 14/12/2026.
- Portal da Transparência (CGU): arquivo de emendas parlamentares.
- Programa de governo registrado na Justiça Eleitoral (PDF de 107 páginas).
- Inspiração de método: politicometro.org e fatocarimbado.com.br. Nenhum código nem dado desses sites foi copiado; a lista de 14 votações e a metodologia de "benefício próprio" são citadas como deles.

## Limites que o painel declara
- Participação = votos registrados ÷ 1.163 votações de Plenário; não separa falta de licença e não é comparável entre quem entrou ou saiu do mandato.
- A API da Câmara devolveu `valorLiquido` com o sinal trocado em parte dos documentos na coleta de 14/12/2026; o painel normaliza (sinal do valor do documento) e avisa na página "Sobre os dados".
- Emendas: autor ligado ao deputado por nome idêntico; emendas de bancada, comissão e relator não são atribuídas; o município é o do favorecido.
- Pessoa física nunca é exibida (despesas, favorecidos de emendas). Equipe de gabinete e Justiça ainda não estão no painel.

## Como foi feito
Os passos, os scripts e as verificações de cada etapa estão em `docs/`. Cada correção foi salva como nova versão (v1, v2…), sem sobrescrever as anteriores.
