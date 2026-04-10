 ## App em componentes: exatamente como projetos profissionais são construídos!
***
🧩 OBJETIVO 
 1. Sair disso:
`App.jsx (tudo junto)`


***

2.Para isso precisamos executar a seguinte ação no prompt de comando ou no bash!
`components/
├── SearchBar.jsx
├── TermoCard.jsx`* 

👉 Isso é arquitetura de frontend limpa


📁 1. Crie a estrutura

Dentro de src/, crie a pasta components partir do explorador lateral do vs. code
´components/´

E dentro dela:

`SearchBar.jsx
TermoCard.jsx`



🔎 2. Componente de busca

📄 SearchBar.jsx
`function SearchBar({ onSearch }) {
  return (
    <input
      type="text"
      placeholder="Buscar termo..."
      className="w-full max-w-md mx-auto block p-2 border rounded mb-6"
      onChange={(e) => onSearch(e.target.value)}
    />
  );
}

export default SearchBar;`


📋 3. Componente de card

📄 TermoCard.jsx

`function TermoCard({ nome, descricao }) {
  return (
    <div className="bg-white p-4 rounded shadow">
      <h2 className="font-bold text-lg">{nome}</h2>
      <p className="text-gray-600">{descricao}</p>
    </div>
  );
}

export default TermoCard;`

