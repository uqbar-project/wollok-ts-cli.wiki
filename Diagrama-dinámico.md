## Diagrama dinámico

El diagrama dinámico se construye a partir de usar la biblioteca [Cytoscape](https://js.cytoscape.org/#style/edge-arrow).

## Arquitectura

![ArquitecturaDiagramaDinamico](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/7ad0d4bc-34b7-400f-8076-1adf0654f7d6)

### Generador del diagrama

El generador principal es `diagram-generator.ts`, el método `getDataDiagram` revisa

- las definiciones que parten del REPL (keys)
- los objetos que se autoimportan (si es que el REPL parte de un archivo específico)
- eliminando los duplicados

y genera los nodos con sus edges. La estrategia para visualizar el grafo es [COSE](https://js.cytoscape.org/#layouts/cose) (Compound Spring Embedder), que tiene una muy buena performance (hemos testeado que para 100 nodos tarda menos de 250ms).

### Navegador

Cuando se inicia el REPL o bien cuando se dispara un comando, se envía el mensaje getDataDiagram() para emitir el evento `updateDiagram` con la información de los nodos y referencias a mostrar. La información viaja por socket (utilizando `socket.io`) hacia el puerto 3000. El navegador levanta la página `index.html` y está escuchando ese evento:

```ts
        socket.on("updateDiagram", (elements) => {
          reloadDiagram(elements);
        });
```

El método reloadDiagram es simple: elimina los nodos que dejaron de estar y eventualmente

- redibuja todo el layout de nuevo si la configuración `Pin Objects` está desactivada (por defecto): **esto tiene como ventaja que los nodos quedan siempre bien dibujados y no hay colisiones**, aunque eso cambia el lugar donde están los objetos.
- genera los nodos de los objetos nuevos, si la configuración `Pin Objects` está activada. Esto tiene como ventaja que cuando son muchos objetos (150), agregar un elemento solo lleva 8 ms, aunque es probable que los objetos colisionen y haya que moverlos manualmente.

