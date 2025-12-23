# Title

## Title 2

### Title 3

#### Title 4

##### Title 5

###### Title 6

- First item
  - Indented item
    - Another
    - Yet another
      - And another
- Fourth item

1. First item
1. Second item
    1. Indented item
    1. Yet another
        1. And another
1. Third item

- [ ] Not complete
- [x] Completed

> This is a blockquote.

> > A nested blockquote.

I just love **bold text**.

Italicized text is the _cat's meow_.

~~The world is flat.~~

This is really **_very_** important text.

---

Here is some `inline code`.


| Syntax    | Description |
| --------- | ----------- |
| Header    | Title       |
| Paragraph | Text        |
| Header    | Title       |
| Paragraph | Text        |

---


<fake@example.com>

Here's a sentence with a footnote. [^1]

[^1]: This is the footnote.

<details>
  <summary>Summary title</summary>
  <div>Hidden description</div>
</details>


JSON:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

JavaScript:

```javascript
/**
 * CyberMatrix - A retro-futuristic data processor
 * @description Exercises all the highlight.js token types
 */

const MATRIX_SIZE = 1024;
let isOnline = true;
var legacyMode = false;

// Async function with destructuring and spread
async function initializeMatrix({ rows = 8, cols = 8, ...options }) {
  const config = { ...options, timestamp: Date.now() };

  if (rows <= 0 || cols !== MATRIX_SIZE) {
    throw new Error(`Invalid dimensions: ${rows}x${cols}`);
  }

  return await Promise.resolve(config);
}

// Class with static members and getters
class NeuralNetwork {
  static VERSION = '2.0.77';
  #privateField = null;

  constructor(layers = [64, 128, 64]) {
    this.layers = layers;
    this.weights = new Float32Array(1024);
    this.#privateField = Symbol('neural');
  }

  get isActive() {
    return this.#privateField !== null && isOnline === true;
  }

  *generateSignals(count) {
    for (let i = 0; i < count; i++) {
      yield Math.random() * 0xDEADBEEF;
    }
  }

  process = (input) => {
    const regex = /^[a-z0-9_]+$/gi;
    const matched = input?.match(regex) ?? [];
    return matched.map((x, idx) => `${x}_${idx}`);
  };
}

// Template literals with expressions
const cyberLog = (msg, level = 'info') =>
  console.log(`[${new Date().toISOString()}] ${level.toUpperCase()}: ${msg}`);

// Object with methods, computed properties, and shorthand
const synthWave = {
  frequency: 440.0,
  amplitude: 0.75,
  ['computed_' + 'key']: true,
  cyberLog, // shorthand

  oscillate(time) {
    return Math.sin(2 * Math.PI * this.frequency * time) * this.amplitude;
  },
};

// Immediately invoked + nullish coalescing + optional chaining
(function (global) {
  const data = global?.config?.matrix ?? { default: true };
  const bitwise = (0xff & 0x0f) | 0b1010 ^ ~0o17;
  Object.freeze(data);
})(globalThis);

// Export for module systems
export { NeuralNetwork, initializeMatrix, synthWave };
export default MATRIX_SIZE;
```
