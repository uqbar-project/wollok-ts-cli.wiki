
## Dependencies

### Third-party components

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

### Fonts

We use `Inter` font inside the dynamic diagram page, but instead of using a CDN we have manually downloaded a WOFF which is a light version of the font. This font file is located in a special `font` folder:

![image](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/701011ec-9c8b-4eb0-9ad6-6ed0b14d908a)

This file is < 17 kb size, so it's not .gitignored, but we want to keep a minimum amount of typefaces (a.k.a. fonts) used. For now, just one is enough.

If you plan to change the typeface, keep in mind these resources:

- [5 steps to faster web fonts](https://iainbean.com/posts/2021/5-steps-to-faster-web-fonts/)
- [Google Font helper](https://gwfh.mranftl.com/fonts), allows you to convert a google font into a woff file (collecting only required fonts of a specific typeface, remember that bold/italic/regular is a font and Inter/Verdana/Noto/Ubuntu is the typeface name)

### Running everything locally

This strategy allows us to have all dependencies in local files inside the server: **you don't need Internet connection at all in order to run wollok-ts-cli and open a dynamic diagram**.

![Diagrama Dinámico - local](https://github.com/uqbar-project/wollok-ts-cli/assets/4549002/8bf37ad2-533d-4d66-9733-491e95b09d63)

All files in public are accessible via localhost:3000 web server.

## Interaction between REPL and Dynamic Diagram



