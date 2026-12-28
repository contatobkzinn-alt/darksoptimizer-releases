# Processo de publicação

1. Validar a build e os testes automatizados.
2. Gerar SHA-256 do instalador final.
3. Criar uma GitHub Release estável com tag semver (ex.: v2.0.63).
4. Anexar o instalador com o nome exato Darksoptimizer-Setup-X.Y.Z.exe.
5. Incluir nas notas a linha DARKSOPTIMIZER_SHA256: HASH com o SHA-256 do EXE.
6. Anexar também SHA256SUMS.txt como comprovante legível.
7. Testar a consulta da Release, download, validação do hash e abertura do Inno Setup numa instalação de teste.

## Atualizador

A partir da versão 2.0.62, o aplicativo usa o módulo inno-updater.cjs, que consulta a API pública de Releases estáveis deste repositório. O instalador deve seguir o padrão de nome exato Darksoptimizer-Setup-X.Y.Z.exe. O atualizador só aceita HTTPS do GitHub e domínios de download do GitHub, confere o SHA-256 informado nas notas da Release, e confere novamente o arquivo antes de iniciar o instalador.

## Migração

As versões 2.0.61 e anteriores ainda apontam para o repositório antigo. Elas precisam receber a 2.0.62 manualmente uma vez. A partir da 2.0.62, as próximas versões podem ser entregues pelo atualizador novo.

## Segurança e publicação

- Não publicar código-fonte, arquivos .env, tokens, client secrets, certificados ou chaves privadas.
- Não reutilizar releases de outros aplicativos.
- Não publicar uma build como estável sem validar instalação, atualização, desinstalação e rollback.
- Não tratar SHA-256 como substituto de assinatura Authenticode. O hash detecta alterações em trânsito/armazenamento, mas não autentica o publicador se o mesmo repositório for comprometido.
- Não anunciar a versão como homologada até concluir o teste em instalação limpa.
