Welcome to the che.js wiki! Here you can find documentation and code exammples for _che.js_.

_che.js_ is a Javascript implementation of the Compact Half-Ege data structure, a structure that aims for scalability and perforamnce on finding the adjacency between elements of the mesh. This data structure is split in four levels, each of them adding more info of the mesh on memory, that helps for faster computation of the relationship between elements of the mesh.

The main object of _che.js_ is the **Che** class, which holds references to each of the loaded levels, and orchestrates which methods of each level is called, based on which levels are loaded. You can still use the levels themselves if you feel the need, but the direct usage of the levels is not recommended nor guaranteed to work between minor and patch versions.

- [[Che: The orchestrator of che.js|Che:-The-orchestrator-class]]

Each of the levels also have a class, you can find more info about each level here
- [[CheL0: The level 0 of CHE|CheL0: The level 0 of CHE]]
- [[CheL1: The level 1 of CHE|CheL1: The level 1 of CHE]]
- [[CheL2: The level 2 of CHE|CheL2: The level 2 of CHE]]
- [[CheL3: The level 3 of CHE|CheL3: The level 3 of CHE]]

To help with your first impression, you can see a few code examples
- [[Code Examples|Code Examples]]



# More info
You can find more info about the data structure on the following links
- [CHE: A scalable topological data structure for triangular meshes](https://www.academia.edu/24087960/CHE_A_scalable_topological_data_structure_for_triangular_meshes)
- [ESTRUTURAS DE DADOS TOPOLÓGICAS ESCALONÁVEIS PARA VARIEDADES DE DIMENSÃO 2 E 3](https://www.maxwell.vrac.puc-rio.br/colecao.php?strSecao=resultado&nrSeq=8176@1) (chapter 4, in portuguese)

