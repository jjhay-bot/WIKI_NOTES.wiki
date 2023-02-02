### iterate object => return key + value
_const obj = { a: 1, b: 2, c: 3 };_
```
for (const key in obj) {
  if (obj.hasOwnProperty(key)) {
    const value = obj[key];
    console.log(key, value);
  }
}
```
```
for (const [key, value] of Object.entries(obj)) {
  console.log(key, value);
}
```
```
const result = Object.entries(obj).map(([key, value]) => {
  return [key, value];
});
console.log(result);
```