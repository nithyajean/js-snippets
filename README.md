# JavaScript Snippets

Personal collection of useful JavaScript code snippets.

## Array Utilities

```javascript
// Remove duplicates
const unique = arr => [...new Set(arr)];

// Flatten array
const flatten = arr => arr.flat(Infinity);

// Chunk array
const chunk = (arr, size) => 
  Array.from({ length: Math.ceil(arr.length / size) }, (v, i) =>
    arr.slice(i * size, i * size + size)
  );
```

## Object Utilities

```javascript
// Deep clone
const deepClone = obj => JSON.parse(JSON.stringify(obj));

// Pick properties
const pick = (obj, keys) => 
  keys.reduce((acc, key) => ({ ...acc, [key]: obj[key] }), {});

// Omit properties
const omit = (obj, keys) => 
  Object.keys(obj)
    .filter(key => !keys.includes(key))
    .reduce((acc, key) => ({ ...acc, [key]: obj[key] }), {});
```

## String Utilities

```javascript
// Capitalize first letter
const capitalize = str => str.charAt(0).toUpperCase() + str.slice(1);

// Slugify
const slugify = str => 
  str.toLowerCase()
    .replace(/[^\w\s-]/g, '')
    .replace(/[\s_-]+/g, '-')
    .replace(/^-+|-+$/g, '');

// Truncate
const truncate = (str, len) => 
  str.length > len ? str.slice(0, len) + '...' : str;
```

## Async Utilities

```javascript
// Sleep
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

// Retry
const retry = async (fn, retries = 3) => {
  try {
    return await fn();
  } catch (err) {
    if (retries > 0) return retry(fn, retries - 1);
    throw err;
  }
};

// Debounce
const debounce = (fn, delay) => {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
};
```

## DOM Utilities

```javascript
// Query selector shorthand
const $ = selector => document.querySelector(selector);
const $$ = selector => document.querySelectorAll(selector);

// Add event listener
const on = (el, event, handler) => el.addEventListener(event, handler);

// Remove event listener
const off = (el, event, handler) => el.removeEventListener(event, handler);
```

## License

Public domain
