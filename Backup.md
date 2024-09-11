<h1>Backup automático do banco de dados</h1>
<h3>Configurar e Criar o Script</h3>
<OL>
<LI>Localizar o arquivo pg_dump e copiar seu caminho;</LI>
<LI>Adicionar o caminho do pg_dump ao Path das Variáveis do Sistema;</LI>
<LI>Crie um arquivo <code>.bat</code> para realizar o backup do banco de dados:</LI>

```bat
@echo off

REM configuração do banco de dados
set DB_NAME= "nome_do_banco_de_dados"
set DB_USER= "usuario"
set DB_HOST= "host_do_banco"
set DB_PASSWORD= "senha_do_banco"
set BACKUP_DIR= "diretorio_onde_o_backup_sera_salvo"

REM retorna a data e hora local no formato(ano/mês/dia/hora/minuto/segundo)
for /f "tokens=2 delims==" %%I in ('"wmic os get localdatetime /value"') do set datetime=%%I
set DATE=%datetime:~0,4%-%datetime:~4,2%-%datetime:~6,2%
set TIME=%datetime:~8,2%-%datetime:~10,2%-%datetime:~12,2%

REM define o nome do arquivo de backup que será gerado, utilizando o diretório, nome do banco de dados, data e hora
set FILENAME=%BACKUP_DIR%\%DB_NAME%_%DATE%_%TIME%.sql

REM define a variável de ambiente PGPASSWORD com a senha do banco de dados PostgreSQL
set PGPASSWORD=%DB_PASSWORD%

REM executa o comando pg_dump para fazer o backup do banco de dados PostgreSQL
pg_dump -U %DB_USER% -h %DB_HOST% %DB_NAME% > "%FILENAME%"

REM remove backups antigos com mais de cinco dias
forfiles /p "%BACKUP_DIR%" /s /m *.sql /d -5 /c "cmd /c del @path"

@echo Backup criado em: %FILENAME% >> "%BACKUP_DIR%\backup.log"

set PGPASSWORD=
```

</OL>

<h3>Configurar o Agendador de Tarefas</h3>
<OL>
<LI>Clicar em Criar Tarefa Básica;</LI>
<LI>Colocar o nome da Tarefa;</LI>
<LI>Selecionar a Opção Diariamente;</LI>
<LI>Definir o Dia de início, a hora em que o backup será feito e a cada dia que a
ação será realizada;</LI>
<LI>Marcar a opção Iniciar um Programa;</LI>
<LI>Procurar e selecionar o Script do backup;</LI>
<LI>Clicar no botão Concluir.</LI>
</OL>

<h3>Configuração Adicional caso use Notebook</h3>
<OL>
<LI>Clicar com o botão direito na tarefa e em seguida Propriedades;</LI>
<LI>Ir para a aba Condições;</LI>
<LI>Desmarcar a opção “Iniciar a tarefa somente se o computador estiver ligado na
rede elétrica".
</OL>

<h2>Comando para realizar o backup</h2>
<p>psql -U usuario -d banco"<"caminho/arquivo.sql</p>
<p><i>observação: o uso de "" no código acima foi apenar para manter o sinal de menor, quando executar retirar as ""</i></p>