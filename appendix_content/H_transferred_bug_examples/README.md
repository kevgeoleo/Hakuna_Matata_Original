# Additional Transferred-Bug Examples

The listings below accompany the transferred bugs discussed in RQ1.

```js
try {
  const crypto = require('crypto');
  crypto
    .createCipheriv('aes-128-gcm', Buffer.alloc(16), Buffer.alloc(12))
    .update(Buffer.allocUnsafeSlow(2 ** 31 - 1));
  console.log('Call completed without throwing');
} catch (error) {
  console.error('Caught error:', error);
}
console.log('Process still alive after try/catch');
```

*Figure: Example of Node bug that was reproduced in Deno*

```js
"use strict";

const { spawnSync } = require("child_process");
const path = require("path");

const jsdocPath = path.join(__dirname, "node_modules", "jsdoc", "jsdoc.js");

const result = spawnSync(process.execPath, [jsdocPath], {
  stdio: "inherit",
}); // same as node node_modules/jsdoc/jsdoc.js in Node AND Deno node_modules/jsdoc/jsdoc.js in Deno

process.exit(result.status ?? 1);
```

*Figure: Bun issue #20975 translated to Node.js*

```js
    import crypto from 'node:crypto'
    // Generate an Ed25519 key pair
    const key = crypto.generateKeyPairSync('ed25519');

    const sig1 = crypto.sign(null, 'hello', key.privateKey);
    console.log('crypto.sign:', sig1.toString('hex'));    
```

*Figure: Snippet to demonstrate not all differential outputs are errors*
