# ✅ Guida al Rendering Condizionale e di Liste in React

Il **rendering** in React è il processo con cui i componenti React generano elementi visivi da mostrare nel browser. React utilizza un *Virtual DOM* per ottimizzare il rendering, aggiornando solo le parti della pagina che cambiano.

---

## 🕒 Quando avviene il rendering

- Quando un componente viene **montato** (es. al primo caricamento)
- Quando cambiano i **props** o lo **stato (state)**

React aggiorna solo ciò che è necessario, rendendo l'app **efficiente**.

---

## 🔀 Rendering Condizionale

React permette di mostrare contenuti diversi in base a condizioni logiche.

### 🔹 Esempio con operatore ternario:

```jsx
<span>{isVisited ? <b>Visitata</b> : <b>Non visitata</b>}</span>
```

#### 📌 Spiegazione

- Usa l'**operatore ternario**: `condizione ? espressione_true : espressione_false`
- Se `isVisited` è `true`:
  ```html
  <span><b>Visitata</b></span>
  ```
- Se `isVisited` è `false`:
  ```html
  <span><b>Non visitata</b></span>
  ```

---

### 🔸 Esempio con operatore AND:

```jsx
<span>{isVisited && <b>Visitata</b>}</span>
```

#### 📌 Spiegazione

- Usa l'**operatore logico AND (`&&`)**
- Se `isVisited` è `true`, mostra `<b>Visitata</b>`
- Se `isVisited` è `false`, non mostra nulla

> 🧠 **Nota:** il contenuto dopo `&&` viene mostrato **solo se la condizione è vera**.

---

## 📋 Rendering di Liste

Spesso si ha bisogno di generare un elenco a partire da un array.

### ✏️ Esempio base con `.map()`

```jsx
const nomi = ['Luca', 'Marco', 'Giulia'];

function ListaNomi() {
  return (
    <ul>
      {nomi.map((nome) => (
        <li key={nome}>{nome}</li>
      ))}
    </ul>
  );
}
```

---

## 🔑 La prop `key`

React richiede che ogni elemento in una lista abbia una prop chiamata `key`, utile per ottimizzare il rendering.

```jsx
const utenti = [
  { id: 1, nome: 'Luca' },
  { id: 2, nome: 'Marco' },
];

<ul>
  {utenti.map((utente) => (
    <li key={utente.id}>{utente.nome}</li>
  ))}
</ul>
```

---

## 🧱 Liste + Componenti

```jsx
function Utente({ nome }) {
  return <li>{nome}</li>;
}

function ListaUtenti() {
  const utenti = ['Anna', 'Paolo', 'Marta'];
  return (
    <ul>
      {utenti.map((nome) => (
        <Utente key={nome} nome={nome} />
      ))}
    </ul>
  );
}
```

---

## 🔍 Filtrare una Lista

Puoi usare `.filter()` per **mostrare solo alcuni elementi**.

```jsx
const nomi = ['Luca', 'Marco', 'Giulia', 'Matteo'];

function ListaFiltrata() {
  return (
    <ul>
      {nomi
        .filter((nome) => nome.startsWith('M'))
        .map((nome) => (
          <li key={nome}>{nome}</li>
        ))}
    </ul>
  );
}
```

> ✅ Verranno mostrati solo "Marco" e "Matteo"

---

## 🔄 Rendering Condizionale + Liste

Ecco un esempio che unisce entrambi:

```jsx
const utenti = [
  { id: 1, nome: 'Luca', online: true },
  { id: 2, nome: 'Marco', online: false },
  { id: 3, nome: 'Giulia', online: true },
];

function ListaOnline() {
  return (
    <ul>
      {utenti
        .filter((u) => u.online)
        .map((u) => (
          <li key={u.id}>
            {u.nome} {u.online && <span>🟢</span>}
          </li>
        ))}
    </ul>
  );
}
```

> ✅ Verranno mostrati solo "Luca🟢" e "Giulia🟢"

---

## 🏁 Conclusione

React offre strumenti semplici e potenti per gestire il rendering:

- ✅ Usa l'**operatore ternario (`? :`)** per scegliere tra due elementi
- ✅ Usa l'**operatore AND (`&&`)** per mostrare un elemento solo se una condizione è vera
- ✅ Usa **`.map()`** per creare liste
- ✅ Combina `.filter()` + `.map()` per liste condizionali

🎯 Il rendering in React è **dichiarativo, chiaro e reattivo** ai dati.