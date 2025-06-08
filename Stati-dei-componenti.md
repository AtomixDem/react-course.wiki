# 🚦 Wiki: Stato dei Componenti in React

In React, lo stato (state) rappresenta i dati interni di un componente che possono cambiare nel tempo. Lo stato è uno dei concetti fondamentali per rendere un componente "reattivo".

---

## 🧠 Cos'è lo stato?

- Lo stato è un valore che un componente può leggere e modificare.
- Quando cambia, React ricalcola (renderizza di nuovo) il componente.
- Ogni componente può avere uno o più stati locali.

---

## 🔧 Come si usa lo stato con useState

React offre un hook chiamato useState per utilizzare lo stato nei componenti a funzione.

```jsx
import { useState } from 'react';

function Contatore() {
  const [conteggio, setConteggio] = useState(0);
  return (
    <button onClick={() => setConteggio(conteggio + 1)}>
      Hai cliccato {conteggio} volte
    </button>
  );
}
```

### Spiegazione:

- `useState(0)` inizializza lo stato a `0`.
- `conteggio` è il valore corrente dello stato.
- `setConteggio` è la funzione per aggiornarlo.
- Ogni volta che clicchi il bottone, `setConteggio` cambia lo stato e React ricalcola il componente.

---

## 🧩 Stato complesso: oggetti e array

```jsx
const [persona, setPersona] = useState({ nome: "Mario", eta: 18 });

// Per aggiornare solo un campo:
setPersona(prev => ({ ...prev, eta: 19 }));
```

> ⚠️ Quando usi oggetti o array nello stato, usa sempre lo spread operator (...) per preservare i dati esistenti.

---

## 🎛️ Stati multipli o stato unico?

### Stato separato:

```jsx
const [nome, setNome] = useState("");
const [cognome, setCognome] = useState("");
```

### Stato unico:

```jsx
const [form, setForm] = useState({ nome: "", cognome: "" });
```

> ✅ Usa lo stato separato se i valori non sono logicamente collegati. Usa uno stato unico se fanno parte di una stessa "entità".

---

## 🛠️ Quando usare la funzione per aggiornare lo stato

Se devi aggiornare lo stato in base al valore precedente, usa una funzione:

```jsx
setConteggio(prev => prev + 1);
```

Questo evita errori quando gli aggiornamenti sono asincroni.

---

## 📌 Regole d'uso di useState

- Deve essere chiamato solo all'inizio di un componente funzione o dentro un custom hook.
- Non puoi usarlo in `if`, cicli o funzioni annidate.

---

## 📜 Esempio: Todo List

```jsx
function ListaTodo() {
  const [todos, setTodos] = useState([
    { id: 1, testo: "Comprare pane", fatto: false },
    { id: 2, testo: "Studiare React", fatto: true }
  ]);

  const toggleTodo = id => {
    setTodos(prev =>
      prev.map(todo =>
        todo.id === id ? { ...todo, fatto: !todo.fatto } : todo
      )
    );
  };

  return (
    <ul>
      {todos.map(todo => (
        <li
          key={todo.id}
          onClick={() => toggleTodo(todo.id)}
          style={{ textDecoration: todo.fatto ? 'line-through' : 'none' }}
        >
          {todo.testo}
        </li>
      ))}
    </ul>
  );
}
```

---

## 🏁 Conclusione

Lo stato è fondamentale per rendere dinamici i componenti in React. Con `useState` puoi:

- Memorizzare dati
- Rispondere a eventi
- Creare interfacce interattive

Capire bene lo stato ti permette di creare componenti moderni, modulari ed efficienti.