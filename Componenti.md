# 🧩 Guida ai Componenti in React

I **componenti** sono i blocchi fondamentali di un'applicazione React. Ogni componente rappresenta una **parte riutilizzabile dell'interfaccia utente**: un bottone, una card, una navbar, ecc.

---

## 🔹 Tipi di Componenti

### 📦 Componenti Funzionali

Sono funzioni JavaScript che restituiscono JSX.

```jsx
function Saluto() {
  return <h1>Ciao, React!</h1>;
}
```

Oppure con arrow function:

```jsx
const Saluto = () => <h1>Ciao, React!</h1>;
```

> ✅ Questi sono oggi i più usati, soprattutto insieme agli *hooks*.

---

### 🧱 Componenti Classici (a classi)

Meno usati, ma ancora supportati.

```jsx
import React from 'react';

class Saluto extends React.Component {
  render() {
    return <h1>Ciao, React!</h1>;
  }
}
```

---

## 📥 Props – Proprietà dei Componenti

Le **props** (proprietà) permettono di passare dati ai componenti.

```jsx
function Saluto(props) {
  return <h1>Ciao, {props.nome}!</h1>;
}
```

Uso:

```jsx
<Saluto nome="Simone" />
```

---

## 🔁 Stato Locale con `useState`

I componenti funzionali possono gestire uno **stato locale** grazie agli *hooks*.

```jsx
import { useState } from 'react';

function Contatore() {
  const [conteggio, setConteggio] = useState(0);

  return (
    <div>
      <p>Valore: {conteggio}</p>
      <button onClick={() => setConteggio(conteggio + 1)}>Incrementa</button>
    </div>
  );
}
```

---

## 🔄 Componenti Annidati

Un componente può includerne altri:

```jsx
function App() {
  return (
    <div>
      <Titolo />
      <Paragrafo />
    </div>
  );
}
```

---

## 📚 Convenzioni

- I nomi dei componenti iniziano con **lettera maiuscola**
- Ogni componente React restituisce **un solo elemento JSX** (ma può contenerne molti dentro un `<div>` o un `<>` fragment)
- I componenti sono riutilizzabili ovunque

---

## 🧠 Conclusione

I componenti sono la base della progettazione in React. Capirli bene è essenziale per creare app scalabili, leggibili e modulari. Imparare a dividerli in piccole unità logiche e a farli comunicare tramite **props** e **stato** è il primo passo verso un'app React solida. 🚀