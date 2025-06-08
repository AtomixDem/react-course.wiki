# 🎯 Guida alla Gestione degli Eventi in React

In React, la gestione degli eventi è simile a quella del DOM classico, ma con **sintassi JSX** e alcune ottimizzazioni.

---

## 🧠 Differenze rispetto al DOM tradizionale

| JavaScript (DOM)          | React (JSX)                     |
|---------------------------|---------------------------------|
| `element.onclick = ...`   | `onClick={...}`                 |
| Usa stringhe o funzioni   | Solo funzioni (`function` o `()=>{}`) |
| Case insensitive          | **CamelCase obbligatorio**      |

---

## 🖱️ Eventi comuni

- `onClick` → al click  
- `onChange` → cambiamenti input/testo  
- `onSubmit` → invio form  
- `onMouseEnter` / `onMouseLeave`  
- `onKeyDown`, `onKeyUp`, `onKeyPress`

---

## ✅ Esempio base: onClick

```jsx
function Bottone() {
  function saluta() {
    alert("Ciao!");
  }

  return <button onClick={saluta}>Cliccami</button>;
}
```

---

## 🔁 Passare parametri all’handler

```jsx
function BottoneConNome({ nome }) {
  const saluta = (nome) => {
    alert(`Ciao, ${nome}`);
  };

  return (
    <button onClick={() => saluta(nome)}>
      Saluta {nome}
    </button>
  );
}
```
> 🧠 Quando devi passare argomenti, usa una funzione anonima `() => ...`

---

## ✏️ Gestione degli input

```jsx
function CampoTesto() {
  const [testo, setTesto] = useState("");

  const gestisciCambiamento = (e) => {
    setTesto(e.target.value);
  };

  return (
    <input
      type="text"
      value={testo}
      onChange={gestisciCambiamento}
    />
  );
}
```
> 📌 Il valore dell’input è legato allo stato, quindi viene aggiornato ad ogni evento `onChange`.

--- 

## 📨 Esempio con onSubmit

```jsx
function FormContatto() {
  const gestisciInvio = (e) => {
    e.preventDefault(); // evita il refresh della pagina
    alert("Modulo inviato!");
  };

  return (
    <form onSubmit={gestisciInvio}>
      <input type="text" placeholder="Nome" />
      <button type="submit">Invia</button>
    </form>
  );
}
```

--- 

## 🛑 preventDefault() e stopPropagation()

- `e.preventDefault()` → evita il comportamento di default (es. invio form)
- `e.stopPropagation()` → blocca il bubbling dell’evento (non "sale" ai genitori)

---

## 🏁 Conclusione

React semplifica la gestione degli eventi grazie alla sintassi JSX:

- ✅ Scrittura più leggibile
- ✅ Funzioni collegate in modo chiaro
- ✅ Stato sincronizzato con gli input
- ✅ Supporto per eventi complessi e annidati

> 🧪 Suggerimento: per eventi multipli o dinamici, separa sempre la logica in funzioni dedicate.