# Sirius

A single-file **Luau bytecode decompiler** written in JavaScript. No dependencies, runs in Node.js and in the browser.

Iris takes compiled Luau bytecode and turns it back into readable Luau source. It was originally built for my own executor and I open sourced it so others can learn from it and build on it.

> Made by **1825i** (aka **1285i**)

---

## Features

- Supports Luau bytecode 3-14
- Rebuilds control flow (`if`, `while`, `repeat`, `for`)
- Recovers ternaries, early `return`, `continue`, and string interpolation
- Adds basic type annotations
- Uses debug names when available (generates names if not)
- Cleans up output (folds temps, removes dead locals, merges `if`s, folds constants)
- Recognizes common math constants (`math.pi`, `math.e`, etc.)
- Includes a built-in disassembler

## Usage

### Node.js

```js
const sirius = require("./decompile.js");
const fs = require("fs");

// bytes
const bytes = new Uint8Array(fs.readFileSync("script.luauc"));
console.log(sirius.decompile(bytes));

// base64
console.log(sirius.decompileBase64("<base64 bytecode>"));
```

### Browser

```html
<script src="decompile.js"></script>
<script>
  const source = iris.decompile({ base64: "<base64 bytecode>" });
  console.log(source);
</script>
```

The decompiler is also available as `SiriusDecompiler` on the global object.

---

### Example output

Decompiled output begins with this header:

```lua
-- Decompiled using Sirius Decompiler
```

---

## Limitations

Decompiling is lossy. Compilation throws away information, so:

- Output is a **readable approximation**, not the original source. Comments, original formatting, and sometimes local names are gone.
- Without debug info, locals get generated names like `variable3` or `string1`.
- Heavily optimised or obfuscated bytecode may decompile imperfectly or produce odd control flow.
- Some newer or rarely used opcodes are handled on a best-effort basis.

If you hit bytecode that decompiles wrongly, please open an issue with a sample.

---

## License

Sirius is licensed under the **[GNU Affero General Public License v3.0](LICENSE)** (AGPL-3.0).

You're free to use, modify and share this code, **including commercially**, as long as you follow the AGPL. In plain terms:

- If you **distribute** Sirius or software built on it, you must make the complete corresponding source code available under the AGPL.
- If you run a modified version as a **network service** (a website, an API, a hosted tool), you must offer the complete source of that service to its users under the AGPL. This is the main difference from the regular GPL.
- You must **keep the copyright notices** and credit the original author.

This README is a summary, not legal advice. The [LICENSE](LICENSE) file is what actually applies.

### Commercial license (closed-source use)

Want to use Sirius in a closed-source or proprietary product without the AGPL's obligations? **I offer a separate commercial license.**

Contact: 1519238956754145321 [UserID] On discord.

---

## Attribution

If you use Sirius in a project, please:

1. Keep the copyright and license header at the top of `decompile.js`.
2. Link back to this repo.
3. Leave the `-- Decompiled using Sirius Decompiler` header on decompiled output when you share it.

---

## Using Sirius's Decompiler?

I'd love to see what you build. Open an issue titled **"Showcase"** with a link to your project and I'll list it here.

*(No projects listed yet.)*

---

## Reporting misuse

If you believe a project is using this code without following the AGPL (no source offered, copyright notices removed, or similar), please open an issue titled "Commercial license" with a link and what you found.

---

## Contributing

Bug reports, test cases and pull requests are welcome.

By submitting a contribution, you agree that it may be distributed under the project's AGPL-3.0 license **and** may be included in the commercial license offered by the project author. If you're not comfortable with that, please open an issue to discuss it before sending code.

---

## Author

Made by **1825i** (aka **1285i**).

- GitHub: [1285i](https://github.com/1285i)
