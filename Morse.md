## JavaScript
```javascript

function morse(message, direction) {
  let firstAlphabet = {
    a: "kl",
    b: "lkkk",
    c: "lklk",
    d: "lkk",
    e: "k",
    f: "kklk",
    g: "llk",
    h: "kkkk",
    i: "kk",
    j: "klll",
    k: "lkl",
    l: "klkk",
    m: "ll",
    n: "lk",
    o: "lll",
    p: "kllk",
    q: "llkl",
    r: "klk",
    s: "kkk",
    t: "l",
    u: "kkl",
    v: "kkkl",
    w: "kll",
    x: "lkkl",
    y: "lkll",
    z: "llkk"
  }
  let secondAlphabet = {
    "kl": "a",
    "lkkk": "b",
    "lklk": "c",
    "lkk": "d",
    "k": "e",
    "kklk": "f",
    "llk": "g",
    "kkkk": "h",
    "kk": "i",
    "klll": "j",
    "lkl": "k",
    "klll" : "j",
    "lkl" : "k",
    "klkk" : "l",
    "ll" : "m",
    "lk" : "n",
    "lll" : "o",
    "kllk" : "p",
    "llkl" : "q",
    "klk" : "r",
    "kkk" : "s",
    "l" : "t",
    "kkl" : "u",
    "kkkl" : "v",
    "kll" : "w",
    "lkkl" : "x",
    "lkll" : "y",
    "llkk" :"z"
  }

  let newMessage = algorithm(message, direction, direction ? firstAlphabet : secondAlphabet);

  return newMessage;

```