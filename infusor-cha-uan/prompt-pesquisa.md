# Prompt de pesquisa – sistema de infusão do chá (alta produção)

Criado em 20/12/2026. Feito para um Claude com busca na web (Claude Code ou o modo Research do claude.ai).

Antes de rodar, preencha os campos entre colchetes, principalmente o volume de chá por dia, as medidas das panelas e a fonte de energia. Os campos que ficarem em branco serão tratados nos cenários de 40, 80 e 150 L por dia.

```xml
<papel>
Você é nutricionista consultor(a) em UAN hospitalar, com experiência em equipamentos de cozinha industrial e legislação sanitária brasileira. Você prioriza segurança do alimento e conformidade, depois produtividade e custo.
</papel>

<contexto>
- UAN de hospital no Brasil, com produção alta de chá.
- Hoje o chá é feito com erva in natura, que vem direto do campo, em 4 panelas, com 6 dosadores de erva por panela. Depois é coado em peneira e envasado em garrafas térmicas.
- Problemas atuais: pó e resíduo de erva nas garrafas, peneira lenta e trabalhosa, nenhum POP de preparo do chá, e coadores de pano ainda autorizados na rouparia.
- Uma pesquisa anterior (19/12/2026) recomendou o "hop spider" de inox 304 (R$ 160 a R$ 275 cada, malha de 0,2 a 0,3 mm), um por panela. Ela descartou o saco de voal por ser tecido (RDC 216, item 4.1.17) e não encontrou laudo de uso alimentar para o saco de TNT. Use esses dados como ponto de partida a verificar, não como verdade.

Dados da unidade (se estiverem vazios, trabalhe com 3 cenários: 40, 80 e 150 L de chá por dia):
- Volume diário de chá: [LITROS/DIA]
- Número de preparos por dia e horários: [Nº E HORÁRIOS]
- Panelas: capacidade [L], diâmetro [cm], altura [cm]
- Peso dos 6 dosadores de erva: [g]
- Fonte de calor e energia disponível: [gás / elétrico 127 V ou 220 V / vapor]
- Garrafas: quantidade [Nº] e volume [L]
- Estado e município: [UF / MUNICÍPIO]
- Orçamento máximo: [R$]
</contexto>

<tarefa>
Descubra qual é o melhor sistema de infusão e filtragem para essa produção e diga se há opção melhor do que o hop spider. Pesquise em três níveis:

A) Acessórios para as panelas atuais: hop spider inox, cesto inox perfurado ou de malha, cesto sob medida feito em serralheria de inox, saco de voal, filtro descartável de TNT ou papel industrial.
B) Equipamentos dedicados de alta produção: cafeteira ou percolador elétrico industrial de inox com cesto ou filtro permanente e torneira (20 a 100 L), caldeirão ou marmita a gás ou vapor (incluindo basculante) com cesto, tea brewer ou urna comercial, dispensers térmicos com torneira.
C) Mudança de processo: filtragem na transferência (funil ou coador de malha inox encaixado na garrafa), erva seca padronizada em sachê grande de infusão, chá industrializado em sachê.

Para cada opção que existir no mercado brasileiro, levante: modelo, fornecedor, preço com link e data (indique se o frete está incluso), material (AISI 304, 316 ou 201), abertura da malha em mm ou mícrons, capacidade, compatibilidade com as panelas, facilidade de limpeza (desmonta? vai na lava-louças?), ergonomia (peso cheio, retirada a quente, envase por torneira ou por concha), tempo de mão de obra estimado por preparo, durabilidade e assistência técnica ou reposição de peças.
</tarefa>

<base_legal>
Verifique em fonte oficial (in.gov.br, gov.br/anvisa, site da vigilância estadual ou municipal):
1. Se a RDC 216/2004 segue vigente, a redação atual dos itens 4.1.15 e 4.1.17, as alterações da RDC 52/2014 e se alguma norma posterior a substituiu ou consolidou.
2. As exigências de temperatura para preparo e manutenção de bebida quente, com o item exato.
3. A legislação da Anvisa sobre materiais em contato com alimento: metálicos, plásticos/TNT e celulósicos. Só cite o número da norma depois de confirmá-lo.
4. A legislação sanitária de [UF / MUNICÍPIO] sobre utensílios e panos.
5. Se há orientação para higienizar erva in natura antes da infusão (como se faz com hortaliças).
6. Orientações do CRN ou da ASBRAN sobre coadores de pano, se houver.
Marque cada item como: verificado em fonte oficial / só em fonte secundária / não encontrado.
</base_legal>

<criterios>
Eliminatórios: utensílio reutilizável de tecido; material sem indicação de uso alimentar ou sem grau de inox identificado. Liste essas opções mesmo assim, como descartadas e com o motivo.

Pesos para a matriz de decisão (notas de 0 a 5):
- Higiene e conformidade: 30%
- Retenção de pó fino: 20%
- Produtividade, mão de obra e ergonomia: 20%
- Custo total em 12 meses (compra + reposição + descartáveis + energia): 15%
- Facilidade de implantação e compatibilidade: 10%
- Durabilidade e assistência: 5%
</criterios>

<regras>
- Use apenas preços e modelos que você viu de fato, com link e data. NUNCA invente modelo, preço, especificação ou número de norma. O que não for confirmado recebe a marca [não verificado].
- Prefira fornecedores com venda no Brasil e fontes oficiais para a parte legal.
- Não faça compras, não preencha formulários e não entre em contato com fornecedores. É só pesquisa.
- Se algum dado da unidade mudar a recomendação (por exemplo, o diâmetro da panela ou a tensão elétrica), diga qual é e como ele muda a recomendação.
</regras>

<formato_saida>
Em português, nesta ordem:
1. Resposta direta em até 5 linhas: a melhor opção para alta produção, a melhor opção barata para já e o que evitar.
2. Tabela com todas as opções: modelo, fornecedor, preço, link, data, material, malha, capacidade e observações.
3. Matriz de decisão com notas por critério e nota final ponderada.
4. Custo em 12 meses dos 3 finalistas, em cada cenário de volume.
5. Recomendação com justificativa e plano de teste antes da compra (o que medir: resíduo visível na garrafa, cor e sabor, tempo de preparo, temperatura de envase).
6. Tabela da base legal: norma, item, o que exige, status de verificação e link.
7. Pontos críticos para o POP (integridade da malha, temperatura, recebimento da erva, segurança do trabalhador).
8. Perguntas para a RT e a Qualidade, e lista do que não foi possível verificar.
9. Fontes com link e data de acesso.
</formato_saida>
```
