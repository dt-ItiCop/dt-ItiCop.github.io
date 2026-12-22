# dt-ItiCop.github.io

Repository GitHub Pages configurato per ospitare la chiave pubblica (**Virtual Key**) richiesta dalle **Tesla Fleet API** al percorso:

```text
https://dt-iticop.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

> **Nota sul file `.nojekyll`**: è presente un file vuoto `.nojekyll` nella root per impedire a GitHub Pages (Jekyll) di ignorare la cartella `.well-known/`.

## 1. Carica la chiave pubblica

Copia il tuo file **`com.tesla.3p.public-key.pem`** (formato PEM, curva `prime256v1`) nella cartella:

```text
.well-known/appspecific/com.tesla.3p.public-key.pem
```

Se devi ancora generare la coppia di chiavi con OpenSSL (esegui **fuori** da questa repository, così la chiave privata resta al sicuro):

```powershell
# Esegui in una cartella privata locale, NON dentro questa repository
openssl ecparam -name prime256v1 -genkey -noout -out private-key.pem
openssl ec -in private-key.pem -pubout -out com.tesla.3p.public-key.pem
```

Copia poi **solo** `com.tesla.3p.public-key.pem` in `.well-known/appspecific/com.tesla.3p.public-key.pem`.

> **Attenzione**: non caricare mai `private-key.pem` in questa repository pubblica! Il file `.gitignore` blocca già automaticamente i nomi di file più comuni delle chiavi private.

## 2. Crea il repository su GitHub e fai push

1. Vai su [github.com/new](https://github.com/new) e crea un nuovo repository **pubblico** chiamato esattamente:
   ```text
   dt-ItiCop.github.io
   ```
   (lascialo vuoto, senza inizializzarlo con README o `.gitignore`).
2. Da terminale, dentro questa cartella:
   ```powershell
   git add .
   git commit -m "Configura GitHub Pages per chiave pubblica Tesla Fleet API"
   git push -u origin main
   ```
   *(Se non hai ancora configurato identità Git, imposta prima `git config --global user.name "Tuo Nome"` e `git config --global user.email "tua@email.com"`.)*

## 3. Verifica GitHub Pages

1. Su GitHub apri **Settings → Pages** e verifica che la sorgente sia **Deploy from a branch** → branch `main`, cartella `/ (root)`.
2. Dopo 1–2 minuti verifica nel browser o con PowerShell:
   ```powershell
   Invoke-WebRequest -Uri "https://dt-iticop.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem"
   ```
   Deve restituire **HTTP 200** con contenuto che inizia per `-----BEGIN PUBLIC KEY-----`.

## 4. Usa il dominio su Tesla Developer Portal e FleetControl

- **Allowed Origin / Dominio chiave**: `https://dt-iticop.github.io` (dominio: `dt-iticop.github.io`)
- **Link pairing Virtual Key**: `https://tesla.com/_ak/dt-iticop.github.io`
