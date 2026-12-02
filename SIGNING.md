# Release signing (cherrisvg fork)

This fork uses the same loader security model as upstream:

- `m.json` is a signed envelope: `{ "s": "<base64 ECDSA signature>", "m": "<manifest JSON string>" }`
- Signature: ECDSA P-256 (SHA-256) over the UTF-8 bytes of `m`.
- Loaders (`index.html`, `index.svg`, `v7m.js`) embed the public key (raw P-256, base64) and reject invalid signatures.
- Each file in `manifest.files` is verified by SHA-256 hash and size.
- `manifest.seq` must increase; loaders reject older sequences.

## Private key storage

**Never commit the private signing key.** Store it outside the repository in a non-public directory, e.g.:

- `~/.cherrisvg-signing/signing-private.pem` (mode `0600`)
- `~/.cherrisvg-signing/signing-public.pem`

This repo’s `.gitignore` ignores `*.pem`/`*.key` as a safety net, but the canonical key location should remain outside the repo.

## Generate a key (one-time)

```bash
mkdir -p ~/.cherrisvg-signing && chmod 700 ~/.cherrisvg-signing
node --input-type=module -e "
import {generateKeyPairSync} from 'crypto'; import fs from 'fs';
const dir=process.env.HOME+'/.cherrisvg-signing';
const {publicKey, privateKey}=generateKeyPairSync('ec',{namedCurve:'prime256v1',publicKeyEncoding:{type:'spki',format:'pem'},privateKeyEncoding:{type:'pkcs8',format:'pem'}});
fs.writeFileSync(dir+'/signing-private.pem',privateKey,{mode:0o600});
fs.writeFileSync(dir+'/signing-public.pem',publicKey,{mode:0o644});
console.log('generated');
"
```

Export the raw public key (the value embedded in loaders):

```bash
node --input-type=module -e "
import {webcrypto} from 'crypto'; import fs from 'fs';
const pem=fs.readFileSync(process.env.HOME+'/.cherrisvg-signing/signing-public.pem','utf8');
const der=Buffer.from(pem.replace(/-----[^-]+-----/g,'').replace(/\s+/g,''),'base64');
const key=await webcrypto.subtle.importKey('spki',der,{name:'ECDSA',namedCurve:'P-256'},true,['verify']);
console.log(Buffer.from(await webcrypto.subtle.exportKey('raw',key)).toString('base64'));
"
```

## Publishing a release

1. Update files under `b/` (and any boot/docs referenced by the manifest).
2. Update `manifest.files` entries with `[base64sha256, size]` for changed files.
3. Bump `manifest.seq` to a larger integer (e.g. `Date.now()`).
4. Set `manifest.src` to fork-controlled endpoints only (no unrelated third-party hosting domains).
5. Sign `manifest` JSON string with the private key; write `m.json` as `{s,m}`.
6. Verify signature and file hashes before pushing.
7. Commit and push to `ad-free`/`main` as appropriate. Keep the private key out of git.

## Verification checklist

- `m.json` signature verifies with embedded public key.
- Old/other public keys do **not** verify.
- Every `manifest.files` hash/size matches the file on disk under `b/`.
- `manifest.seq` is greater than previously deployed seq.
- Loaders reject invalid signatures, modified files, older seq, missing manifests, and unavailable mirrors.
- No `cherriunblocked/svg` or unintended third-party hosting refs remain in loader config.
