# Central Macatuba — OpenPGP Web Key Directory

Repositório público para distribuição da chave pública OpenPGP da **Central Macatuba** por meio do **Web Key Directory (WKD)**, utilizando o método avançado.

Este repositório contém somente material público necessário à publicação do WKD e sua documentação. A hospedagem será feita como site estático pelo Cloudflare Pages. A implantação é gerenciada pela integração nativa do Cloudflare Pages com o GitHub, sem workflow de deploy no GitHub Actions.

## Identidade publicada

- Endereço: `centralmacatuba@centralmacatuba.qzz.io`
- Fingerprint da chave principal: `54315C86E7BFDB72C2DC55FA2AC4F01CC24E234F`
- Fingerprint da subchave de criptografia: `AECAB98930963FF7B80D4E7F537142844AB89365`
- Método WKD: avançado (Advanced Method)
- Hostname: `openpgpkey.centralmacatuba.qzz.io`

## Estrutura do WKD

A chave deve ser armazenada como dado OpenPGP **binário** — não como texto ASCII Armor e nem como Base64 — no seguinte caminho:

```text
.well-known/
└── openpgpkey/
    └── centralmacatuba.qzz.io/
        ├── policy
        └── hu/
            └── rbqwoa1dofdbin5ucajar866q371mus3
```

O arquivo `policy` é obrigatório no WKD, mesmo sem nenhuma flag definida; ele contém apenas um comentário (linhas iniciadas por `#` são ignoradas pelos clientes), o que equivale a uma policy vazia. O arquivo `_headers`, na raiz do repositório, faz o Cloudflare Pages responder aos caminhos do WKD com `Access-Control-Allow-Origin: *` e os `Content-Type` corretos (`text/plain` para a policy e `application/octet-stream` para a chave). O `404.html` na raiz desliga o fallback de SPA do Pages: sem ele, caminhos inexistentes — inclusive os diretórios de `/.well-known/openpgpkey/` — responderiam 200 com a página inicial, o que os validadores de WKD apontam como índice indevido no caminho well-known.

URL de consulta WKD:

```text
https://openpgpkey.centralmacatuba.qzz.io/.well-known/openpgpkey/centralmacatuba.qzz.io/hu/rbqwoa1dofdbin5ucajar866q371mus3?l=centralmacatuba
```

O nome do arquivo é o hash WKD correspondente à parte local `centralmacatuba` do endereço de e-mail. O SHA-256 esperado do arquivo binário atualmente preparado é:

```text
e231e450ab700052dad59398711be0366808781874312b9ac4d6915e150dc014
```

Esse hash serve para conferir a integridade do arquivo preparado; ele deve ser recalculado e atualizado na documentação quando o conteúdo da chave publicada mudar.

## Publicação pelo Cloudflare Pages

Configuração prevista para o projeto Pages:

| Configuração | Valor |
| --- | --- |
| Repositório Git | `centralmacatuba/openpgpkey` |
| Branch de produção | `principal` |
| Preset de framework | None / Nenhum |
| Comando de build | Vazio |
| Diretório de saída | `.` (raiz do repositório) |
| Domínio personalizado | `openpgpkey.centralmacatuba.qzz.io` |

Conecte o repositório ao Cloudflare Pages, habilite os deploys automáticos da branch `principal` e configure o domínio personalizado, o DNS e o HTTPS no Cloudflare.

**Não existe `.github/workflows/deploy.yml` intencionalmente.** O próprio Cloudflare Pages acompanha os commits da branch de produção e executa a publicação.

## Atualização da chave pública

Quando a chave pública ou suas subchaves forem alteradas:

1. Exporte a chave pública atualizada em formato binário.
2. Gere o hash WKD com `gpg-wks-client print-wkd-hash centralmacatuba@centralmacatuba.qzz.io`.
3. Coloque o arquivo binário no caminho correspondente: `.well-known/openpgpkey/centralmacatuba.qzz.io/hu/<hash>`.
4. Confira se o arquivo é dado OpenPGP binário e valide seu SHA-256.
5. Revise as alterações e envie o commit para a branch `principal`. O Cloudflare Pages fará o deploy automaticamente.

Exemplo de exportação (substitua `<hash>` pelo hash retornado pelo comando):

```sh
mkdir -p .well-known/openpgpkey/centralmacatuba.qzz.io/hu

gpg --export --export-options export-minimal,no-export-attributes \
  centralmacatuba@centralmacatuba.qzz.io \
  > .well-known/openpgpkey/centralmacatuba.qzz.io/hu/<hash>
```

Se o hash WKD mudar, remova o arquivo antigo no mesmo commit, a menos que exista uma razão documentada para mantê-lo.

## Segurança

- **Nunca envie chaves privadas**, exportações de chaves secretas, senhas ou backups de chave privada para este repositório.
- Não publique certificados de revogação aqui.
- Mantenha neste repositório somente a chave pública e os metadados públicos necessários ao WKD.
- Revise todos os arquivos adicionados ou modificados antes de enviar um commit.
- A publicação via WKD distribui uma chave pública, mas não comprova, por si só, que ela é confiável. Confirme o fingerprint por um canal independente e confiável.

A Central Macatuba é um projeto independente e este repositório não representa um serviço oficial da administração municipal.
