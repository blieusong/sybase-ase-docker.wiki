My own cheatsheet.

## Increasing Master Device's Size

```sql
disk resize name = 'master', size = 13312
```

## Increasing Master Database's Size
```sql
alter database master on master=78
```

## Identity Gaps / Burning Factor
### Global (Burning Factor)
To set it to 0.1% of all available identity numbers of each table, use following formula:

    0.001*10^7 = 10000

and then run:
```sql
sp_configure 'identity burning set factor' 10000
```

### On A Specific Table
To have ASE allocate identity numbers by batches of 20000:
```sql
CREATE TABLE xxx (
    ...
) WITH identity_gap = 20000
```

## Activate Bulk Copy
```sql
sp_dboption '<database_name>', 'select into/bulkcopy', true
go
```

## Changing the charset 
### to UTF-8
From the command line
```console
$ charset -Usa -Psybase -SDB_TEST binary.srt utf8
```

Then in SQL
```sql
sp_configure 'default character set', 190
go
sp_configure 'default sortorder id', 50
go
```
Restart the server once. It applies the change and shutdown. Start it again.

### back to ISO-8859-1
```sql
sp_configure 'default character set', 1
go
sp_configure 'default sortorder id', 50
go
```
Restart the server once. It applies the change and shutdown. Start it again.
