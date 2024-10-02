# React

Declarative frontend framework: UI is a function of state

- Describe the UI as a component tree
- Declare component state
- Reactively[^1] re-render the UI
- Reactively execute side effects

[^1]: reactively: in response to state changes

## JSX

_jsx_ is a syntactical extension of javascript for representing react elements.
- _elements_ are placed in angle brackets
- _expressions_ are embedded with curly brackets

```jsx
const user = {id: 1, name: 'John'};
let element;

element = <span data-user={user.id}>Hello {user.name}</span>
// is equivalent to
element = React.createElement(
            "span", {'data-user': user.id}, `Hello ${user.name}`)
```

## Components

Components are functions that return jsx.

```jsx
function Greeting(props) {
  return <div>Hi {props.name}!</div>;
}
```

Components can be represented in jsx as elements:

```jsx
const myGreeting = <Greeting name="John" />
```

Components automatically receive props.children:

```jsx
function Box(props) {
  return <div style={{ border: '1px solid black' }}>{props.children}</div>;
}

const imageBox = <Box>Image: <img src='image1.jpg' /></Box>;
```

## Hooks

Hooks are functions that set or access reactive state. They can only be called at the top level of component functions.

### [useState](https://react.dev/reference/react/useState)

Declare a reactive variable and update it through a setter

```jsx
function FooComponent() {
	const [foo, setFoo] = useState('bar');
	
	return (<>
	    <input value={foo} 
	           onChange={e => setFoo(e.target.value)} />
	    <div>The value is {foo}</div>
	</>)
}
```

### [useReducer](https://react.dev/reference/react/useReducer)

Declare a reactive variable and update it through a custom command handler (i.e. a reducer)

```jsx
function fooReducer(foo, command) {
  switch(command) {
    case 'increment': return foo + 1;
    case 'decrement': return foo - 1;
  }
}

function FooComponent() {
  const [foo, updateFoo] = useReducer(fooReducer, 0);

  return (<>
    <button onClick={() => updateFoo('decrement')}>-</button>
    <span>{foo}</span>
    <button onClick={() => updateFoo('increment')}>+</button>
  </>)
}
```

### [useContext](https://react.dev/reference/react/useContext)

Subscribe to a reactive variable published by an ancestor context provider

```jsx
const FooContext = createContext('bar');

function FooComponent() {
  return (
    <FooContext.Provider value='baz'>
      <div>The value is {useContext(FooContext)}</div>
    </FooContext.Provider>
  )
} 
```

### [useRef](https://react.dev/reference/react/useRef)

Declare a non-reactive variable that does not trigger re-render when mutated.

```jsx
function FooComponent() {
  const hoverTarget = useRef(null);

  const onEnter =  e => hoverTarget.current = e.target.innerText;
  const onLeave = () => hoverTarget.current = null;

  return (<>
    {['foo', 'bar', 'baz'].map(s => 
      <div onMouseEnter={onEnter} onMouseLeave={onLeave}>{s}</div>
	)}
  </>)
}
```

Use cases include: timeout IDs, state related to external systems,

### [useEffect](https://react.dev/reference/react/useEffect)

Sync component with an external system reactively

```jsx
const getFooFromApi = () => {return 'foo'};
const postFooToApi = (foo) => {return};

function FooComponent() {
  const [foo, setFoo] = useState('bar');

  // Empty dependencies: Run on initial render
  useEffect(() => { setFoo(getFooFromApi()) }, [])
  // Non-empty dependencies: Run when dependencies change
  useEffect(() => { postFooToApi(foo) }, [foo])
}
```

If necessary, an effect can return a cleanup function which will be called when the component unmounts.

```js
function ChatRoomComponent({ roomId }) {
  // When roomId changes, connect to the room
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();

    // When component unmounts, disconnect from the room
    return () => {
      connection.disconnect()
    };
  }, [roomId]);
}
```

#### useEffectEvent (in react@experimental)

Effects are expected to exhaustively declare all their dependencies, which means they will be triggered whenever a dependency changes.
useEffectEvent can be used to wrap effect logic that consumes reactive dependencies but should not be triggered when they change.

```js
function ChatRoomComponent({ roomId, theme }) {
  // theme is reactive, but should not trigger a chatroom reconnect
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme);
  });  

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on('connected', () => {
      onConnected();
    });
    connection.connect();

    // When component unmounts, disconnect from the room
    return () => {
      connection.disconnect()
    };
  }, [roomId]);
}
```

### Performance Hooks

#### [useMemo](https://react.dev/reference/react/useMemo)

Memoize (cache) a variable between re-renders. Clear the memoized value reactively.

```jsx
const calculateSum = nums => nums.reduce([acc,cur] => acc + cur, 0);

function FooComponent({numbers, ...rest}) {
  // Memoize calculated sum between re-renders, until numbers changes
  const sum = useMemo(() => calculateSum(numbers), [numbers])
}
```

#### [useCallback](https://react.dev/reference/react/useCallback)

Memoize (cache) a function definition between re-renders. Clear the memoized function reactively.

```jsx
function FooComponent({itemId, ...rest}) {
  // Memoize updateItem between re-renders, until itemId changes
  const updateItem = useCallback(
    data => fetch(`/items/${itemId}`, {
      method: 'POST', 
      body: JSON.stringify(data)}, 
    [itemId]);
}
```

## Memo

Memoize a component between re-renders of its parent. Clear memoized output when props change.

```jsx
function Profile() {
  const [profile, setProfile] = useState({
    name: 'Taylor', 
    updatedAt: new Date()
  });
  return <Greeting name={profile.name} />;
}

const Greeting = memo(function(props) {
  return <span>Hello, {props.name}!</span>
});
```

## Suspense

The `<Suspense>` component delays rendering of child components until data sources have been loaded. Suspense enabled data sources include:
- Reading the value of a Promise with [`use`](https://react.dev/reference/react/use)
- Lazy-loading component code with [`lazy`](https://react.dev/reference/react/lazy)
- Data fetching with frameworks like:
	- [React Query](https://tanstack.com/query/latest) for fetching from REST APIs
	- [Relay](https://relay.dev/docs/guided-tour/rendering/loading-states/) for fetching from GraphQL APIs

### With [`use`](https://react.dev/reference/react/use) (in react@19)

```jsx
const data = {name: "Foo"};
const fetchData = async () => data;

function Greeting(props) {
   return (<div>Hello {props.name}</div>);
}

function AsyncGreeting() {
  const data = use(fetchData());
  return <Greeting ...data />;
}

function App() {
  return (
    <Suspense fallback={ <div>Loading...</div> }>
      <AsyncGreeting />
    </Suspense>
  );
}
```

### With [`lazy`](https://react.dev/reference/react/lazy)

```jsx
const data = {name: "Foo"};
const fetchData = async () => data;

function Greeting(props) {
   return (<div>Hello {props.name}</div>);
}

const AsyncGreeting = lazy(() =>
  fetchData().then(data => ({
    default: () => <Greeting ...data />
  }))
);

function App() {
  return (
    <Suspense fallback={ <div>Loading...</div> }>
      <AsyncGreeting />
    </Suspense>
  );
}
```

## [useTransition](https://react.dev/reference/react/useTransition)

Defer rendering of parts of a component while an (expensive) transition is pending.

```jsx
function FooComponent() {
  const [foo, setFoo] = useState('bar');
  const [isSavePending, startSaveTransition] = useTransition();

  const onChange = e => {
    setFoo(e.target.value);
    startTransition(() => {
      // Expensive asynchronous operation: save foo on the server.
    })
  }

  return (
	<>
	  <input value={value} onChange={onChange} />
	  {isSavePending ? "Saving..." : "Saved" }
	</>
  )
}

```

## Rules of React

### Rules of Components

- Components must be idempotent (same inputs → same output)
- Components must be pure. The function body of the component must not:
	- run side effects
	- mutate props or state
	- mutate the return values or arguments or hooks
	- mutate values after they are passed to jsx
- Components must only be called in jsx:
	- Never call component functions directly

### Rules of Hooks

- Hooks must be pure.
- Hooks must be only be called:
	- at the top level of functions
	- or inside custom hooks
- Hooks must be called statically:
	- Never pass hooks as arguments or props

### [StrictMode](https://react.dev/reference/react/StrictMode)

In development builds, `<StrictMode>` forces every descendant component to:
- rerender twice, to ensure components are pure and idempotent
- run their effects twice, to ensure effects are idempotent
