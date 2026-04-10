🧠 A REGRA SIMPLES

👉 Use chaves {} quando for importar algo nomeado
👉 Não use chaves quando for export default

📦 1. SEM CHAVES → export default

Exemplo:

📄 SearchBar.jsx
***

***
``function SearchBar() {
  return <input />;
}

export default SearchBar;``

📄 Importação:
 ``import SearchBar from './components/SearchBar';``
👉 Aqui NÃO usa {}

📦 2. COM CHAVES → export nomeado
📄 termos.js

``export const termos = [
  { nome: 'API', descricao: '...' }
];``



📄 Importação:

``import { termos } from './data/termos';``

👉 Aqui USA {}


🔍 POR QUE ISSO EXISTE?
Porque são dois tipos diferentes de exportação:
<code>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Tipo | Como exporta | Como importa
-- | -- | --
Default | export default | sem {}
Nomeado | export const X | com {}

</body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body>
Tipo | Como exporta | Como importa
-- | -- | --
Default | export default | sem {}
Nomeado | export const X | com {}

</body></html><!--EndFragment-->
</body>
</html>  </code>