# App fica limpo e profissional:

## Execute a proxima etapa para construir os componentes e atribuir a interface do usuário.


***
`import { useState } from 'react';
import SearchBar from './components/SearchBar';
import TermoCard from './components/TermoCard';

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

      <SearchBar onSearch={setBusca} />

      <div className="grid gap-4 max-w-2xl mx-auto">
        {termosFiltrados.map((termo, index) => (
          <TermoCard
            key={index}
            nome={termo.nome}
            descricao={termo.descricao}
          />
        ))}
      </div>
    </div>
  );
}

export default App;`



#### 🔥 O que você acabou de fazer (nível profissional)
✔️ Separação de responsabilidades
✔️ Código reutilizável
✔️ Estrutura escalável
✔️ Base pronta pra crescer

👉 Isso é exatamente como sistemas reais começam.