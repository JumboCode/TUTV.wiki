Props are the inputs to components, which are like JavaScript functions. These components accept props and return React elements describing what should appear on the screen. Props are a way to pass read-only data from a parent to a child component. 

State on the other hand is also variables like props, but directly initialized and managed by the component.

If our counter button were to be static, with a value of 5 for example, we could reference it using something like: 

```
class Counter extends Component {
  render() {
    return <button>{this.props.count}</button>;
  }
} ```

And then in App.tsx, we would pass in the value of 5 using:

```<Counter count={5}/>```

However, we use state to make the button dynamic and replace the ```this.props.count``` with ```useState```:

```import React, { useState } from "react";

const Hello: React.FC = () => {
  const [counter, setCounter] = useState(0);

  return (
    <div>
      <p>Hello, world!</p>
      <p>You clicked {counter} times</p>
      <button onClick={() => setCounter(counter + 1)}>Click me</button>
    </div>
  );
};
export default Hello;```

