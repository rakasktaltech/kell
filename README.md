# Päevaloendur

Minimalistlik veebileht, mis loeb päevi 0-st kuni 90-ni. Nupp **„Nulli loendur!"** alustab lugemist uuesti nullist.

Failid:

- `index.html` – leht ise
- `kuupaev.txt` – alguskuupäev kujul `AAAA-KK-PP` (nt `2026-12-13`)

## Kuidas see töötab

- Leht loeb alguskuupäeva failist `kuupaev.txt` ja näitab, mitu päeva sellest on möödunud. Kõik seadmed näevad sama loendurit.
- Päev vahetub kohaliku aja järgi keskööl. Loendur peatub 90 juures (number ja riba muutuvad roheliseks).
- Nupp **„Nulli loendur!"** kirjutab `kuupaev.txt` faili tänase kuupäeva. Selleks teeb leht GitHubi API kaudu repositooriumisse commit'i, mistõttu on vaja tokenit (vt allpool).
- Kui avad `index.html`'i topeltklikiga otse kettalt, ei saa brauser faili `kuupaev.txt` lugeda. Kohalikuks proovimiseks käivita kaustas `python -m http.server` ja ava <http://localhost:8000>. Nullimine töötab ainult GitHub Pagesis.
- Kuupäeva võib ka käsitsi muuta: ava GitHubis `kuupaev.txt` → pliiatsi ikoon → muuda → **Commit changes**.

## Hostimine GitHub Pagesis

### 1. Loo GitHubis repositoorium

1. Logi sisse aadressil <https://github.com>.
2. Vajuta paremal üleval **+** → **New repository**.
3. Pane nimi (nt `loendur`), vali **Public** ja vajuta **Create repository**.
   (Tasuta kontoga töötab GitHub Pages ainult avalike repositooriumitega.)

### 2. Lae failid üles

**Variant A – brauseris (lihtsaim):**

1. Uue repositooriumi lehel vajuta **uploading an existing file**.
2. Lohista sinna `index.html`, `kuupaev.txt` ja `README.md`.
3. Vajuta **Commit changes**.

**Variant B – käsurealt gitiga** (selles kaustas):

```bash
git init
git add index.html kuupaev.txt README.md
git commit -m "Päevaloendur"
git branch -M main
git remote add origin https://github.com/KASUTAJANIMI/loendur.git
git push -u origin main
```

Asenda `KASUTAJANIMI` ja `loendur` enda kasutajanime ja repositooriumi nimega.

### 3. Lülita GitHub Pages sisse

1. Ava repositooriumis **Settings** → vasakult menüüst **Pages**.
2. **Build and deployment** all vali **Source: Deploy from a branch**.
3. **Branch**: vali `main` ja kaust `/ (root)`, vajuta **Save**.
4. Oota 1–2 minutit ja värskenda lehte. Üles ilmub aadress kujul:

   ```
   https://KASUTAJANIMI.github.io/loendur/
   ```

### 4. Loo nupu jaoks token

Staatiline leht ei saa ise faile muuta, seega kasutab nupp GitHubi tokenit. Token ei ole koodis: see küsitakse esimesel nullimisel ja salvestatakse ainult selle seadme brauserisse. Teised külastajad näevad loendurit, aga ilma tokenita nad seda nullida ei saa.

1. Ava GitHubis **Settings** (sinu profiili, mitte repo oma) → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Token name**: nt `loendur`. **Expiration**: vali sobiv aeg (aegunud tokeni asemel tuleb teha uus).
3. **Repository access**: **Only select repositories** → vali ainult loenduri repo.
4. **Permissions** → **Repository permissions** → **Contents**: **Read and write**.
5. Vajuta **Generate token** ja kopeeri token (algab `github_pat_…`).
6. Ava leht, vajuta **„Nulli loendur!"** ja kleebi token küsimisel.

Igas seadmes (telefon, arvuti) tuleb token üks kord sisestada. Kui token on vale või aegunud, kustutab leht selle ja küsib järgmisel korral uuesti.

**Turvalisus:** kes su tokeni saab, saab muuta ainult selle ühe repo faile. Ära sisesta tokenit võõrastes arvutites. Kui token lekib, kustuta see samas GitHubi menüüs.

### Muudatuste tegemine

Kui muudad `index.html`'i, lae uus versioon üles (brauseris: ava fail → pliiatsi ikoon → **Commit changes**; või käsurealt `git add`, `git commit`, `git push`). Leht uueneb mõne minuti jooksul.
