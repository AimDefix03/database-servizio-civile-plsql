# Database del Servizio Civile

[![CI](https://github.com/AimDefix03/database-servizio-civile-plsql/actions/workflows/ci.yml/badge.svg)](https://github.com/AimDefix03/database-servizio-civile-plsql/actions/workflows/ci.yml)

Database Oracle per gestire enti, sedi, progetti e volontari del Servizio Civile: assegnazioni, presenze, permessi, malattie, formazione e monitoraggi.

L'ho progettato per l'esame di Basi di Dati e Laboratorio alla Parthenope. Dopo la consegna l'ho ripreso per aggiungere test, ruoli e controlli automatici.

Come è fatto e cosa ho corretto è nel [caso di studio](https://giovanni-de-filippo.vercel.app/progetti/database).

Le regole stanno nel database, in vincoli, trigger e procedure PL/SQL. Per esempio, chi supera i giorni di assenza consentiti decade in automatico, e la stessa giornata non si può registrare due volte.

## Provarlo

Serve Docker. Il comando avvia Oracle in locale, con utente `sc` e servizio `FREEPDB1`; la password è in `docker-compose.yml`.

```bash
docker compose up -d --wait
scripts/run-tests.sh
```

Su un Oracle già installato, dalla versione 12c:

```bash
sqlplus utente/password@//host:1521/servizio @install.sql
```

`@uninstall.sql` rimuove tutto.

## Un esempio

```sql
SET SERVEROUTPUT ON

-- Un volontario registra una giornata di servizio
EXEC inserisci_presenza(1, DATE '2025-07-01', 'SERVIZIO', 6, 0);
-- Presenza registrata con successo. ID registro: 1000

-- La seconda volta il database la rifiuta
EXEC inserisci_presenza(1, DATE '2025-07-01', 'SERVIZIO', 6, 0);
-- ORA-20146: Esiste già una presenza per questa assegnazione e questa data.
```

Le procedure non fanno `COMMIT`: lo decide chi le chiama. Altre interrogazioni sono in [esempi.sql](sql/07_queries/esempi.sql).

## Chi vede cosa

| Ruolo | Accesso |
|---|---|
| Amministratore | Tutte le tabelle e il registro delle modifiche |
| Operatore | I volontari con codice fiscale, email e telefono in parte nascosti |
| Volontario | Solo i propri dati, e può registrare solo le proprie presenze |

Ogni utente Oracle va collegato a una persona nella tabella `UTENTE_APPLICATIVO`, altrimenti non vede nulla:

```sql
INSERT INTO UTENTE_APPLICATIVO (username, tipo_utente, id_volontario)
VALUES ('MARIO_ROSSI', 'VOLONTARIO', 1);   -- username in maiuscolo
```

## Test

65 casi su vincoli, procedure e registro delle modifiche, più 49 sui permessi, eseguiti con utenti Oracle veri. Partono a ogni push, insieme al controllo che la documentazione corrisponda allo schema.

## Documentazione

- [Regole applicate dal database](docs/regole_di_business.md)
- [Dizionario dei dati](docs/dizionario_dati.md) e [diagramma delle tabelle](docs/diagramma_er.md), generati dal database
- [Relazione d'esame](docs/relazione.pdf): descrive la versione consegnata. L'ultima pagina riassume cosa è cambiato dopo
- [Changelog](CHANGELOG.md)

I dati di esempio sono inventati. Per usarlo con persone vere servirebbero altre misure, come la cifratura e una valutazione sulla privacy.

## Licenza

[MIT](LICENSE)
