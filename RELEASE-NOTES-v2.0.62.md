# Darksoptimizer 2.0.62

## Atualizador de Inno Setup

- Substitui o fluxo incompatível de electron-updater por um atualizador próprio compatível com o instalador Inno Setup.
- Consulta a última Release estável deste repositório.
- Detecta versões superiores à instalada.
- Baixa o instalador EXE e mostra o progresso.
- Confere o SHA-256 antes de disponibilizar a instalação e novamente antes de executar.
- Descarta o arquivo se a integridade não corresponder.
- Mantém o código-fonte fora deste repositório.

## Importante para a migração

As versões 2.0.61 e anteriores ainda usam o endereço antigo do atualizador. Portanto, a instalação da versão 2.0.62 precisa ser feita manualmente uma única vez. Depois que a 2.0.62 estiver instalada, as próximas versões poderão usar o atualizador novo.

## Arquivos da Release

Anexar estes dois arquivos à Release:

- Darksoptimizer-Setup-2.0.62.exe
- SHA256SUMS.txt

## Verificação SHA-256

DARKSOPTIMIZER_SHA256: 71388ACC8990D83C398999DA12D967587DEB7AC9B6D9178E3FC0D3E81B1F842F

SHA256SUMS.txt deve conter:

71388ACC8990D83C398999DA12D967587DEB7AC9B6D9178E3FC0D3E81B1F842F  Darksoptimizer-Setup-2.0.62.exe

## Assinatura digital

Esta compilação não possui assinatura Authenticode. O SHA-256 verifica a integridade do download, mas não substitui uma assinatura digital confiável nem elimina o aviso de editor desconhecido do Windows.

## Estado de validação

- 33 testes automatizados aprovados.
- Compilação Inno Setup concluída.
- app.asar contém o módulo do atualizador personalizado.
- Hash SHA-256 do instalador conferido localmente.
- Ainda falta publicar os dois assets na Release e testar o ciclo completo em uma instalação limpa.
