### LOOKUP function

```
// lookup function
const calcSDF = (type = "a") => {
  const getValue = {
    a: () => console.log("A"),
    b: () => console.log("B"),
    c: () => console.log("C"),
  };
  return getValue[type]();
};
// application
calcSDF('a');

```