# Backtracking
Este algoritmo consiste en probar distintas sequencias de decisiones hasta encontrar una que satisfaga las condiciones que se estén buscando. Con este algoritmo recursivo, se van probando y eliminando posibilidades hasta encontrar la solución o soluciones.

Pseudocódigo:
`void findSolutions(n, other params) :
    if (found a solution) :
        solutionsFound = solutionsFound + 1;
        displaySolution();
        if (solutionsFound >= solutionTarget) : 
            System.exit(0);
        return

    for (val = first to last) :
        if (isValid(val, n)) :
            applyValue(val, n);
            findSolutions(n+1, other params);
            removeValue(val, n);`

# Pathfinding A*
Este algoritmo consiste en, por medio de mediciones para la ruta más corta, encontrar la mejor solución o una muy cercana. Con el uso del valor heurístico, se estima cuáles nodos son los más probables a encontrar la solución más óptima y con base a este heurístico y el costo real del camino recorrido. 
# Algoritmo genético

