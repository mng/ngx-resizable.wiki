Welcome to the ngx-resizable wiki!

Contributions are welcome, so here are some notes on how the code is structured:
## Versioning
For greater clarity, major versions `>1.7.1` correspond to the Angular version used i.e. `1.7.2 ==> 7.0.0`

## Publishing library to NPM:
1. Build the library
```
ng build ngx-resizable
```

2. Login to NPM
```
user: yourusername`
password: yourPassword`
email: your@login`
```
3. Publish on NPM - N.B. from library root
```
cd projects/ngx-resizable/
npm publish --access public
```


## Publishing demo to GitHub Pages
1. Build ngx-resizable-demo to /docs
```
ng build --prod --base-href https://3dgenomes.github.io/ngx-resizable/ --output-path docs
```


