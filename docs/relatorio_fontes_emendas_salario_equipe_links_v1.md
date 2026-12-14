# Fontes oficiais: emendas, salário, equipe e links (verificado em 14/12/2026, leitura no Chrome da Marta; nada baixado)
## Emendas — Portal da Transparência (CGU)
- robots.txt: `Disallow` apenas /servidores/, /sancoes/ceaf/, /beneficiados/, buscas e 404; /download-de-dados/ e /emendas não bloqueados.
- Página https://portaldatransparencia.gov.br/download-de-dados/emendas-parlamentares: botão "Baixar arquivo único" (…/UNICO), dicionário de dados em /dicionario-de-dados/emendas-parlamentares, API em /api-de-dados (chave/cadastro NÃO verificado).
- Dicionário (3 visões): (a) Por Emenda: código (12 dígitos = ano + código do autor + nº), ano, tipo, **código e nome do autor (SIAFI)**, município/UF/região de destino (podem vir em branco), função/subfunção/programa/ação, **valor empenhado, liquidado, pago**, restos a pagar; (b) Convênios: convenente, objeto, nº, valor; (c) Favorecidos: favorecido, natureza jurídica, pessoa física/jurídica, UF, município, valor recebido (**pessoa física: omitir, como na cota**).
- Termos de uso: sem restrição de reuso no trecho lido; licença explícita NÃO localizada; tamanho do arquivo NÃO verificado.
- Riscos: autor identificado por NOME SIAFI (não pelo id da Câmara) → ligação por nome é aproximada; emendas de bancada/comissão não são individuais; "emenda Pix" não é rótulo do dicionário (precisa ver os valores reais de "Tipo da Emenda"). Cobertura 2023–2026 e atualização NÃO verificadas.
- Passo seguinte: Bloco E (diagnóstico, só baixa se ≤300 MB e mostra colunas/linhas). Indicadores do site de referência reproduzíveis se os dados permitirem: total pago, total empenhado, nº de municípios, parcela por tipo.
## Salário — Câmara
- Página "Salário dos Deputados" (www2.camara.leg.br/transparencia/acesso-a-informacao/copy_of_perguntas-frequentes/subsidios): subsídio R$ 39.293,32 (Decreto Legislativo 172/2022); página "atualizada em 18/01/2023" → pode estar desatualizada; conferir tabela de remuneração.
## Equipe — Câmara
- "Verba de gabinete e secretário parlamentar": limite R$ 165.806,07 (Ato da Mesa 243/2026); 5 a 25 secretários; salário dos SP R$ 1.710,83 a R$ 12.979,45 (Lei 15.349/26). Nomes: página do deputado e seção Transparência. Gasto efetivo por gabinete: NÃO coletado (Bloco D traz diagnóstico do conjunto `funcionarios`; só agregados, sem nomes).
## Links oficiais implementados no painel v5 (padrões verificados abrindo páginas)
- Proposição: https://www.camara.leg.br/propostas-legislativas/{idProposicao} (abre a ficha de tramitação — conferido com PEC 3/2021).
- Sessão: https://www.camara.leg.br/evento-legislativo/{idEvento} (conferido: Plenário 17/09/2025).
- Deputado: https://www.camara.leg.br/deputados/{id} (conferido: Zucco).
- Votação em JSON: https://dadosabertos.camara.leg.br/api/v2/votacoes/{id}.
