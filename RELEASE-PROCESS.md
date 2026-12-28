# Processo de publicação

1. Validar a build em uma máquina limpa.
2. Gerar SHA-256 do instalador final.
3. Criar uma GitHub Release com tag semver (ex.: v2.0.62).
4. Anexar o instalador e os metadados de atualização compatíveis com o atualizador adotado.
5. Publicar notas com versão, alterações, requisitos e SHA-256.
6. Testar download e atualização de uma instalação anterior antes de anunciar a versão.

## Regras

- Não publicar código-fonte, arquivos .env, tokens, client secrets, certificados ou chaves privadas.
- Não reutilizar releases de outros aplicativos.
- Não publicar uma build como estável sem validar instalação, atualização, desinstalação e rollback.
- Não tratar SHA-256 como substituto de assinatura Authenticode.
- O atualizador atual usa electron-updater (provider GitHub). O instalador Inno Setup produzido no processo de homologação ainda precisa ser alinhado a um formato suportado pelo mecanismo, ou o mecanismo precisa ser substituído por um atualizador próprio e testado.
