# 🧠 Guida Completa a React per Principianti (Propedeutica a Next.js)

---

## 📌 Cos'è React?

**React** è una libreria JavaScript per la costruzione di interfacce utente. Creata da Meta (Facebook), permette di sviluppare applicazioni web dinamiche e reattive usando componenti riutilizzabili. A differenza dell'approccio tradizionale in cui l'intera pagina viene ricaricata dopo ogni interazione, React utilizza un meccanismo chiamato **Virtual DOM**, che aggiorna solo le parti modificate della pagina, rendendo l'esperienza utente più fluida e veloce. React si basa su concetti moderni come i componenti, gli hook e il routing client-side, rendendolo ideale sia per piccoli progetti che per applicazioni complesse. Inoltre, è la base su cui poggia Next.js, un framework React avanzato.

---

## 🧱 1. Componenti: I mattoni delle app React

Un **componente** in React è una funzione (o classe, ma oggi si usano le funzioni) che restituisce JSX, ovvero una rappresentazione visuale della UI. Ogni elemento visivo di una pagina, come un bottone, una card o una navbar, può essere rappresentato come un componente. I componenti rendono il codice modulare, leggibile e riutilizzabile. Esistono due tipi principali: **funzionali** e **a classe** (ormai deprecati). Usando i componenti, puoi dividere l'interfaccia in sezioni indipendenti, ciascuna con la propria logica e visualizzazione.

### Esempio:

```jsx
function Bottone() {
  return <button>Cliccami!</button>;
}
```

---

## ✨ 2. JSX: HTML dentro JavaScript

**JSX (JavaScript XML)** è una sintassi usata da React per descrivere l'interfaccia utente. Anche se sembra HTML, è in realtà JavaScript. JSX permette di scrivere il markup direttamente dentro il codice JavaScript, migliorando la leggibilità e mantenendo la logica e la UI vicine tra loro. React compila JSX in chiamate a `React.createElement`, che generano oggetti JavaScript da renderizzare nel DOM. JSX consente anche di usare espressioni JavaScript racchiuse tra `{}`, come variabili, funzioni e condizioni.

### Regole:

* Deve avere un solo nodo padre (usa `<div>` o `<>` per il wrapping)
* `class` diventa `className`
* Gli eventi e attributi usano camelCase: `onClick`, `maxLength`

### Esempio:

```jsx
const nome = "Simone";
return <h1>Ciao, {nome}!</h1>;
```

---

## 📦 3. Props: Parametri personalizzabili

Le **props** (proprietà) sono il modo in cui un componente genitore può passare dati a un componente figlio. Sono simili ai parametri di una funzione: permettono di rendere un componente dinamico e riutilizzabile con contenuti diversi. Le props sono immutabili: il componente figlio le riceve, ma non le può modificare.

### Esempio:

```jsx
function Saluto({ nome }) {
  return <p>Ciao {nome}!</p>;
}

<Saluto nome="Simone" />
```

Usando le props possiamo costruire componenti flessibili e generici, come un bottone che cambia etichetta o un componente `Card` che mostra diversi contenuti.

---

## 🔄 4. useState: Gestione dello stato

`useState` è un **hook** che permette a un componente di avere uno stato interno, ovvero di salvare e modificare dati nel tempo. Tipici usi includono contatori, checkbox, input di testo. Ogni chiamata a `useState` restituisce un array con due valori: il valore attuale e una funzione per aggiornarlo.

### Esempio:

```jsx
import { useState } from 'react';

function Contatore() {
  const [conteggio, setConteggio] = useState(0);

  return (
    <div>
      <p>Cliccato {conteggio} volte</p>
      <button onClick={() => setConteggio(conteggio + 1)}>Aumenta</button>
    </div>
  );
}
```

Quando chiami `setConteggio`, React ri-renderizza il componente con il nuovo valore. Puoi usare più `useState` nello stesso componente.

---

## ⚡ 5. useEffect: Effetti collaterali

`useEffect` è un altro hook fondamentale che permette di eseguire codice **dopo il rendering** del componente. Serve per effetti collaterali: chiamate API, timer, listener di eventi, aggiornamenti del DOM. Accetta due argomenti: una funzione e un array di dipendenze.

### Sintassi:

```jsx
useEffect(() => {
  // codice
}, [dipendenze]);
```

### Differenze tra le varianti:

* `useEffect(() => {})`: esegue **dopo ogni render** (pericoloso se non controllato)
* `useEffect(() => {}, [])`: esegue **solo una volta**, al montaggio del componente
* `useEffect(() => {}, [x])`: esegue ogni volta che `x` cambia

### Esempi:

```jsx
// solo una volta
useEffect(() => {
  console.log("Montaggio iniziale");
}, []);

// ogni volta che cambia "nome"
useEffect(() => {
  console.log("Nome aggiornato");
}, [nome]);
```

Evita di lasciare `useEffect` senza array di dipendenze, a meno che tu non voglia davvero farlo girare ad ogni render.

---

## 🌐 6. Chiamate HTTP in React

React non ha un sistema integrato per fare chiamate HTTP, ma puoi usare librerie JavaScript come `fetch` (inclusa nel browser) o `axios` per comunicare con API esterne. Le chiamate HTTP si eseguono di solito dentro `useEffect`, per evitare che vengano effettuate ad ogni render.

### Esempio con `fetch`:

```jsx
import { useEffect, useState } from 'react';

function Utenti() {
  const [utenti, setUtenti] = useState([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(res => res.json())
      .then(data => setUtenti(data));
  }, []); // eseguito solo una volta

  return (
    <ul>
      {utenti.map(u => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

### Esempio con `axios`:

```bash
npm install axios
```

```jsx
import axios from 'axios';

useEffect(() => {
  axios.get('https://jsonplaceholder.typicode.com/users')
    .then(res => setUtenti(res.data));
}, []);
```

Le chiamate HTTP ti permettono di ottenere o inviare dati da e verso un server, indispensabili per creare applicazioni dinamiche basate su dati esterni.

---

## 🛠️ 7. App.jsx: Il cuore della tua app

Il file `App.jsx` è il **componente principale** dell'applicazione. Viene montato dal file `main.jsx` e racchiude tutti gli altri componenti. Pensa ad `App.jsx` come alla radice logica della tua interfaccia: può contenere la barra di navigazione, il router, il layout globale e altre configurazioni comuni a tutte le pagine.

### Struttura tipica:

```jsx
function App() {
  return (
    <div>
      <Navbar />
      <MainContent />
      <Footer />
    </div>
  );
}
```

In `main.jsx`, questo componente viene renderizzato dentro l'elemento `#root` del file HTML:

```jsx
ReactDOM.createRoot(document.getElementById('root')).render(<App />);
```

---

## 🌐 8. Come installare Tailwind CSS in React

Tailwind CSS è un framework utility-first che permette di stilizzare i componenti direttamente nel markup. Invece di scrivere classi CSS tradizionali, usi classi predefinite come `bg-blue-500`, `text-center`, `p-4` ecc. Vediamo come integrarlo in un progetto React creato con Vite.

### Passaggi:

1. **Crea il progetto React con Vite**:

```bash
npm create vite@latest nome-progetto -- --template react
cd nome-progetto
npm install
```

2. **Installa Tailwind CSS e le dipendenze**:

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

3. **Configura `tailwind.config.js`**:

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

4. **Aggiungi le direttive Tailwind nel file `src/index.css`**:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

5. **Importa `index.css` in `main.jsx`**:

```jsx
import './index.css';
```

Ora puoi usare le classi di Tailwind nei tuoi componenti JSX:

```jsx
<h1 className="text-3xl font-bold text-center text-blue-600">Ciao React!</h1>
```