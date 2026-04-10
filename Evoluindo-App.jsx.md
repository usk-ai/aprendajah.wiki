# 💡 O que  acabamos de criar

Com isso você já tem:

> * 1. 🔎 Busca funcionando
> * 1. 📋 Lista dinâmica
> * 1. 🧱 Estrutura de produto real
> * 1. 🎯 Primeiro módulo do seu app



 ```import { useState } from 'react';

const termosIniciais = [
  { nome: 'API', descricao: 'Comunicação entre sistemas' },
  { nome: 'Deploy', descricao: 'Publicar aplicação em produção' },
  { nome: 'Frontend', descricao: 'Parte visual da aplicação' },
  { nome: 'Backend', descricao: 'Lógica e processamento do sistema' },
];

function App() {
  const [busca, setBusca] = useState('');

  const termosFiltrados = termosIniciais.filter((termo) =>
    termo.nome.toLowerCase().includes(busca.toLowerCase())
  );

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <h1 className="text-3xl font-bold text-center mb-6">
        📖 Dicionário Tech
      </h1>

      <input
        type="text"
        placeholder="Buscar termo..."
        className="w-full max-w-md mx-auto block p-2 border rounded mb-6"
        onChange={(e) => setBusca(e.target.value)}
      />

      <div className="grid gap-4 max-w-2xl mx-auto">
        {termosFiltrados.map((termo, index) => (
          <div
            key={index}
            className="bg-white p-4 rounded shadow"
          >
            <h2 className="font-bold text-lg">{termo.nome}</h2>
            <p className="text-gray-600">{termo.descricao}</p>
          </div>
        ))}
      </div>
    </div>
  );
}

export default App;``# # # # `