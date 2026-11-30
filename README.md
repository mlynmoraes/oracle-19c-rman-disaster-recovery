# Backup e Recuperação com RMAN no Oracle Database 19c

Projeto de laboratório que simula uma das rotinas mais críticas de um DBA: **proteger os dados e recuperar o banco após a perda de um arquivo**. Ele usa o ambiente criado no Projeto 01 (Oracle 19c instalado em silent mode no Oracle Linux 8) e cobre a ativação do modo `ARCHIVELOG`, as políticas de retenção do RMAN, os backups incremental e comprimido e a recuperação completa de um datafile perdido (*media recovery*).

> **obs:** este é um ambiente de estudo. Nenhum dado, servidor ou configuração de produção foi utilizado.

---

## Objetivo

- Ativar o modo `ARCHIVELOG`, pré-requisito para backups a quente e recuperação completa.
- Configurar a política de retenção e o backup automático do control file e do SPFILE.
- Executar backups incremental nível 0 e full comprimido, incluindo os archive logs.
- Simular a perda física de um datafile e recuperá-lo com `RESTORE` e `RECOVER`.
- Validar a integridade do banco após a recuperação.

## Ambiente

| Item | Valor |
|---|---|
| Servidor | Oracle Linux 8 em VM (`ora-db2-lab`), criado conforme o Projeto 01 |
| Banco de dados | Oracle Database 19c Enterprise Edition, CDB `ORCL` com o PDB `PDB1` |
| Datafiles | `/u02/oradata/ORCL/` |
| Fast Recovery Area (FRA) | `/u03/fast_recovery_area/ORCL/` (limite de 20 GB) |
| Destino dos backups | Disco, dentro da FRA (`DEFAULT DEVICE TYPE TO DISK`) |
| Repositório do RMAN | Control file (sem recovery catalog) |

> **Obs:** em ambientes corporativos é comum que os datafiles fiquem em **Oracle ASM** e que o RMAN grave os backups em fita ou em armazenamento externo por meio de um gerenciador de mídia (canal `SBT_TAPE`). No laboratório, tudo usa file system e disco local, o que não muda a lógica de backup e recuperação.

## Conceitos usados neste projeto

|         Conceito     |           Resumo        |
|----------------------|-------------------------|
| `ARCHIVELOG`         | O banco arquiva os redo logs antes de reutilizá-los. Sem isso não há backup a quente nem recuperação até o último instante. |
| FRA                  | Área gerenciada pelo Oracle para backups, archive logs e outros arquivos de recuperação. |
| Backup set           | Formato de backup do RMAN, composto por uma ou mais *pieces*. |
| Incremental nível 0  | Cópia completa que serve de base para backups incrementais futuros. |
| Full                 | Cópia completa que **não** serve de base para incrementais. |
| Janela de recuperação (*recovery window*) | Período em que o RMAN garante poder restaurar o banco; backups mais antigos que o necessário passam a ser considerados obsoletos. |
| Media recovery       | Restauração de arquivos a partir de backup e aplicação dos redo/archive logs até o estado atual. |



```

```

## Sumário

1. [Parte 1 - Modo ARCHIVELOG](#parte-1---modo-archivelog)
2. [Parte 2 - Configuração do RMAN](#parte-2---configuração-do-rman)
3. [Parte 3 - Backups](#parte-3---backups)
4. [Parte 4 - Simulação de falha e recuperação](#parte-4---simulação-de-falha-e-recuperação)
5. [Parte 5 - Validação pós-recuperação](#parte-5---validação-pós-recuperação)
6. [Resumo técnico](#resumo-técnico)
7. [Mensagens de erro e diagnóstico](#mensagens-de-erro-e-diagnóstico)
8. [Próximos passos](#próximos-passos)

---

## Parte 1 - Modo ARCHIVELOG

Os comandos são executados como usuário `oracle`, conectado ao CDB (`CDB$ROOT`).

### 1.1 Verificar o modo atual

```bash
sqlplus / as sysdba
```

```sql
ARCHIVE LOG LIST;
```

Um banco recém-criado pelo `dbca` costuma estar em `No Archive Mode`.

### 1.2 Ativar o ARCHIVELOG (se necessário)

A mudança exige reiniciar a instância em modo `MOUNT`:

```sql
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
```

Como o estado do `PDB1` foi salvo no Projeto 01 (`SAVE STATE`), ele deve abrir junto com o CDB. Confirme com:

```sql
SELECT name, open_mode FROM v$pdbs;
```

### 1.3 Confirmar

```sql
ARCHIVE LOG LIST;
```

Resultado validado:

```
Database log mode              Archive Mode
Automatic archival             Enabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
```

O destino `USE_DB_RECOVERY_FILE_DEST` indica que os archive logs são gravados na FRA.

> **Em ambientes reais:** ativar o `ARCHIVELOG` exige uma parada do banco. Deve ser planejada em janela de manutenção.

---

## Parte 2 - Configuração do RMAN

### 2.1 Definir as políticas

```bash
rman target /
```

```
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 2 DAYS;
CONFIGURE CONTROLFILE AUTOBACKUP ON;
CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE DISK TO '%F';
```

| Comando | Efeito |
|---|---|
| `RETENTION POLICY ... RECOVERY WINDOW OF 2 DAYS` | Mantém os backups necessários para restaurar o banco em qualquer ponto dos últimos 2 dias |
| `CONTROLFILE AUTOBACKUP ON` | Faz backup automático do control file e do SPFILE a cada backup ou alteração estrutural |
| `AUTOBACKUP FORMAT ... '%F'` | Formato do nome do arquivo (é o padrão do RMAN; com a FRA configurada, o autobackup vai para ela) |

> **Obs:** 2 dias é um valor pequeno, adequado ao laboratório e ao espaço limitado da FRA (20 GB). Em produção, a janela é definida pelo SLA de recuperação e costuma ser de 7 a 30 dias. Os backups fora da janela só são removidos quando se executa `DELETE OBSOLETE`; a política apenas os marca como obsoletos.

### 2.2 Auditar as configurações ativas

```
SHOW ALL;
```

Principais parâmetros:

```
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 2 DAYS;
CONFIGURE DEFAULT DEVICE TYPE TO DISK;
CONFIGURE CONTROLFILE AUTOBACKUP ON;
CONFIGURE COMPRESSION ALGORITHM 'BASIC' AS OF RELEASE 'DEFAULT' OPTIMIZE FOR LOAD TRUE;
```

---

## Parte 3 - Backups

Foram gerados dois tipos de backup, ambos incluindo os archive logs.

### 3.1 Backup incremental nível 0

Base de referência para backups incrementais futuros:

```
BACKUP INCREMENTAL LEVEL 0 DATABASE PLUS ARCHIVELOG;
```

### 3.2 Backup full comprimido

Reduz o espaço ocupado em disco:

```
BACKUP AS COMPRESSED BACKUPSET FULL DATABASE PLUS ARCHIVELOG;
```

Como o RMAN foi conectado ao CDB, o backup inclui o `CDB$ROOT`, o `PDB$SEED` e o `PDB1`.

### 3.3 Listar e verificar

```
LIST BACKUP;
LIST BACKUP OF DATAFILE 7;
```

Evidências registradas no control file:

| Backup set | Tipo | Tamanho | Comprimido | Status | Local |
|---|---|---|---|---|---|
| BS Key 2 | Incremental nível 0 | 1.22 GB | Não | `AVAILABLE` | `/u03/fast_recovery_area/ORCL/backupset/` |
| BS Key 8 | Full | 297.30 MB | Sim | `AVAILABLE` | FRA |

A diferença (1.22 GB contra 297.30 MB) mostra, em ordem de grandeza, o ganho de espaço com a compressão.

### 3.4 Acompanhar o espaço da FRA

Cada backup consome espaço da FRA (20 GB neste laboratório). Vale acompanhar:

```sql
SELECT file_type, percent_space_used, number_of_files
FROM   v$recovery_area_usage;
```

> **Boa prática:** `BACKUP ... PLUS ARCHIVELOG` mantém os archive logs no disco. Em rotinas reais, usa-se `DELETE INPUT` ou `DELETE ARCHIVELOG ALL BACKED UP 1 TIMES TO DEVICE TYPE DISK;` para evitar que a FRA encha.

---

## Parte 4 - Simulação de falha e recuperação

### 4.1 Cenário

Perda física do **datafile 7** (`/u02/oradata/ORCL/users01.dbf`), da tablespace `USERS` do `CDB$ROOT`.

Antes de simular, confirme o arquivo:

```sql
SELECT file#, name FROM v$datafile WHERE file# = 7;
```

### 4.2 Provocar a falha

Com o banco desligado, o arquivo é removido no sistema operacional e o banco é iniciado:

```sql
SHUTDOWN IMMEDIATE;
```

```bash
# simulação da perda física do datafile
rm /u02/oradata/ORCL/users01.dbf
```
<!-- CONFIRMAR: comando efetivamente usado para remover/mover o arquivo -->

```sql
STARTUP;
```

O Oracle monta o banco, mas interrompe a abertura:

```
Database mounted.
ORA-01157: cannot identify/lock data file 7 - see DBWR trace file
ORA-01110: data file 7: '/u02/oradata/ORCL/users01.dbf'
```

Neste ponto o banco está em `MOUNTED` e **toda a base está indisponível** até a recuperação (a falha foi provocada com o banco desligado, por isso ele não consegue abrir).

### 4.3 Recuperação

Com o banco em `MOUNT`, conecte ao RMAN:

```bash
rman target /
```

**1. Isolar o datafile afetado**

```
SQL 'ALTER DATABASE DATAFILE 7 OFFLINE';
```

**2. Restaurar o arquivo a partir do backup**

```
RESTORE DATAFILE 7;
```

**3. Aplicar os logs de transação**

```
RECOVER DATAFILE 7;
```

Saída esperada: `media recovery complete`.

**4. Recolocar o datafile online e abrir o banco**

```
SQL 'ALTER DATABASE DATAFILE 7 ONLINE';
SQL 'ALTER DATABASE OPEN';
```

### 4.4 Variação para reduzir a indisponibilidade

A sequência acima abre o banco apenas no fim. Como o datafile 7 não pertence ao `SYSTEM` nem ao `UNDO`, é possível abrir o banco logo após colocar o arquivo `OFFLINE`, e restaurar e recuperar com o restante da base já disponível:

```
SQL 'ALTER DATABASE DATAFILE 7 OFFLINE';
SQL 'ALTER DATABASE OPEN';
RESTORE DATAFILE 7;
RECOVER DATAFILE 7;
SQL 'ALTER DATABASE DATAFILE 7 ONLINE';
```

Nesse fluxo, apenas a tablespace `USERS` fica indisponível durante a recuperação. É a abordagem mais próxima do que se faz em produção.

---

## Parte 5 - Validação pós-recuperação

### 5.1 Validação física de blocos no RMAN

```
VALIDATE DATAFILE 7;
```

O resultado deve mostrar **0 blocos corrompidos** (`Marked Corrupt = 0`).

### 5.2 Estado do banco e do datafile no SQL*Plus

```sql
sqlplus / as sysdba

SELECT instance_name, status FROM v$instance;
SELECT name, open_mode, database_role FROM v$database;
SELECT name, open_mode FROM v$pdbs;
SELECT file#, name, status, enabled FROM v$datafile WHERE file# = 7;
```

| Verificação | Esperado |
|---|---|
| Instância | `OPEN` |
| Banco | `READ WRITE`, `PRIMARY` |
| `PDB1` | `READ WRITE` |
| Datafile 7 | `ONLINE`, `READ WRITE` |

### 5.3 Teste de escrita na tablespace USERS

```sql
CREATE TABLE teste_rec_rman (id NUMBER) TABLESPACE users;
INSERT INTO teste_rec_rman VALUES (1);
COMMIT;
DROP TABLE teste_rec_rman PURGE;
```

> **Obs:** este teste, feito como `SYS`, serve apenas para confirmar que a tablespace voltou a aceitar escrita, e a tabela é removida em seguida. Em ambientes reais, evite criar objetos no schema `SYS`.




## Resumo técnico

| Etapa | Ferramenta | Comando principal | Objetivo |
|---|---|---|---|
| Diagnóstico | SQL*Plus | `ARCHIVE LOG LIST;` / `v$datafile` | Validar o modo archive e identificar o datafile indisponível (`ORA-01157`) |
| Política | RMAN | `CONFIGURE RETENTION POLICY ...` | Retenção de 2 dias e autobackup do control file |
| Backup | RMAN | `BACKUP AS COMPRESSED BACKUPSET ...` | Cópias de segurança otimizadas para recuperação |
| Isolamento | RMAN / SQL | `ALTER DATABASE DATAFILE 7 OFFLINE;` | Tratar o arquivo de forma isolada |
| Recuperação | RMAN | `RESTORE` + `RECOVER DATAFILE 7;` | Restaurar o arquivo e aplicar as transações |
| Validação | RMAN / SQL | `VALIDATE DATAFILE 7;` | Atestar a integridade dos blocos e o acesso `READ WRITE` |

## Mensagens de erro e diagnóstico

Os erros abaixo foram **provocados de propósito** na simulação e servem de guia de diagnóstico.

| Erro | Significado | Ação |
|---|---|---|
| `ORA-01157: cannot identify/lock data file 7` | O Oracle não encontra ou não consegue bloquear o arquivo | Verificar o arquivo no sistema operacional e restaurá-lo a partir do backup |
| `ORA-01110: data file 7: '...'` | Indica **qual** arquivo está com problema (acompanha o `ORA-01157`) | Usar o número e o caminho para o `RESTORE` |

<!-- Se houve outros problemas reais durante o projeto, registrar aqui: sintoma, causa e solução, como no Projeto 01 -->


## Próximos passos

**Melhorias que serão feitas**

- [ ] Executar `CROSSCHECK BACKUP;` e `DELETE OBSOLETE;` para aplicar a política de retenção
- [ ] Fazer um backup incremental nível 1 e testar a recuperação com ele
- [ ] Testar a validação de restauração: `RESTORE DATABASE VALIDATE;`
- [ ] Repetir o teste com a perda de um datafile do `PDB1`
- [ ] Testar a recuperação até um ponto no tempo (*point-in-time recovery*)
- [ ] Testar a perda do control file, usando o autobackup





## Referências

- Documentação oficial do Oracle Database 19c: *Backup and Recovery User's Guide*
- Projeto 01: instalação do Oracle 19c em silent mode no Oracle Linux 8

---

*Projeto de estudo realizado em ambiente de laboratório.*
