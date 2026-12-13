# Päevaloendur

Minimalistlik veebileht, mis loeb päevi 0-st kuni 90-ni. Alguskuupäeva hoitakse failis `kuupaev.txt`; nupp **„Nulli loendur!"** näitab QR-koodi, millega saab telefonis selle faili muutmise lehe avada.

Failid:

- `index.html` – leht ise
- `kuupaev.txt` – alguskuupäev kujul `AAAA-KK-PP` (nt `2026-12-13`)

## Kuidas see töötab

- Leht loeb alguskuupäeva failist `kuupaev.txt` ja näitab, mitu päeva sellest on möödunud. Kõik seadmed näevad sama loendurit.
- Päev vahetub kohaliku aja järgi keskööl. Loendur peatub 90 juures (number ja riba muutuvad roheliseks).
- Leht loeb faili iga 10 minuti järel uuesti, nii et pidevalt lahti olev teler uueneb ise.
- Kui avad `index.html`'i topeltklikiga otse kettalt, ei saa brauser faili `kuupaev.txt` lugeda. Kohalikuks proovimiseks käivita kaustas `python -m http.server` ja ava <http://localhost:8000>.

## Loenduri nullimine

1. Vajuta lehel **„Nulli loendur!"**. Avaneb QR-kood ja tänane kuupäev.
2. Skaneeri QR-kood telefoniga. See avab GitHubis `kuupaev.txt` muutmise lehe (vajab sisselogimist).
3. Kirjuta faili tänane kuupäev kujul `AAAA-KK-PP` ja vajuta **Commit changes**.
4. Sulge teleris aken (**Sulge** või puldi tagasi-nupp). Leht loeb faili kohe uuesti.

Sama saab teha ka ilma QR-koodita: ava GitHubis `kuupaev.txt` → pliiatsi ikoon → muuda → **Commit changes**.

Faili saavad muuta ainult need, kellel on repole kirjutusõigus. Teised külastajad näevad QR-koodi, aga GitHub ei lase neil faili muuta.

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

**NB!** QR-kood eeldab, et haru nimi on `main`. Kui kasutad muud haru, muuda `index.html`'is rida `const BRANCH = "main";`.

### Muudatuste tegemine

Kui muudad `index.html`'i, lae uus versioon üles (brauseris: ava fail → pliiatsi ikoon → **Commit changes**; või käsurealt `git add`, `git commit`, `git push`). Leht uueneb mõne minuti jooksul.
