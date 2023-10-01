## Diagrama dinámico

El diagrama dinámico se construye a partir de usar la biblioteca [Cytoscape](https://js.cytoscape.org/#style/edge-arrow).

## Arquitectura

![ArquitecturaDiagramaDinamico](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/7ad0d4bc-34b7-400f-8076-1adf0654f7d6)

El generador principal es `diagram-generator.ts`, el método `getDataDiagram` revisa

- las definiciones que parten del REPL (keys)
- los objetos que se autoimportan (si es que el REPL parte de un archivo específico)
- eliminando los duplicados

y genera los nodos con sus edges. La estrategia para visualizar el grafo es [COSE](https://js.cytoscape.org/#layouts/cose) (Compound Spring Embedder), que tiene una muy buena performance (hemos testeado que para 100 nodos tarda menos de 250ms).



