# Política de segurança

## Escopo

Este repositório publica a chave **pública** OpenPGP da Central Macatuba por meio do Web Key Directory (WKD) e mantém a documentação necessária para sua distribuição.

A política se aplica aos arquivos e à configuração mantidos neste repositório. A chave publicada é material público; nenhuma chave privada deve ser armazenada aqui.

## Como comunicar uma vulnerabilidade

Se você identificar uma vulnerabilidade relacionada a este repositório ou à forma como a chave pública é distribuída:

1. **Não publique detalhes em uma issue, discussão ou pull request público.**
2. Use o recurso **Report a vulnerability** na aba **Security** do GitHub para enviar um relatório privado, caso o recurso esteja habilitado para este repositório.
3. Se o recurso não estiver disponível, entre em contato de forma privada com os mantenedores por um canal de contato publicado no perfil do projeto no GitHub. Não envie informações sensíveis por canais públicos.

Inclua, quando possível, uma descrição do problema, seu impacto, passos para reproduzi-lo e evidências que não exponham segredos ou dados pessoais.

## Práticas de segurança

- Nunca faça commit de chaves privadas, exportações de chaves secretas, frases-senha, tokens, credenciais ou backups secretos.
- Não publique certificados de revogação neste repositório.
- Mantenha somente a chave pública e os metadados estritamente necessários à distribuição WKD.
- Preserve os arquivos WKD em formato binário. Não aplique conversões de fim de linha ou filtros de texto ao conteúdo OpenPGP.
- Revise alterações e confirme os fingerprints por um canal independente antes de confiar em uma chave obtida por WKD.
- Ao atualizar a chave, confira o fingerprint, o hash WKD, a integridade do arquivo e o conteúdo do commit antes da publicação.
- Restrinja permissões de escrita no repositório às pessoas que realmente precisam mantê-lo e proteja as contas com autenticação forte.

## Limites de confiança

A disponibilidade de uma chave por WKD não prova, isoladamente, a identidade de seu titular nem garante que a chave seja confiável. Clientes e usuários devem validar o fingerprint por um canal independente e confiável.

A segurança da distribuição também depende da proteção da conta GitHub, da configuração do Cloudflare Pages, do DNS e do HTTPS do domínio utilizado.

## Atualizações desta política

Esta política pode ser atualizada quando os processos de publicação, manutenção ou comunicação de vulnerabilidades forem alterados.

---

Este é um projeto independente da Central Macatuba e não representa um serviço oficial da administração municipal.
