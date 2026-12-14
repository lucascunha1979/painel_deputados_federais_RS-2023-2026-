# Painel v7 (teste), 14/12/2026: diagramação
Base: modelo_painel_v6.html -> modelo_painel_v7.html (mesmo gerador gera_painel_html_v4.py, mesmos 7 argumentos do v6).
Pedido da usuária (capturas): cabeçalhos quebrando palavra por linha, "10 de 14" em 3 linhas na matriz de benefício, primeira coluna some ao rolar.
Mudanças (só CSS e exibição): números sem quebra de linha; cabeçalhos numéricos com largura mínima e alinhados à direita; coluna do deputado fixa ao rolar (tabelas e matriz); matriz com larguras mínimas, rótulos de votação sem quebra, centralização vertical; menu em uma linha com rolagem no celular; despesas da cota sem dados mostram "—" em vez de R$ 0,00 (caso Sanderson, aguardando novo zip do Módulo 2).
Verificação: Playwright 390 e 1200 px, 0 erros de console, sem overflow horizontal da página.

## v8 (modelo_painel_v8.html, painel_rs_v8_teste.html): gráfico mensal da cota
Defeitos (captura da usuária): rótulos de mês sobrepostos; 2026 em preto porque a variável de cor --s4 não existia (quatro anos de dados, três cores).
Correção: rótulo de mês a cada trimestre (jan, abr, jul, out) com marcas nos demais; --s4 criada (claro #8a5cd0, escuro #a37be0). O validador de paleta do skill dataviz não pôde ser executado (script não encontrado); a quarta cor NÃO foi validada para daltonismo.
Verificação: Playwright 390 e 1200 px, 0 erros de console.
