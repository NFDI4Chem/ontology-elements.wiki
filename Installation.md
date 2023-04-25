### Local Development

```bash
git clone https://github.com/NFDI4Chem/ontology-elements.git
cd ontology-elements
git checkout development
npm install
npm run dev
```

### Build

```bash
npm run build
```

### Demo

```bash
git clone https://github.com/NFDI4Chem/ontology-elements.git
cd ontology-elements
# run a local server
# npm install --global http-server
# or npm install http-server
npm install
npm run build
http-server ./
```

Go to http://127.0.0.1:8080/wc and try the ontology driven rich web components
