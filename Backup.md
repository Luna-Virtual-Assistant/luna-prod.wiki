# Backup automático do banco de dados do serviço do WhatsApp

## Criação do script de backup

Crie um arquivo `.sh` responsável pelo dumping do banco de dados e a criação do arquivo de backup:

```bash
# Configurações do banco de dados
DB_NAME="nome_do_banco"
DB_USER="usuario"
BACKUP_DIR="diretorio_para_armazenar_o_backup"
DATA=$(date +\%y-\%m-\%d_\%H-\%M)
BACKUP_FILE="$BACKUP_DIR/$DB_NAME-$DATA.sql"

# Executa o backup com pg_dump
export PGPASSWORD="senha"
pg_dump -U $DB_USER -F c -b -v -f $BACKUP_FILE $DB_NAME

# Remove backups antigos (matem apenas dos ultimo 7 dias)
find $BACKUP_DIR -type f -name "*.sql" -mtime +7 -exec rm {} \;

echo "Backup do banco de dados $DB_NAME realizado em $BACKUP_FILE" 
```
## Configuração do cron
### Para configurar o cron para realizar o backup automaticamente, siga os passos:

```bash
	crontab -e 
```

para abrir o editor do cron

em seguida, adicionando essa linha no fim do editor cron:
```bash 
(minuto) (hora) (dia-mes) (mes) (dia-da-semana) /caminho/para/backup.sh >> /caminho/para/log/backup.log 2>&1
```

Assim, podemos escolher o horário e data que o backup automático acontecerá e o arquivo de log que será gerado.
