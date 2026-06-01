# SKU Generator

A simple, lightweight JavaScript tool to automatically generate SKU codes for e-commerce products.

## Features
- Generate SKUs based on product name, category, and variant
- Customizable prefix and separator
- Zero dependencies — pure vanilla JavaScript
- Works in browser and Node.js

## Usage

```js
generateSKU({ category: "TOOL", name: "Wrench", variant: "12mm" });
// Output: TOOL-WRE-12M-001
```

## Example SKU Format

| Part      | Example | Description              |
|-----------|---------|--------------------------|
| Category  | TOOL    | Product category code    |
| Name      | WRE     | First 3 letters of name  |
| Variant   | 12M     | Size or variant code     |
| Sequence  | 001     | Auto-incremented number  |

## Contributing
Issues and pull requests are welcome!

## License
MIT
