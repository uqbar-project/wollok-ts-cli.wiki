
## Dependencies

Dynamic diagram uses

- [cytoscape](https://js.cytoscape.org/),
- and [socket.io](https://github.com/socketio/socket.io)

but in order to work offline, preinstall script downloads it inside this folder

```
- public
  - diagram
    - lib
```

So, if you do a `npm install` or `npm i` this process will occur automatically. For further explanation or if you need to upgrade the current version of these libraries, please see [download-libs.sh](https://github.com/uqbar-project/wollok-ts-cli/blob/master/scripts/download-libs.sh).

![Diagrama Dinámico - dependencias drawio](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/7caf8a17-51e2-44b2-8146-0befe30b1403)

This strategy allows us to have all dependencies in local files inside the server: **you don't need Internet connection at all in order to run wollok-ts-cli and open a dynamic diagram**.


