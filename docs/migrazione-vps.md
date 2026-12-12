# Migrazione BarberShop: Ionos → VPS Oracle (Docker) con CI/CD

**Obiettivo**: `git push` su `main` → build automatica su GitHub Actions → immagine su ghcr.io → Watchtower aggiorna il container sulla VPS. Niente più build e rsync a mano.

```
push main → GitHub Actions (build arm64) → ghcr.io → Watchtower (~3 min) → container riavviato (migrate + optimize) → notifica Gotify
```

**Decisioni prese**
- Deploy pull-based con **Watchtower** (già presente sulla VPS), non SSH da GitHub Actions
- Immagine base **`serversideup/php`** (PHP-FPM + Nginx, automazioni Laravel all'avvio)
- MySQL 8 in un container dedicato, **senza** label Watchtower
- Prima su sottodominio di test, poi switch DNS di `barber-style.com`
- Uscita completa da Ionos: dominio + DNS su Cloudflare, email via Resend + Cloudflare Email Routing

**Stima**: 15–20 ore (~2 settimane a 10 h/settimana)

> **▶ Dove siamo (12/12)**: ✅ **Migrazione completata il 12/12** — `barber-style.com` gira sulla VPS (Docker + CI/CD), dominio e DNS su Cloudflare, email in uscita via Resend e in arrivo via Cloudflare Email Routing. **Ionos dismesso**: app e DB cancellati, contratto disdetto.
> **Prossimo passo**: lunedì 14/12 verificare in Oracle che esista il primo backup settimanale del boot volume (dimensione e costo). Poi solo i punti opzionali della Fase 8.

---

## Fase 0 — Verifiche preliminari

- [x] Architettura VPS: `aarch64` ✔ (PC locale `x86_64`: i test locali girano su amd64, l'immagine arm64 la fa solo GitHub Actions)
- [x] Piano Oracle: **Pay As You Go** ✔ → nessun recupero delle istanze inattive. Le risorse Always Free restano gratuite, ma oltre i limiti si paga → impostare un **budget alert** in Billing
- [x] Docker sulla VPS: 29.9.1, Compose v5.6.0 ✔
- [x] Sicurezza SSH lato server: password e keyboard-interactive disattivati, root solo con chiave ✔
- [x] Passphrase sulla chiave privata locale ✔ (salvata su Bitwarden)
- [x] Ionos: `mysqldump` disponibile (`/usr/bin/mysqldump`) ✔ — SSH Ionos: `ssh ionos` (con password)
- [x] Ionos gestisce **dominio + DNS + casella email**: registrar IONOS SE (scadenza **03/02/2027**), nameserver `ui-dns.*`, invio via `smtp.ionos.it` con casella `@barber-style.com`
  - Record attuali (verificati il 29/11; il controllo del 27/11 che diceva "niente MX/SPF/DMARC/www" era **sbagliato**, dig con `+short` restituiva vuoto): A/AAAA `@` e `www` → Ionos, MX `mx00`/`mx01.ionos.it`, SPF `include:_spf-eu.ionos.com`, `_dmarc` → `dmarc.ionos.it`, `autodiscover` e `_domainconnect` → Ionos. La casella **riceve** posta
  - Dal pannello: dominio e casella `barbershop@barber-style.com` (Mail Basic, 1 di 2) sono **dentro il contratto Spazio web** (dominio "aggiuntivo", rinnovo automatico) → disdire il contratto = perdere dominio ed email
  - ✅ **Deciso: uscire del tutto da Ionos** (vedi Fasi 4–7)
- [x] DNS del laboratorio: `lorenzo99.abrdns.com` è su **ClouDNS Free** (`ns71.cloudns.net`), che concede 1 sola zona → resta lì così com'è

## Fase 1 — Dockerfile in locale (repo BarberShop)

Branch: `feat/docker-deploy`

- [x] `.dockerignore` (escludere `.env*`, `node_modules`, `vendor`, `public/build`, `storage/logs`, `.git`)
- [x] `Dockerfile` multi-stage
  - [x] stage Composer → `vendor` (`--no-dev`)
  - [x] stage Node → `npm ci && npm run build` (serve `vendor`: `tsconfig` punta `ziggy-js` in `vendor/tightenco/ziggy`); `VITE_*` come build args
  - [x] stage finale `serversideup/php:8.4-fpm-nginx` + estensione GD (WebP supportato ✔)
  - [x] automazioni all'avvio (`AUTORUN_ENABLED=true`): `storage:link`, `migrate --force`, `optimize`
- [x] `trustProxies` in `bootstrap/app.php` (solo `X-Forwarded-Proto`, l'IP reale lo gestisce Nginx con `TRUSTED_PROXY=local`)
- [x] `docker build` + `docker run` in locale con MySQL di test → migration ok, `/up` 200, registrazione e upload foto ok (OAuth non testabile in locale)
- [x] Commit

## Fase 2 — Pipeline GitHub Actions

- [x] `.github/workflows/docker.yml`: su PR verso `main` solo build (verifica), su push a `main` build + push
- [x] Controllo tipi: già incluso, `npm run build` = `tsc && vite build` dentro il Dockerfile → se `tsc` fallisce l'immagine non nasce
- [ ] ~~ESLint nella pipeline~~ → rimandato: oggi 1037 errori (1026 di formattazione Prettier, auto-fixabili). Da sistemare in un branch a parte, poi aggiungere il job
- [x] Build `linux/arm64` su runner `ubuntu-24.04-arm` (gratis per repo pubblici), push su `ghcr.io/lorenzo-lesage/barbershop` con tag `latest` + `sha-xxxxxxx` (~1m40s a run)
- [x] `VITE_*`: per ora basta il default `VITE_APP_NAME=BarberShop` nel Dockerfile
- [x] PR #1 aperta → run verde
- [x] Merge → immagine pubblicata: `latest` + `sha-1e3aae2`
- [x] Package **Public** (già di default, ereditato dal repo pubblico: pull anonimo del manifest → 200). Watchtower la scarica senza credenziali; contiene solo codice già pubblico, nessun segreto

## Fase 3 — Stack sulla VPS (repo Oracle-VM-Docker)

- [x] `docker/barbershop/docker-compose.yml`: `app` (label Watchtower, reti `reverse-proxy` + `barbershop_stack`) + `mysql` 8.4 (solo rete privata, healthcheck, niente label)
- [x] Target `barbershop` nel `Makefile` (+ fix parentesi mancanti in glances/passbolt/n8n)
- [x] `.env` di produzione **solo sulla VPS** (`chmod 600`), `docker/*/.env` in `.gitignore`. Utente DB dedicato `barbershop`, root casuale. Password salvata su Bitwarden
- [x] CNAME `barbershop` → `vps.lorenzo99.abrdns.com`
- [x] Proxy host NPM `barbershop.lorenzo99.abrdns.com` → `http://barbershop:8080`, Let's Encrypt (scade 25/02/2027, rinnovo automatico NPM), Force SSL
- [x] Raggiungibile: `/up` 200, HTTP → 301 HTTPS, asset generati in `https://` (trustProxies ok)
- [x] Test da browser sul sottodominio: registrazione + login email/password ✔ (OAuth Google qui fallisce per design: la callback punta a `barber-style.com`)
- [x] Upload foto sul sottodominio: file presente nel volume `barbershop_storage` ✔
- [x] Test del ciclo completo: `gh workflow run docker.yml` → immagine nuova → Watchtower (controllo ogni 3 min) ricrea solo `barbershop` → notifica Gotify ✔

**Rollback**: nel compose sostituire `:latest` con `:sha-<commit>` di una versione buona, poi `make barbershop`. Tornare a `:latest` quando il fix è su main.

## Uscita da Ionos — decisioni (27/11)

| Cosa | Dove | Note |
|---|---|---|
| Dominio `barber-style.com` | **Cloudflare Registrar** | prezzo di costo, privacy WHOIS inclusa |
| DNS `barber-style.com` | **Cloudflare** (Free) | record del sito in **DNS only** (nuvola grigia), non Proxied |
| Email in arrivo `barbershop@` | **Cloudflare Email Routing** → Gmail personale | solo inoltro, nessuna casella |
| Email inviate dall'app | **Resend** via SMTP | cambia solo il `.env`; SPF + DKIM + DMARC |
| DNS laboratorio `lorenzo99.abrdns.com` | resta su **ClouDNS** | |

Scartati: ClouDNS anche per `barber-style.com` (servirebbe Premium S, ~35 $/anno, per la 2ª zona); Google Cloud DNS / OCI DNS (solo DNS, niente registrar né inoltro posta; DNS e server sullo stesso fornitore = singolo punto di rottura); mail server sulla VPS (porta 25 bloccata da Oracle, reputazione IP cloud).

**Ordine**: DNS → invio email (Resend) → app → posta in arrivo (Email Routing) + trasferimento dominio → disdetta. ⏰ Trasferimento **prima del 03/02/2027** (scadenza dominio). Controllare subito il **preavviso di disdetta** del contratto Ionos.

## Fase 4 — DNS su Cloudflare (dominio ancora registrato su Ionos)

- [x] Account Cloudflare, aggiunta del sito `barber-style.com` (piano Free)
- [x] Dominio collegato a Cloudflare (Connect), scansione: 2 A, 2 AAAA, 3 CNAME, 2 MX, 1 TXT
- [x] Tutti i record in **DNS only** (la scansione li mette "Con proxy")
- [x] Confronto con il pannello DNS di Ionos (14 record): mancano su Cloudflare i 3 DKIM e `_dep_ws_mutex`
- [x] Aggiunti su Cloudflare (Solo DNS): CNAME `s1-ionos._domainkey` → `s1.dkim.ionos.com`, `s2-ionos._domainkey` → `s2.dkim.ionos.com`, `s42582890._domainkey` → `s42582890.dkim.ionos.com`
- [x] `_dep_ws_mutex` (TXT interno del webhosting Ionos) → non serve, non copiato
- [x] DNSSEC su Ionos: non attivo (è una funzione a pagamento di "DNS Pro") → nulla da disattivare
- [x] Nameserver assegnati: `major.ns.cloudflare.com`, `megan.ns.cloudflare.com`
- [x] Verifica "a secco" interrogando direttamente i NS Cloudflare: tutti i 13 record identici a Ionos ✔
- [x] Ionos: nameserver personalizzati → `major.ns.cloudflare.com` + `megan.ns.cloudflare.com` (29/11, 13:02). Registro `.com` aggiornato in pochi minuti, 1.1.1.1 e 8.8.8.8 già su Cloudflare. Nota Ionos: dopo la propagazione la sua zona DNS viene disattivata (ok, Cloudflare ha gli stessi record)
- [x] Sito ok (HTTPS 200 subito dopo il cambio), posta in arrivo ok, email dell'app consegnata con SPF/DKIM/DMARC tutti **PASS**
- [x] Cloudflare segnala il dominio "Active" (email di conferma)
- ⚠️ L'email dell'app (reset password) finisce **in spam** nonostante i PASS → problema di reputazione/contenuto, non di DNS. Non segnarla "Non spam" (falserebbe i test successivi); diagnosi con mail-tester.com, soluzione attesa con Resend (Fase 5)

## Fase 5 — Email

- [x] Prima di toccare gli MX: esportare/salvare le email già presenti nella casella Ionos, se servono ✔ (casella vuota)
- [x] Cloudflare Email Routing: `barbershop@barber-style.com` → Gmail (sostituisce MX/SPF Ionos con quelli di routing; poi eliminare `autodiscover`, `_domainconnect` e il `_dmarc` di Ionos) ✔ (12/12, vedi Fase 7)
- [x] Resend: account, dominio `barber-style.com` (radice, mittente resta `barbershop@`), regione **eu-west-1**
- [x] Record su Cloudflare (Solo DNS), verificati sui NS: TXT `resend._domainkey` (chiave completa, 218 car.), CNAME `rsend` → `rsend-euw1.forge.rmta.net`, CNAME `send` → `send.forge.rmta.net`. Non toccano MX/SPF di Ionos sulla radice
- [x] Resend: dominio "Verified" (la verifica parte solo cliccando "Verify DNS Records"; finché non è verificato la chiave API si può limitare solo ad "All domains")
- [x] Chiave API **Sending access** → Bitwarden
- [x] Record DMARC (`_dmarc`), inizialmente `p=none` ✔ (12/12: TXT proprio, vedi Fase 7)
- [x] `.env` VPS: `MAIL_HOST=smtp.resend.com`, `MAIL_USERNAME=resend`, `MAIL_PASSWORD=<chiave>` (porta 587, mittente invariato) → `up -d --force-recreate app` → `config('mail.mailers.smtp.host')` = `smtp.resend.com` ✔
- [x] Click tracking di Resend spento (il link di reset va diretto al sito) ✔
- [ ] Test Gmail "pulita" (account mai contattato prima): reset password dal sito di test → **in spam** ✗ (29/11). Da ripetere con link a `barber-style.com`
- [ ] Email "New barber request" alla Gmail admin → in spam: storico negativo di quella casella + contenuto da phishing (vedi Fase 8). Sulla casella admin è legittimo segnare "Non spam" e aggiungere il mittente ai contatti
- [x] Test: email inviata a `barbershop@` arriva su Gmail (dopo Email Routing) ✔ (12/12)
- [x] Baseline mail-tester con SMTP Ionos (dal sito di test VPS, 29/11): **4,7/10**. Dettaglio: SPF/DKIM/DMARC ok; −5,0 da `URIBL_DBL_BOTNETCC` + `URIBL_DBL_PHISH` + `URIBL_RED` per il link a **abrdns.com** (dominio del test, non della produzione); −0,5 IP Ionos in **BACKSCATTERER**
- [x] Stesso test dopo Resend (`.env` VPS: `MAIL_HOST=smtp.resend.com`, `MAIL_USERNAME=resend`, chiave API come password, porta 587): **10/10** ✔

## Fase 6 — Migrazione dell'app

> Priorità (30/11): **non rompere niente**. Lo spam passa in secondo piano. Ionos resta intatto fino alla fine → rollback sempre possibile.
> Email che l'app manda: solo reset password (richiesto dall'utente) e "New barber request" all'admin. `BarberApproved` è solo notifica in database → la prova generale con dati veri non scrive a nessun utente.

**6A — Preparazione (nessun impatto sulla produzione)**
- [x] Ionos: DB su `db5019545890.hosting-data.io:3306` (host esterno al webspace); `APP_KEY` Ionos = `.env.production` = VPS (hash `4086cdf4871d`) ✔ → sessioni valide dopo lo switch
- [x] Ionos: foto `storage/app/public` = 26 MB
- [x] Cloudflare: token API `npm-dns-barber-style` — solo **DNS Modifica** su `barber-style.com`, filtro IP `84.8.253.164`, nessuna scadenza → Bitwarden ✔ (se cambia l'IP della VPS, aggiornare il filtro o il rinnovo del certificato fallisce)

**6B — Prova generale sul sottodominio di test (nessun impatto)**
- [x] `mysqldump` da Ionos → import nel MySQL della VPS: 15 tabelle, **14 utenti, 6 saloni, 115 appuntamenti**, "Nothing to migrate" all'avvio ✔
- [x] Foto Ionos (26 MB) → volume `barbershop_storage`, servite correttamente (`/storage/...webp` → 200) ✔

<details><summary>Comandi usati (da riusare per il dump finale della 6D)</summary>

```bash
# Ionos (~/barbershop_app) — la password DB contiene " $ % & → farsela dare da Laravel
MYSQL_PWD="$(php artisan tinker --execute='echo config("database.connections.mysql.password");')" \
mysqldump -h db5019545890.hosting-data.io -u dbu3948794 \
  --single-transaction --no-tablespaces --default-character-set=utf8mb4 \
  dbs15269762 | gzip > ~/barbershop_dump.sql.gz

# PC
cd ~/barbershop-migrazione
scp ionos:barbershop_dump.sql.gz .
ssh ionos 'tar czf - -C ~/barbershop_app/storage/app public' > foto.tar.gz
scp barbershop_dump.sql.gz foto.tar.gz ubuntu@84.8.253.164:

# VPS — il dump è di mysqldump MariaDB: la 1ª riga "sandbox mode" va tolta per il client MySQL
docker stop barbershop
zcat ~/barbershop_dump.sql.gz | sed '1{/enable the sandbox mode/d}' \
  | docker exec -i barbershop-mysql sh -c 'exec mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"'
docker run --rm -v barbershop_storage:/data -v ~/:/backup:ro alpine \
  sh -c 'rm -rf /data/* && tar xzf /backup/foto.tar.gz -C /data --strip-components=1 && chown -R 33:33 /data'
docker start barbershop
```
</details>

- [x] Verifica sul sottodominio con dati veri: saloni e foto ok; login con account reale (creato con Google) tramite reset password → email via Resend ricevuta, accesso ok ✔ (la password impostata vale solo sul DB di test, sovrascritto dal dump finale)
- [x] Pulizia: cancellare dump e foto da PC (`~/barbershop-migrazione`), VPS (`~`) e Ionos (`~`) — contengono dati personali ✔ (12/12, insieme a quelli dello switch)

**6C — Certificato prima dello switch (nessun impatto)**
- [x] NPM: certificato Let's Encrypt **via DNS** (Cloudflare, ECDSA 256) per `barber-style.com` + `www.barber-style.com` ✔ — ottenuto con il DNS ancora su Ionos
- [x] NPM: proxy host `barber-style.com` + `www` → `http://barbershop:8080` con quel certificato ✔. Test `curl --resolve ...:84.8.253.164`: `/up` 200, HTTP→301 HTTPS, certificato con SAN `barber-style.com` + `www` (scade 28/02/2027) su entrambi; sito pubblico ancora su Ionos ✔

**6D — Switch (runbook, ~30 minuti, scegliere un orario con poco traffico)** — ✅ fatto il 12/12 (~45 min, compreso il fix NPM)
- [x] 1. Ionos: `php artisan down` → da qui nessuno scrive più nel DB di Ionos ✔
- [x] 2. Dump finale + foto (comandi del blocco 6B) → PC → VPS ✔ (15 tabelle, foto 25 MB)
- [x] 3. VPS: `docker stop barbershop`, import DB, foto nel volume ✔ (14 utenti, 6 saloni, 115 appuntamenti)
- [x] 4. `.env` VPS: `APP_URL=https://barber-style.com`, `SESSION_DOMAIN=barber-style.com`; verificare `GOOGLE_REDIRECT_URI` e `GITHUB_REDIRECT_URI` su `https://barber-style.com/auth/.../callback` → `up -d --force-recreate app` ✔ ("Nothing to migrate")
- [x] 5. Prova **dal solo PC** prima di cambiare il DNS: in `/etc/hosts` `84.8.253.164 barber-style.com www.barber-style.com` → browser: sito, login email, **Google**, **GitHub**, prenotazione, immagini → poi togliere la riga da `/etc/hosts` ✔ — trovato e risolto il **502 dopo il login** (buffer NPM, vedi Note 12/12). Ok anche: saloni e dettaglio, registrazione, prenotazione con notifica al barbiere, email (in arrivo, non spam), reset password, cancellazione account con appuntamenti
- [x] 6. Cloudflare: A `@` e `www` → `84.8.253.164`; **eliminare i due AAAA** ✔
- [x] 7. Verifica pubblica ✔: 1.1.1.1 e 8.8.8.8 → `84.8.253.164`, nessun AAAA; `/up` 200 su `barber-style.com` e `www`; HTTP→301; certificato LE (SAN `barber-style.com` + `www`, scade 28/02/2027)
- [x] 8. Eliminare l'account di prova creato per errore il 27/11 (sulla VPS) ✔ non necessario: nel DB l'ultimo utente è del 24/11, l'account non esiste
- [x] 9. Pulizia: cancellare dump/foto da PC, VPS, Ionos ✔
- [x] 10. Tra qualche giorno, se tutto va: togliere da NPM il proxy host di `barbershop.lorenzo99.abrdns.com` (il login lì non funziona più: cookie su `barber-style.com`) ✔ (12/12, tolti proxy host, certificato e record ClouDNS)

**Rollback** (se qualcosa va storto durante o dopo lo switch): Cloudflare A `@`/`www` → `217.160.0.99` (+ AAAA Ionos), su Ionos `php artisan up`. TTL 5 minuti → effetto quasi immediato.

## Fase 7 — Trasferimento del dominio e disdetta Ionos

- [x] Cloudflare Email Routing ✔ (12/12): `barbershop@barber-style.com` → Gmail; MX `route1/2/3.mx.cloudflare.net`, SPF `include:_spf.mx.cloudflare.net`, DKIM `cf2024-1`; catch-all spento. Casella Ionos vuota (nulla da salvare). Test: il mittente deve essere **diverso** dalla destinazione (Gmail nasconde i "duplicati"). Verifica senza inviare: `RCPT TO` su `route1.mx.cloudflare.net` → 250 per `barbershop@`, 550 per indirizzi inesistenti
- [x] Pulizia DNS ✔ (12/12): tolti MX/SPF/DKIM/`autodiscover`/`_domainconnect` di Ionos; `_dmarc` ora TXT proprio `v=DMARC1; p=none;`
- [x] Ionos: dominio sbloccato (WHOIS `ok`) e codice di autorizzazione ✔ (12/12)
- [x] Cloudflare Registrar: trasferimento avviato e pagato ✔ (12/12, 11,17 USD/anno, rinnovo automatico; scadenza → 03/02/2028)
- [x] Trasferimento completato ✔ (12/12, in ~10 minuti approvando l'uscita dal link nella mail Ionos): WHOIS → registrar `Cloudflare, Inc.`, scadenza 03/02/2028, rinnovo automatico attivo
- [x] Oracle: policy di backup settimanale del boot volume (4 copie) ✔ (12/12: `vps-settimanale`, domenica 03:00 UTC, retention 28 giorni; + budget alert `allarme-costi` 1 €)
- [x] Ionos: cancellati file dell'app e DB (dati personali) ✔ (12/12); deploy key "IONOS" rimossa dal repo GitHub
- [x] Disdetta del contratto Spazio web Ionos ✔ (12/12; rifiutata l'offerta "12 mesi gratis", che si rinnova da sola)
- [ ] Lunedì 14/12: in Oracle controllare che il primo backup del boot volume esista, quanto pesa e che il costo resti 0

## Fase 8 — Dopo la migrazione

**Aggiornamenti di sicurezza** (sulla VPS nessuno li fa al posto nostro: Oracle gestisce solo hardware e virtualizzazione)

✅ **Deciso (29/11): per ora gestione manuale**, caso per caso quando esce una falla. Procedura d'emergenza:
- **PHP** (immagine base): verificare che serversideup abbia già pubblicato la patch → `docker pull serversideup/php:8.4-fpm-nginx && docker run --rm serversideup/php:8.4-fpm-nginx php -v`, poi `gh workflow run docker.yml` → Watchtower distribuisce → sulla VPS `docker exec barbershop php -v`
- **Laravel / pacchetto Composer o npm**: `composer update vendor/pacchetto` (o `npm update pacchetto`) in locale → commit → push
- **Ubuntu VPS**: `sudo apt update && sudo apt upgrade`, poi `cat /var/run/reboot-required` per vedere se serve un riavvio
- **Rollback** se qualcosa si rompe: tag `:sha-<commit>` nel compose (vedi Fase 3)

Opzionale, da riconsiderare in futuro:
- [ ] Workflow: `schedule` settimanale → ricostruisce l'immagine con l'ultima `serversideup/php` (patch PHP + Debian) → Watchtower la distribuisce. Nota: GitHub sospende i cron dopo 60 giorni senza attività nel repo
- [ ] `.github/dependabot.yml` per `composer`, `npm`, `github-actions`, `docker` → PR automatiche con le patch di Laravel e delle dipendenze
- [ ] VPS: verificare `unattended-upgrades` attivo e controllare ogni tanto `/var/run/reboot-required`
- [ ] MySQL (senza label Watchtower): aggiornamento manuale periodico della patch 8.4, oppure label Watchtower (il tag `8.4` riceve solo patch)

**Email dell'app**
- [ ] `BarberRequestMail`: l'approvazione è una **GET che cambia i dati** → gli scanner di link (es. Outlook/Defender) possono approvare un utente aprendo il link da soli. Fix: pagina di conferma con pulsante (POST) + `URL::temporarySignedRoute` (oggi la firma non scade)
- [ ] Template email: aggiungere la versione **testo semplice**, testo meno "da phishing", oggetto/testo coerenti (italiano?); valutare le Notification/Markdown mail di Laravel per tutte le email
- [ ] UX: il link "Key_Recovery?" nel login è quasi invisibile (9px, opacità 60%) e poco chiaro → "Password dimenticata?"

**Monitoraggio**
- [x] Uptime Kuma sulla VPS: controlla la home ogni minuto, notifiche Gotify + Telegram ✔ (12/12, vedi Note)
- [ ] (opzionale) far controllare il DB anche a `/up`: listener su `DiagnosingHealth` in `AppServiceProvider` con `DB::select('select 1')`

**Prestazioni**
- [ ] Valutare `AddLinkHeadersForPreloadedAssets` ([bootstrap/app.php](../bootstrap/app.php)): genera header `Link` molto lunghi (causa del 502 del 12/12). Opzioni: toglierlo o limitarne le voci; oggi il problema è coperto dai buffer di NPM

- [x] Backup: policy Oracle **settimanale** del boot volume, 4 copie (deciso 12/12; dump cifrato su Drive rimandato) ✔ (12/12)
- [ ] Aggiornare la sezione Deployment del README
- [ ] (Oracle-VM-Docker) spostare i segreti in chiaro dei compose in file `.env` non versionati

---

## Note e problemi incontrati

<!-- Aggiungere qui man mano: errori, soluzioni, decisioni cambiate -->

- **27/11** — Valutato CapRover e scartato: vuole le porte 80/443 (già di Nginx Proxy Manager) e gira su Docker Swarm, quindi andrebbero migrati tutti gli stack esistenti. Il Dockerfile servirebbe comunque.
- **27/11** — Test locale: porta `8090:8080` perché sul PC la 8080 è occupata da `cinebox_reverb`. Env di test in `~/barbershop-test.env` (fuori dal repo). `--env-file` prende i valori alla lettera: niente virgolette.
- **27/11** — Nel `.env` VPS `SESSION_DOMAIN=null` per il sottodominio di test (con `barber-style.com` il cookie non arriva → errori 419). **Da rimettere al passaggio definitivo.**
- **27/11** — L'Nginx di serversideup invia già `Strict-Transport-Security: max-age=31536000; includeSubDomains`: HSTS è attivo anche se in NPM è spento. Su `barber-style.com` vale per tutti i sottodomini → devono essere tutti HTTPS.
- **27/11** — Test di rete dalla VPS: `docker run --rm --network reverse-proxy curlimages/curl -sI http://barbershop:8080/up`.
- **27/11** — `gh api .../packages/...` risponde 404 anche se il package esiste: il token di `gh` non ha lo scope `read:packages` (`gh auth refresh -s read:packages` se serve).
- **29/11** — ⚠️ **`abrdns.com` (DNS dinamico gratuito di ClouDNS) è nella Spamhaus DBL** come botnet C&C e phishing. Qualsiasi email con link a `*.lorenzo99.abrdns.com` (n8n, Passbolt, Gotify, sito di test) prende ~−5 su SpamAssassin e rischia lo spam; alcune reti aziendali potrebbero anche bloccare quei domini. In futuro: valutare un dominio proprio (o un sottodominio di `barber-style.com`) per il laboratorio.
- **29/11** — Verifiche DNS con `dig`: usare l'output completo (`dig @1.1.1.1 nome TIPO`) e mai il tipo `ANY` (1.1.1.1 lo rifiuta, RFC 8482) né fidarsi di `+short` vuoto. Così il 27/11 erano "spariti" MX/SPF/DMARC e il 29/11 i DKIM.
- **12/12** — ⚠️ **502 Bad Gateway (openresty) dopo il login**, mentre Laravel registrava `200` con 0 byte. Causa: header della risposta oltre il buffer di NPM (4 KB) — header `Link` del middleware `AddLinkHeadersForPreloadedAssets` (un'entrata per ogni chunk Vite precaricato, tanti nella dashboard con i grafici) + cookie del login. Log: `docker exec nginxpm sh -c 'grep -h "too big header" /data/logs/proxy-host-*_error.log'`. Fix in NPM → proxy host → ⚙ (Custom Nginx Configuration): `proxy_buffer_size 32k; proxy_buffers 8 32k; proxy_busy_buffers_size 64k;`. Su Ionos non succedeva (Apache, nessun reverse proxy). Da rimettere se si ricrea il proxy host.
- **12/12** — **Accesso al DB di produzione**: MySQL pubblicato solo su `127.0.0.1:3307` della VPS. Dal PC: `ssh -N vps-db` (alias in `~/.ssh/config` con `LocalForward 3307 127.0.0.1:3307`) → DBeaver su `127.0.0.1:3307`, tipo connessione *Production*, **senza** il tunnel SSH interno di DBeaver (fallisce con la chiave ed25519 cifrata, sia "Public Key" sia "Agent").
- **12/12** — **Monitoraggio**: Uptime Kuma (`uptime.lorenzo99.abrdns.com`) controlla la **home** ogni 60 s, non `/up`: `/up` di Laravel non tocca il DB e resta 200 anche con MySQL giù. Notifiche su Gotify (`http://gotify`, interno) e Telegram (bot `lorenzo99_monitor_bot`). Kuma segnala anche scadenza certificato e dominio.
- **12/12** — Sulla VPS tolti gli stack **n8n** e **Passbolt** (mai usati): container, volumi e immagini. Restano BarberShop, MySQL, Uptime Kuma, NPM, Portainer, Glances, Gotify, Watchtower.
- **12/12** — ⚠️ **Comando distruttivo lanciato sulla macchina sbagliata**: un `rm -rf` di pulizia pensato per Ionos è stato eseguito sul PC locale (persi chiave SSH, `~/.local`, history). Recuperato: nuova chiave SSH (GitHub + VPS), `~/.local` dal backup restic del giorno. **Regola**: ogni comando distruttivo su una macchina remota va protetto da un controllo dell'host, es. `[ "$(whoami)" = utente_remoto ] && rm ... || echo "MACCHINA SBAGLIATA"`, oppure lanciato come `ssh host 'comando'`.
- **12/12** — **Backup**: deciso snapshot settimanale del boot volume su Oracle (policy custom, max 4 copie per restare nei 5 gratuiti); niente dump su Drive per ora.
- **27/11** — In MySQL il segnale di "pronto" è `mysqld: ready for connections ... port: 3306`; la riga con `port: 0` è il server temporaneo dell'init, quella con `33060` è l'X Plugin.
