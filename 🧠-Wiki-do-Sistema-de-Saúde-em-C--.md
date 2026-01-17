# 🏥 Sistema de Saúde em C++

## 📖 Sobre o Projeto
O **Sistema de Saúde em C++** é um projeto acadêmico desenvolvido para aplicar conceitos fundamentais de **estruturas de dados e algoritmos**, simulando um ecossistema de apoio à gestão hospitalar e busca de profissionais.

O sistema foca em eficiência, permitindo:
* **Mapeamento Urbano:** Cadastro de cidades e estradas.
* **Logística de Emergência:** Identificação do hospital mais próximo.
* **Gestão de Talentos:** Cadastro e busca otimizada de profissionais da saúde.
* **Geolocalização:** Consultas por proximidade geográfica.

---

## 🛠️ Tecnologias e Conceitos
* **Linguagem:** C++
* **Paradigma:** Programação Estruturada / Procedural
* **Estruturas de Dados:**
    * **Grafos:** Representados por Matriz de Adjacência para conexões entre cidades.
    * **Árvores Binárias de Busca (BST):** Para indexação rápida de profissionais.
* **Algoritmos:**
    * **Busca em Largura (BFS):** Para encontrar o caminho mais curto em grafos não ponderados.
    * **Geometria Analítica:** Cálculo de Distância Euclidiana.

---

## 🌆 Estrutura de Cidades (Grafos)
As cidades são tratadas como **vértices** e as estradas como **arestas direcionadas**. 

### Matriz de Adjacência
A conectividade é gerida por uma matriz quadrada onde:
* `grafo[i][j] = 1`: Existe estrada direta da cidade $i$ para a cidade $j$.
* `grafo[i][j] = -1`: Não há conexão direta.



### 🏥 Busca pelo Hospital Mais Próximo
O sistema utiliza o algoritmo **BFS (Breadth-First Search)** para localizar o hospital mais próximo partindo de uma cidade $X$.

**Vantagens do BFS neste cenário:**
1.  **Garantia de Minimalidade:** Encontra o hospital com o menor número de "saltos" (cidades) de distância.
2.  **Exploração em Níveis:** Analisa primeiro todas as cidades vizinhas antes de avançar para o próximo nível de profundidade.

---

## 👩‍⚕️ Gestão de Profissionais
Cada profissional é registrado com Nome, Especialidade, CRM e coordenadas cartesianas $(X, Y)$.

### 🌳 Árvores Binárias de Busca (BST)
Para evitar buscas sequenciais lentas (`O(n)`), o sistema utiliza **duas árvores simultâneas**:
1.  **BST por Nome:** Ordenada alfabeticamente para buscas rápidas de indivíduos.
2.  **BST por Especialidade:** Agrupa profissionais para facilitar filtros por área de atuação.

### 📍 Busca por Proximidade
Utilizando a fórmula da **Distância Euclidiana**, o sistema filtra profissionais que estejam dentro de um raio de 100 unidades:

$$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$

---

## 🧭 Fluxo do Sistema
1.  **Setup:** Cadastro inicial de cidades, hospitais e malha rodoviária.
2.  **Input:** Inserção de profissionais nas árvores de busca.
3.  **Operação:** O usuário interage via menu para realizar buscas de emergência ou consultas de especialistas.

---

## 🚀 Possíveis Melhorias Futuras
- [ ] **Persistência de Dados:** Salvar e carregar informações em arquivos `.txt` ou `.dat`.
- [ ] **Grafos Ponderados:** Implementar o Algoritmo de Dijkstra para considerar a distância real em km entre cidades.
- [ ] **Interface Gráfica:** Evoluir do terminal para uma interface usando bibliotecas como Qt ou SFML.
- [ ] **Balanceamento de Árvores:** Implementar Árvores AVL para garantir que a busca seja sempre $O(\log n)$.

---
> **Nota Didática:** Este projeto foi estruturado para demonstrar como a escolha da estrutura de dados correta (Grafos para mapas e Árvores para índices) impacta diretamente na performance de um software em tempo real.