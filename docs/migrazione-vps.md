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

> **▶ Dove siamo (29/11)**: Fasi 0–4 completate. DNS di `barber-style.com` su Cloudflare (sito e posta ancora su Ionos, funzionano come prima). Fase 5 a metà: Resend verificato e attivo **solo sul sito di test VPS** (mail-tester 10/10), ma su una Gmail "pulita" il reset password arriva ancora **in spam**.
> **Prossimo passo**: capire lo spam su Gmail. Sospetto principale: il link a `abrdns.com` (in Spamhaus DBL) che c'è solo nel test → il test decisivo sarà con i link a `barber-style.com` (dopo la Fase 6, o prima con `APP_URL` temporaneo). Poi Email Routing (MX → Cloudflare) per la posta in arrivo.
> **Da fare prima, quando capita**: nel pannello Ionos controllare il **preavviso di disdetta** e la data di rinnovo del contratto Spazio web; in Oracle impostare un **budget alert** (Billing → Budgets).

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

**Ordine obbligato**: DNS → email → app → trasferimento dominio → disdetta. ⏰ Trasferimento **prima del 03/02/2027** (scadenza dominio). Controllare subito il **preavviso di disdetta** del contratto Ionos.

## Fase 4 — DNS su Cloudflare (dominio ancora registrato su Ionos)

- [ ] Account Cloudflare, aggiunta del sito `barber-style.com` (piano Free)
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
- [ ] Cloudflare segnala il dominio "Active" (email di conferma)
- ⚠️ L'email dell'app (reset password) finisce **in spam** nonostante i PASS → problema di reputazione/contenuto, non di DNS. Non segnarla "Non spam" (falserebbe i test successivi); diagnosi con mail-tester.com, soluzione attesa con Resend (Fase 5)

## Fase 5 — Email

- [ ] Prima di toccare gli MX: esportare/salvare le email già presenti nella casella Ionos, se servono
- [ ] Cloudflare Email Routing: `barbershop@barber-style.com` → Gmail (sostituisce MX/SPF Ionos con quelli di routing; poi eliminare `autodiscover`, `_domainconnect` e il `_dmarc` di Ionos)
- [x] Resend: account, dominio `barber-style.com` (radice, mittente resta `barbershop@`), regione **eu-west-1**
- [x] Record su Cloudflare (Solo DNS), verificati sui NS: TXT `resend._domainkey` (chiave completa, 218 car.), CNAME `rsend` → `rsend-euw1.forge.rmta.net`, CNAME `send` → `send.forge.rmta.net`. Non toccano MX/SPF di Ionos sulla radice
- [x] Resend: dominio "Verified" (la verifica parte solo cliccando "Verify DNS Records"; finché non è verificato la chiave API si può limitare solo ad "All domains")
- [x] Chiave API **Sending access** → Bitwarden
- [ ] Record DMARC (`_dmarc`), inizialmente `p=none`
- [x] `.env` VPS: `MAIL_HOST=smtp.resend.com`, `MAIL_USERNAME=resend`, `MAIL_PASSWORD=<chiave>` (porta 587, mittente invariato) → `up -d --force-recreate app` → `config('mail.mailers.smtp.host')` = `smtp.resend.com` ✔
- [x] Click tracking di Resend spento (il link di reset va diretto al sito) ✔
- [ ] Test Gmail "pulita" (account mai contattato prima): reset password dal sito di test → **in spam** ✗ (29/11). Da ripetere con link a `barber-style.com`
- [ ] Email "New barber request" alla Gmail admin → in spam: storico negativo di quella casella + contenuto da phishing (vedi Fase 8). Sulla casella admin è legittimo segnare "Non spam" e aggiungere il mittente ai contatti
- [ ] Test: email inviata a `barbershop@` arriva su Gmail (dopo Email Routing)
- [x] Baseline mail-tester con SMTP Ionos (dal sito di test VPS, 29/11): **4,7/10**. Dettaglio: SPF/DKIM/DMARC ok; −5,0 da `URIBL_DBL_BOTNETCC` + `URIBL_DBL_PHISH` + `URIBL_RED` per il link a **abrdns.com** (dominio del test, non della produzione); −0,5 IP Ionos in **BACKSCATTERER**
- [x] Stesso test dopo Resend (`.env` VPS: `MAIL_HOST=smtp.resend.com`, `MAIL_USERNAME=resend`, chiave API come password, porta 587): **10/10** ✔

## Fase 6 — Migrazione dell'app

- [ ] Eliminare l'account di prova creato per errore in produzione il 27/11
- [ ] `mysqldump` del DB da Ionos → import nel container MySQL della VPS
- [ ] Copia di `storage/app/public` (foto) dal server Ionos al volume `barbershop_storage`
- [ ] `APP_KEY` uguale a quella di Ionos
- [ ] Verifica sul sottodominio con i dati veri: login, prenotazione, immagini
- [ ] Proxy host NPM per `barber-style.com` + `www` → `barbershop:8080`, Let's Encrypt
- [ ] `.env` VPS: `APP_URL=https://barber-style.com`, `SESSION_DOMAIN=barber-style.com`, redirect OAuth su `barber-style.com` → ricreare il container
- [ ] Cloudflare: record A `@` (e `www`) → `84.8.253.164`; **eliminare i record AAAA** (puntano all'IPv6 di Ionos: chi naviga in IPv6 finirebbe ancora sul vecchio sito)
- [ ] Verifica finale: sito, login Google/GitHub, email
- [ ] Ultimo dump di sicurezza da Ionos (dati scritti durante lo switch)

## Fase 7 — Trasferimento del dominio e disdetta Ionos

- [ ] Ionos: sbloccare il dominio (togliere `clientTransferProhibited`) e richiedere il codice di autorizzazione (EPP)
- [ ] Cloudflare Registrar: avviare il trasferimento (aggiunge 1 anno di registrazione)
- [ ] Trasferimento completato: il dominio risulta su Cloudflare (`whois` → registrar Cloudflare)
- [ ] Solo dopo: disdetta del contratto Spazio web Ionos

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

- [ ] Backup periodico del DB (candidato: workflow n8n)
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
- **27/11** — In MySQL il segnale di "pronto" è `mysqld: ready for connections ... port: 3306`; la riga con `port: 0` è il server temporaneo dell'init, quella con `33060` è l'X Plugin.
