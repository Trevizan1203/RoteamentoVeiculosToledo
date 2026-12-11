# Roteamento dinâmico de veículos em Toledo-PR

Código do meu TCC sobre o problema de roteamento de veículos com capacidade (CVRP) quando a malha viária muda durante a operação. Um evento, como um congestionamento numa região da cidade, deixa algumas ruas mais lentas, e a pergunta é o que fazer com as rotas que já estão em andamento.

O programa monta a malha viária de Toledo a partir de um extrato do OpenStreetMap, gera um plano inicial de entregas com um algoritmo genético e, quando o evento acontece, compara três estratégias de resposta:

- **estática**: os veículos seguem o plano e o trajeto original, só que mais devagar nas ruas afetadas;
- **reinício**: o algoritmo genético roda de novo sobre o problema que sobrou, partindo de uma população aleatória;
- **reaproveitamento**: o algoritmo genético roda de novo, mas parte da população que já tinha sido evoluída para o plano inicial.

O projeto é em C# (.NET 10). A agregação dos resultados é feita num script Python à parte.

## Organização

```
src/
  Dvrp.Domain/           modelo e algoritmos (é onde está quase tudo)
  Dvrp.Infrastructure/   leitura do OpenStreetMap
  Dvrp.Application/      vazio por enquanto
  Dvrp.Api/              esqueleto de API, ainda sem uso
tests/
  Dvrp.Domain.Tests/     testes de unidade (xUnit)
  Dvrp.Playground/       experimentos do trabalho e script de agregação
```

A dependência vai sempre na mesma direção: o `Domain` não conhece ninguém, a `Infrastructure` depende do `Domain`, e os projetos de teste e de experimento usam os dois.

### Dvrp.Domain

Separado por assunto, uma pasta para cada parte do problema.

**Graph**: a malha viária e o que acontece com ela no tempo.
- `DirectedGraph`, `Node` e `Edge` formam o grafo dirigido, guardado em formato CSR (cada nó aponta para um trecho contíguo do vetor de arestas). O custo de cada aresta é o tempo de travessia em segundos.
- `RoadEvent` descreve um evento: uma área retangular e um fator que multiplica o tempo das arestas dentro dela. `RoadEventApplier` aplica o evento e devolve um grafo novo, sem mexer no original.
- `RouteTimeline` posiciona uma rota no tempo, aresta por aresta. É com ela que se sabe onde cada veículo está num instante qualquer (`VehiclePosition`) e onde ele fica disponível depois do evento (`EventAnchor`). A regra é que o veículo pego no meio de uma rua termina essa rua antes de mudar de plano.
- `RouteGeometry` guarda o trajeto físico de uma rota. A estratégia estática usa isso para manter o veículo no mesmo caminho em vez de deixar o roteamento escolher um desvio.

**Pathfinding**: caminhos mínimos sobre o grafo.
- `DijkstraPathfinder` faz uma busca de um nó para todos. É o que preenche a matriz de custos, uma busca por linha.
- `AStarPathfinder` busca o caminho entre dois nós, com a heurística de tempo de `Common/GeoMath` (distância de Haversine dividida pela maior velocidade da malha). É usado para reconstruir o trajeto das rotas.

**Logistics**: os pontos do problema e os custos entre eles.
- `LogisticPoint` e `DeliveryPoint` são o depósito e os clientes, com coordenada e demanda.
- `CostMatrixService` associa cada ponto ao nó mais próximo da malha e monta a `CostMatrix`, com tempo e distância entre os pares. O índice 0 é o depósito e 1..n são os clientes. Na reotimização a matriz ganha índices extras para as posições atuais dos veículos.

**Optimization**: o algoritmo genético.
- `Chromosome` é um "giant tour", uma permutação dos clientes sem divisão em rotas.
- `SplitService` é quem divide esse tour em rotas, por programação dinâmica, respeitando a capacidade de cada veículo. Ele aceita veículos saindo de lugares diferentes e com capacidades diferentes, que é a situação depois de um evento. Se o tour não cabe na frota, aparecem rotas extras com penalidade na função objetivo.
- `GeneticOperators` tem o torneio binário, o cruzamento e as mutações (troca e inversão).
- `GeneticAlgorithmEngine` junta tudo. O mesmo motor resolve o problema original e o problema restante depois do evento.
- `VehicleRoute` e `GaRunResult` são o resultado: as rotas e o motivo de parada.

**Reoptimization**: como descrever o problema que sobrou depois do evento.
- `ReoptimizationSnapshot` é o estado no instante do evento: quais clientes já foram atendidos, quais faltam, onde cada veículo ativo está e quanta capacidade ainda tem (`VehicleState`). Cada snapshot nasce do anterior, o que permite encadear mais de um evento.
- `ReoptimizationContext` junta o snapshot com a matriz de custos calculada no grafo já penalizado, a partir da posição de cada veículo. É a entrada do algoritmo genético na reotimização.

### Dvrp.Infrastructure

- `Osm/OsmRoadNetworkParser` lê o arquivo `.osm` com o OsmSharp, fica só com as vias para carro, respeita mão única e rotatórias e usa a velocidade da via (ou um valor padrão por tipo de via).
- `Osm/StronglyConnectedComponentsFilter` reduz a malha ao maior componente fortemente conexo (Tarjan). Sem isso, a matriz de custos quebra, porque um extrato real do OSM sempre tem ruas sem saída e trechos de mão única que não voltam.

### Dvrp.Application e Dvrp.Api

Os dois existem só como estrutura para uma API futura. A `Api` ainda é o template padrão do ASP.NET e não chama nada do domínio.

### Testes

`tests/Dvrp.Domain.Tests` cobre as partes em que é fácil errar sem perceber: o snapshot e o contexto de reotimização, o Split com várias origens (inclusive comparando com força bruta em instâncias pequenas), o algoritmo genético sobre o contexto e o experimento com evento no meio da operação. Quase todos usam grafos pequenos montados à mão, com os valores esperados escritos no comentário da classe.

A pasta `Oracles/` guarda as versões antigas do Split e do algoritmo genético. Elas não são usadas no programa, só servem de referência para conferir que a versão nova dá exatamente o mesmo resultado no caso clássico, com todos os veículos no depósito.

### Experimentos

`tests/Dvrp.Playground` é o programa que gera os resultados do trabalho, sobre a malha de Toledo em `Data/toledo.osm`:

- `Runners/DynamicReoptimizationExperiment` monta uma instância (300 clientes, capacidade 100), gera o plano inicial e roda as três estratégias a partir do mesmo snapshot e do mesmo grafo penalizado.
- `Runners/DynamicReoptimizationBatchRunner` repete isso para várias seeds, penalidades, áreas e frações de clientes já atendidos no momento do evento, e grava tudo num CSV.
- `Runners/GaCalibrationRunner` testa combinações de parâmetros do algoritmo genético, sem evento, com seeds diferentes das do lote.
- `scripts/agregar_lote.py` lê o CSV do lote e gera as tabelas, um resumo em Markdown e as figuras.

## Como rodar

Testes:

```
dotnet test
```

Experimentos (de dentro de `tests/Dvrp.Playground`):

```
dotnet run -c Release -- calibracao
dotnet run -c Release -- lote
dotnet run -c Release -- lote 0 0.5 --geracoes 500
```

No `lote`, os números são as frações de clientes atendidos quando o evento acontece (o padrão é 0, 0.25, 0.5 e 0.75) e `--geracoes` muda o limite de gerações da reotimização. Os CSVs vão para `tests/Dvrp.Playground/output/`.

Agregação:

```
cd tests/Dvrp.Playground/scripts
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
.venv/Scripts/python agregar_lote.py ../output/dvrp-lote-evento-em-operacao.csv
```

As versões no `requirements.txt` são fixas para que as figuras saiam sempre iguais. No Linux ou no macOS, troque `.venv/Scripts` por `.venv/bin`.

## Dados

O arquivo `toledo.osm` é um extrato do OpenStreetMap. Os dados são © contribuidores do OpenStreetMap, sob a licença ODbL.
