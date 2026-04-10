# 📚 Schema del Database – Libreria Online

## books
Contiene i libri disponibili nel catalogo.

| Colonna     | Tipo     | Descrizione |
|------------|----------|-------------|
| id         | integer  | Chiave primaria |
| title      | varchar  | Titolo del libro |
| author_id  | integer  | Chiave esterna → authors.id |
| year       | integer  | Anno di pubblicazione |
| stock      | integer  | Quantità disponibile |

**Relazioni**
- authors (1) —— (N) books

---

##  authors
Contiene gli autori dei libri.

| Colonna     | Tipo     | Descrizione |
|------------|----------|-------------|
| id         | integer  | Chiave primaria |
| name       | varchar  | Nome |
| surname    | varchar  | Cognome |
| editor_id  | integer  | Chiave esterna → editors.id |

**Relazioni**
- editors (1) —— (N) authors

---

##  editors
Rappresenta le case editrici.

| Colonna | Tipo    | Descrizione |
|-------|---------|-------------|
| id    | integer | Chiave primaria |
| name  | varchar | Nome editore |
| city  | varchar | Città |

---

##  users
Contiene gli utenti registrati.

| Colonna     | Tipo     | Descrizione |
|------------|----------|-------------|
| id         | integer  | Chiave primaria |
| name       | varchar  | Nome |
| surname    | varchar  | Cognome |
| email      | varchar  | Email |
| password   | varchar  | Password |
| birth      | datetime | Data di nascita |
| address_id | integer  | Chiave esterna → addresses.id |
| phone      | integer  | Telefono |

**Relazioni**
- addresses (1) —— (N) users

---

##  addresses
Contiene gli indirizzi di spedizione.

| Colonna | Tipo    | Descrizione |
|-------|---------|-------------|
| id    | integer | Chiave primaria |
| city  | varchar | Città |
| country | varchar | Stato |
| cap   | integer | CAP |

---

##  orders
Gestisce gli ordini effettuati dagli utenti.

| Colonna     | Tipo     | Descrizione |
|------------|----------|-------------|
| id         | integer  | Chiave primaria |
| book_id    | integer  | Chiave esterna → books.id |
| user_id    | integer  | Chiave esterna → users.id |
| address_id | integer  | Chiave esterna → addresses.id |
| date       | datetime | Data ordine |
| payment    | bool     | Pagamento effettuato |

**Relazioni**
- users (1) —— (N) orders  
- books (1) —— (N) orders  
- addresses (1) —— (N) orders  

---

##  Riepilogo Relazioni

- editors → authors → books  
- users → orders ← books  
- addresses → users  
- addresses → orders
