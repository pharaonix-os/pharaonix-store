# Pharaonix Store

Signed on-demand application catalog for Pharaonix.

- Catalog: https://pharaonix-os.github.io/pharaonix-store/catalog.txt
- Catalog signature: https://pharaonix-os.github.io/pharaonix-store/catalog.sig
- Packages: GitHub Release `store-v1.0.0`

Packages are downloaded only when selected in Pharaonix. The catalog and every
official package are RSA-SHA256 signed; Pharaonix verifies them before install.
Web entries are external and are not signed by Pharaonix.

Do not commit signing keys or `.phxapp` packages to Git history. Packages belong
in GitHub Release assets.
