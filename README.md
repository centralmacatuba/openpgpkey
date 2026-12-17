# Central Macatuba — OpenPGP Web Key Directory

Public static publication of the Central Macatuba OpenPGP public key through the **Web Key Directory (WKD)** advanced method.

This repository contains only public WKD material and its documentation. It is intended to be deployed as a static site by Cloudflare Pages. Deployment is configured in the Cloudflare dashboard and is deliberately not managed by a GitHub Actions workflow.

## Published identity

- Address: `centralmacatuba@centralmacatuba.qzz.io`
- Primary key fingerprint: `54315C86E7BFDB72C2DC55FA2AC4F01CC24E234F`
- Encryption subkey fingerprint: `AECAB98930963FF7B80D4E7F537142844AB89365`
- WKD method: Advanced
- Custom hostname: `openpgpkey.centralmacatuba.qzz.io`

## WKD file layout

The published key must be stored as binary OpenPGP data (not ASCII-armored text and not Base64) at:

```text
.well-known/
└── openpgpkey/
    └── centralmacatuba.qzz.io/
        └── hu/
            └── rbqwoa1dofdbin5ucajar866q371mus3
```

The WKD lookup URL is:

```text
https://openpgpkey.centralmacatuba.qzz.io/.well-known/openpgpkey/centralmacatuba.qzz.io/hu/rbqwoa1dofdbin5ucajar866q371mus3?l=centralmacatuba
```

The file is named using the WKD hash for the local part `centralmacatuba`. The expected SHA-256 of the currently prepared binary file is:

```text
e231e450ab700052dad59398711be0366808781874312b9ac4d6915e150dc014
```

## Cloudflare Pages

Configure a Pages project with:

| Setting | Value |
| --- | --- |
| Git repository | `centralmacatuba/openpgpkey` |
| Production branch | `principal` |
| Framework preset | None |
| Build command | Leave empty |
| Build output directory | `/` (repository root) |
| Custom domain | `openpgpkey.centralmacatuba.qzz.io` |

Connect the repository to Cloudflare Pages and enable automatic production deployments from the `principal` branch. Configure the custom domain and its DNS/HTTPS through Cloudflare.

There is intentionally **no `.github/workflows/deploy.yml`**: Cloudflare Pages performs deployments directly from Git integration.

## Updating the public key

When the public key or its subkeys change:

1. Export the updated public key in binary form.
2. Generate the WKD hash with `gpg-wks-client print-wkd-hash centralmacatuba@centralmacatuba.qzz.io`.
3. Place the binary export at the matching `.well-known/openpgpkey/centralmacatuba.qzz.io/hu/<hash>` path.
4. Verify that the file is binary OpenPGP data and validate its SHA-256.
5. Commit and push the change to `principal`; Cloudflare Pages will deploy it automatically.

Example export command:

```sh
gpg --export --export-options export-minimal,no-export-attributes \
  centralmacatuba@centralmacatuba.qzz.io \
  > .well-known/openpgpkey/centralmacatuba.qzz.io/hu/<hash>
```

If the WKD hash changes, remove the obsolete published hash file in the same commit unless it is intentionally being retained for a documented compatibility reason.

## Security

- **Never commit private keys**, secret key exports, passphrases, or private-key backups.
- Do not publish revocation certificates in this repository.
- Only publish the public key and public metadata required by WKD.
- Review every changed file before pushing.
- WKD publication distributes a public key; it does not by itself prove that a key is trusted. Verify the fingerprint through an independent trusted channel.

The repository is an independent Central Macatuba project and is not an official municipal-government service.
