# ✅ Guida al Rendering in React

Il **rendering** in React è il processo con cui i componenti React generano elementi visivi da mostrare nel browser. React utilizza un *Virtual DOM* per ottimizzare il rendering, aggiornando solo le parti della pagina che cambiano.

## Quando avviene il rendering

- Quando un componente viene montato (es. al primo caricamento)
- Quando cambiano i **props** o lo **stato (state)**

React aggiorna solo ciò che è necessario, rendendo l'app efficiente.

---

## Esempi di rendering condizionale

### 🔹 Esempio con operatore ternario:

```jsx
<span>{isVisited ? <b>Visitata</b> : <b>Non visitata</b>}</span>
```

#### Spiegazione:

- Usa l'**operatore ternario**: `condizione ? espressione_true : espressione_false`
- Se `isVisited` è `true`, React renderizza:

  ```html
  <span><b>Visitata</b></span>
  ```

- Se `isVisited` è `false`, React renderizza:

  ```html
  <span><b>Non visitata</b></span>
  ```

---

### 🔸 Esempio con operatore AND:

```jsx
<span>{isVisited && <b>Non visitata</b>}</span>
```

#### Spiegazione:

- Usa l'**operatore AND (`&&`)**
- Se `isVisited` è `true`, React renderizza:

  ```html
  <span><b>Visitata</b></span>
  ```


> 🧠 **Nota bene:** l'operatore AND è un concetto leggermente controintuitivo: la frase *"Visitata"* viene mostrata **solo se `isVisited` è vero**, altrimenti non viene mostrato nulla.

---

## 🏁 Conclusione

React permette di controllare facilmente cosa viene renderizzato in base a condizioni. Gli operatori ternario (`? :`) e logico (`&&`) sono gli strumenti più comuni per il rendering condizionale.