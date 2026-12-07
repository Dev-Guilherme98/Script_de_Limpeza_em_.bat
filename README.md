# Script de Limpeza em batch

Comecei criando um arquivo em lote (.bat) e organizei o script em 6 partes:

Parte 1 (configuração inicial): @echo off oculta os comandos durante a execução, deixando a tela mais limpa. title define o título da janela do prompt.

Parte 2 (mensagem de abertura): os comandos echo exibem um cabeçalho informando que a limpeza começou. echo. apenas insere uma linha em branco.

Parte 3 (TEMP do usuário): del /f /s /q "%TEMP%\*" apaga os arquivos da pasta temporária do usuário. /f força a exclusão de arquivos somente leitura, /s inclui subpastas e /q executa em modo silencioso, sem pedir confirmação. Depois, o laço for /d percorre cada subpasta e rd /s /q a remove com todo o conteúdo. O trecho >nul 2>&1 esconde mensagens e erros, como os de arquivos em uso.

Parte 4 (TEMP do Windows): repete a mesma lógica para C:\Windows\Temp. Essa pasta pode exigir executar o script como administrador para que tudo seja apagado.

Parte 5 (Limpeza de Disco): cleanmgr /sagerun:1 executa o utilitário do Windows com a configuração número 1. Ela só funciona se tiver sido criada antes com cleanmgr /sageset:1.

Parte 6 (encerramento): exibe "Limpeza concluída com sucesso!" e pause mantém a janela aberta até o usuário pressionar uma tecla.

Vale destacar que a mensagem final aparece mesmo que algum arquivo não tenha sido removido, pois os erros são ocultados. Além disso, echo. e :: (comentários) não executam ações.
