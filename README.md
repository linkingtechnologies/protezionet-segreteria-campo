# ProtezioNET – Segreteria di campo

**ProtezioNET – Segreteria di campo** è un software pensato per gestire in modo semplice e flessibile le informazioni necessarie al funzionamento di una segreteria di campo o di una sala operativa di Protezione Civile.

---

## Indice

1. [Utilizzo in locale](#1-utilizzo-in-locale)
2. [Installazione su server remoto (PHP/MySQL)](#2-installazione-su-server-remoto-phpmysql)

---

# 1. Utilizzo in locale

Il programma può essere eseguito direttamente in locale, senza la necessità di connessione Internet.

La documentazione aggiornata ed i riferimenti per il download del software è disponibile su:

👉 **https://help.protezionet.it/**

---

# 2. Installazione su server remoto (PHP/MySQL)

Requisiti del server:

- PHP 8.3
- un database MySQL, con un utente che possa creare, modificare ed eliminare tabelle
- **HTTPS**: senza, password e dati di accesso viaggiano in chiaro

## 2.1 Ottenere il pacchetto

### Opzione A - Scaricare da GitHub

Nella sezione *Release* del repository GitHub:

**https://github.com/linkingtechnologies/protezionet-segreteria-campo/releases**

È disponibile tra gli asset delle Release un file ZIP precompilato, ad esempio:

```
segreteriacampo-remote-YYYY-MM-DD.zip
```

> ⚠️ Le release fino alla 2026.10.31 compresa non contengono le correzioni di sicurezza di dicembre 2026. Usare una release successiva oppure generare il pacchetto in locale.

### Opzione B - Generare il pacchetto in locale

Serve un ambiente Linux o Windows con WSL, con `git`, `wget`, `unzip`, `zip`, `tar`, `sed` e `jq` installati.

```sh
git clone https://github.com/linkingtechnologies/peichp.git
cd peichp/
chmod +x *.sh
./build-remote-segreteria-campo.sh
```

Il risultato è `segreteriacampo-remote-YYYY-MM-DD.zip` se generato con WSL, `segreteriacampo-remote-YYYY-MM-DD.tar.gz` se generato su Linux.

---

## 2.2 Preparazione dei file in locale

Estrarre l'archivio.

Struttura prevista:

```
app/
camila/
lib/
vendor/
cli.php
index.php
```

Configurare il collegamento al database modificando il file:

```
app/segreteriacampo/var/database-config.inc.php
```

Sostituire la stringa di esempio:

```
mysql://utente:password@host:porta/nome_database
```

con i dati del proprio database MySQL. Nei pacchetti che non contengono `database-config.inc.php` (release fino alla 2026.10.31) la stringa si trova in `app/segreteriacampo/var/1270014001.inc.php`.

### Autenticazione su una tabella esterna (facoltativo)

Se utenti e password stanno in un altro database, nel file `app/segreteriacampo/var/1270014001.inc.php` sostituire

```php
define('CAMILA_AUTH_DSN', $dsn);
```

con la stringa di connessione di quel database:

```php
define('CAMILA_AUTH_DSN', 'mysql://utente:password@host:porta/database_utenti');
```

Se anche la tabella ha un nome diverso da quella dell'applicazione, aggiungere:

```php
define('CAMILA_AUTH_TABLE_USERS', 'nome_tabella');
```

La tabella esterna deve avere le colonne `id`, `username`, `password`, `grp`, `level`, `visibility_type`, `preferences`, `session_id` e da `attrib_01` a `attrib_15`, con le password cifrate dalla funzione PHP `password_hash`. Chi accede deve esistere, con lo stesso nome utente, **anche nella tabella utenti dell'applicazione**.

---

## 2.3 Trasferimento dei file sul server

È possibile trasferire i file tramite un client SFTP come **FileZilla**. Preferire SFTP a FTP, che trasmette la password in chiaro.

### Esempio con FileZilla

1. Aprire **FileZilla**
2. Inserire nella barra superiore:
   - **Host:** `sftp://server.example.com`
   - **Nome utente:** username
   - **Password:** password
   - **Porta:** `22`
3. Cliccare **Connessione rapida**
4. Nel pannello sinistro aprire la cartella in cui è stato estratto l'archivio
5. Nel pannello destro aprire la root web, ad esempio:
   ```
   /var/www/
   ```
6. Selezionare tutti i file a sinistra, compresi quelli nascosti (`.htaccess`), e trascinarli a destra
7. Attendere il completamento del trasferimento

Se non si ha accesso SSH al server, i file `cli.php` (nella cartella principale e in `app/segreteriacampo/`) non servono e si possono eliminare.

---

## 2.4 Impostazione dei permessi

La cartella `app/segreteriacampo/var`, con le sue sottocartelle, deve essere scrivibile dall'utente con cui gira il server web (ad esempio `www-data`).

Evitare il permesso `777`, che consente la scrittura a qualsiasi utente del server. Quando è possibile, assegnare la cartella all'utente del server web e usare `750` per le cartelle e `640` per i file. Su un hosting condiviso i permessi predefiniti sono spesso già sufficienti.

---

## 2.5 Protezione della cartella `var`

La cartella `var` contiene dati, allegati e log, che non devono essere scaricabili dal web.

- **Apache:** la protezione è affidata ai file `.htaccess` inclusi nel pacchetto. Verificare che il server li applichi (`AllowOverride`).
- **Nginx:** i file `.htaccess` vengono ignorati. Aggiungere alla configurazione, **prima** del blocco che esegue i file PHP:

  ```nginx
  location ~ "/app/[^/]+/var(-[0-9a-f]{32})?/" {
      deny all;
  }
  ```

Per verificare, aprire `https://www.example.com/app/segreteriacampo/var/log/`: il server deve rispondere con un errore di accesso negato.

---

## 2.6 Inizializzazione dell'applicazione

> ⚠️ `install.php` non richiede alcun accesso e **ricrea le tabelle del database, cancellando i dati presenti**. Eseguirlo una sola volta, su un database vuoto, ed eliminarlo subito dopo.

Aprire nel browser:

```
https://www.example.com/app/segreteriacampo/install.php
```

Non c'è una procedura guidata: l'inizializzazione parte appena si apre la pagina, che può restare vuota. Attendere che il caricamento sia terminato e non ricaricarla.

---

## 2.7 Rimozione del file di installazione

Finché `install.php` è sul server, chiunque conosca l'indirizzo può azzerare l'applicazione.

### Rimozione tramite FileZilla

1. Nel pannello destro aprire:
   ```
   app/segreteriacampo/
   ```
2. Individuare il file:
   ```
   install.php
   ```
3. Clic destro → **Elimina**
4. Confermare

---

## 2.8 Primo accesso

👉 **https://www.example.com/app/segreteriacampo**

L'installazione crea due utenti, `admin1` (amministratore) e `oper1` (operatore), con password predefinite uguali in tutte le installazioni.

**Cambiare subito entrambe le password**, oppure eliminare l'utente che non serve, prima di inserire dati reali.

---

# Guida all'utilizzo

La guida completa all'utilizzo dell'applicazione è disponibile su:

👉 **https://help.protezionet.it**
