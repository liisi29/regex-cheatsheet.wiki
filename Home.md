Welcome to the regex-cheatsheet wiki!

### Take a string no matter chat case it is
```/confirm order/ i```

### Take all uppercase characters and add a space in front of them
```
export function addSpaces(st) {
    return st.replace(/\B([A-Z])\B/g, " $1")
}
```

