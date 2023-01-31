_const arrayTest = [{type: 1, age: 2}, {type: 2, age: 5}, {type: 1, age: 5}]_

```
const groupBy = (array, key) => {
  // Return the end result
  return array.reduce((result, cur) => {
    // If an array already present for key, push it to the array. Else create an array and push the object
    (result[cur[key]] = result[cur[key]] || []).push(
      cur
    );
    // Return the current iteration `result` value, this will be taken as next iteration `result` value and accumulate
    return result;
  }, {}); // empty object is the initial value for result object
};

console.log(groupBy(arrayTest, 'type'));
```
_alternative_
```
let result = arrayTest.reduce(function (r, a) {
  (r[a.type] = r[a.type] || []).push(a)
  return r
}, {});
```

_{
    "1": [
        {
            "type": 1,
            "age": 2
        },
        {
            "type": 1,
            "age": 5
        }
    ],
    "2": [
        {
            "type": 2,
            "age": 5
        }
    ]
}_