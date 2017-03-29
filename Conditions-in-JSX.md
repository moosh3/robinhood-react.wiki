```Javascript
// Instead of
const sampleComponent = () => {
  return isTrue ? <p>True!</p> : <none/>
};
// Use short circut evaluation
const sampleComponent = () => {
  return isTrue && <p>True!</p>
};
```