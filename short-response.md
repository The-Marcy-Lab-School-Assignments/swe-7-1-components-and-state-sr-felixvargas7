# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

A React component is a function that returns JSX. Different parts of a webpage can be made in components, such as a navigation bar, buttons, a product card. This allows for reusability as well as **component composition**, where we can use smaller components in combination to create more complex and larger components.

The main differentiations from JSX and plain HTML is that any HTML attributes that share names with a JavaScript keyword has an alternate name in React:

- Class (`class`) names that are reserved are not used, we use `className`
- For (`for`) attribute for `<label>` elements is reserved for JavaScript, therefore we use `htmlFor`

```html
<label for="username">Username</label>
<input class="input-field" id="username" type="text" />
```

````jsx
<label htmlFor="username">Username</label>
<input className="input-field" id="username" type="text">```
````

Above is a comparison of HTML and the JSX equivalent code.

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

A browser cannot run a `.jsx` file directly, as browsers only understand plain JavaScript. These files that have `.jsx` in it (such as `main.jsx` and `App.jsx`), can be transformed in a process called **compilation**, which is the process of translating code from one language (typically easier for humans to read) to another format (easier for computers to execute). In essence it can be seen as translating Spanish to English for example.

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**
`useState`, a react hook (functions performing specific jobs) used for managing state within a React component, returns an array with a **state value** and a **setter function**, which triggers a component to re-render with a new state value. When we run `useState`, we are including a start value within it's parenthesis `useState(// starting value here)`.

The setter function will be called on for example a counter button that a user clicks. It will start at 0 based on the starting value, and on click the `useState` will update the state value, to add 1 to the counter. The result will be that each click the user makes will increment the counter state value.

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**
When we "lift state up" we are defining state in our `App` component, and then passing down the values down to its child components in the form of props. This "lifting state up" is necessary when a certain component, for example a form, needs to change what another component shows, in this case a list. The state cannot live in either of these components, and has to live in their closer common parent, which for us would be `App`.

Below is an example of lifting state up, with `App` holding the state, a helper function `addTodo` that invokes the setTodos, which re-renders App, and returning the `addTodo` as a prop to `AddToDoForm`. Finally we have a component `AddToDoForm`, which then invokes `addTodo` in the submit handler, causing the `App` component to re-render.

```jsx
function App() {
  const [todos, setTodos] = useState([
    { id: 1, title: "Task 1: Clean Desk" },
    { id: 2, title: "Task 2: Mop Floor" },
    { id: 3, title: "Task 3: Replace air filters" },
  ]);

  const addTodo = (title) => {
    const newTodo = { id: todos.length + 1, title };
    setTodos([...todos, newTodo]);
  };

  return (
    <main>
      <h1>My Todos</h1>
      <AddTodoForm addTodo={addTodo} />
      <ul id="todo-list">
        {todos.map((todo) => (
          <TodoItem key={todo.id} title={todo.title} />
        ))}
      </ul>
    </main>
  );
}

const AddTodoForm = ({ addTodo }) => {
  const handleSubmit = (e) => {
    e.preventDefault();

    const form = e.target;
    const title = form.elements.title.value;

    addTodo(title);
  };

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="title-input">Todo:</label>
      <input type="text" name="title" id="title-input" />
      <button>Add</button>
    </form>
  );
};
```

---

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    items.push("cherries");
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

One issue with the code above is that the `addItem` helper for `setItems` directly mutates the state of the existing array, and in React, state should never be mutated directly. The next issue with this code is that `setItems` within `addItem` references the same array that React already has, meaning that because the `push` method mutates the original array, and React does a shallow comparison to find nothing changed, so it ends up skipping the re-render and as a result the UI never updates.

Below is a fix to the code:

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    setItems([...items, "cherries"]); // new array created, and a new reference as a result that React detects
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

---
