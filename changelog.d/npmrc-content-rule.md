bump: patch
- A `.npmrc` or `.pypirc` file now counts as a secret file only when its content holds a credential (a token, password or `_auth` line). A plugin file that only names a registry is no longer reported by `doctor` or moved to the vault by `watch`, so plugin updates stop looping.
 The check also reads `.pypirc` the way Python's config parser does (`password: x`, a value on the next indented line, a commented-out password), strips a BOM and quotes around npm keys, and treats `user:password@` inside a URL as a credential.
