# FC Mobile Manager — mete l online ak Firebase

Aplikasyon an se yon sèl paj (`public/index.html`). Firebase bay 3 bagay:
**Hosting** (lyen piblik), **Authentication** (kont ou) ak **Firestore** (done ou sou nyaj la, sinkwonize sou tout aparèy).
GitHub Actions deplwaye sit la otomatikman chak fwa ou chanje yon fichye.

## Estrikti depo a

```
public/index.html                              ← aplikasyon an
firebase.json                                  ← konfigirasyon Hosting + règ
firestore.rules                                ← règ sekirite done yo
.firebaserc                                    ← non pwojè Firebase la
scripts/check.js                               ← verifye kòd la anvan deplwaman
.github/workflows/firebase-hosting-merge.yml   ← deplwaye lè w push sou main
.github/workflows/firebase-hosting-pull-request.yml  ← previzyalizasyon pull request
```

## Etap 1 — Kreye pwojè Firebase (console.firebase.google.com)

1. **Add project** → bay li yon non (egz: `fc-mobile-wilgens`). Google Analytics pa obligatwa.
2. **Project settings (⚙️) → Your apps → `</>` Web** → anrejistre app la → kopye objè `firebaseConfig`.
3. Nan `public/index.html`, chèche `FB_CONFIG` epi ranplase valè yo ak sa Firebase ba ou
   (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId).
   *Valè sa yo pa sekrè; sekirite a se règ Firestore yo ki bay li.*
4. **Build → Authentication → Get started → Sign-in method** → aktive **Email/Password** (ak **Google** si w vle).
5. **Build → Firestore Database → Create database** → chwazi yon rejyon → mòd **production**.
   Apre sa, onglè **Rules** → kole kontni `firestore.rules` → **Publish**. *(Etap sa obligatwa, san li sinkwonizasyon an pap mache.)*
6. **Build → Hosting → Get started** (sèlman pou aktive sèvis la; ou pa bezwen enstale anyen isit la).

## Etap 2 — Ranplase `wilgens-fc-dad7b`

Ranplase `wilgens-fc-dad7b` pa **ID pwojè** Firebase ou a (Project settings → Project ID) nan 3 fichye:
`.firebaserc`, `.github/workflows/firebase-hosting-merge.yml`, `.github/workflows/firebase-hosting-pull-request.yml`.

## Etap 3 — Kle sèvis pou GitHub (secret)

1. Firebase → **Project settings → Service accounts → Generate new private key** → telechaje fichye JSON la.
2. GitHub → depo a → **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `FIREBASE_SERVICE_ACCOUNT`
   - Secret: kole **tout** kontni fichye JSON la.
3. Si deplwaman an bay erè pèmisyon: Google Cloud Console → **IAM** → jwenn kont sèvis la (`firebase-adminsdk-...`)
   → ajoute wòl **Firebase Hosting Admin** (ak **API Keys Viewer** si l mande l).
   *(Altènatif sou òdinatè: `npm i -g firebase-tools && firebase init hosting:github` fè etap 3 sa a pou ou.)*

## Etap 4 — Voye fichye yo sou GitHub

- Sou òdinatè: `git init`, `git add .`, `git commit`, `git push` sou branch `main`.
- Sou telefòn (sit github.com): **Add file → Create new file**, tape chemen konplè a nan non fichye a
  (egz: `.github/workflows/firebase-hosting-merge.yml`), kole kontni an, **Commit**. Fè sa pou chak fichye.

Apre premye push la, louvri onglè **Actions**: workflow la verifye kòd la epi deplwaye l.
Lyen sit la: `https://wilgens-fc-dad7b.web.app`

## Etap 5 — Sèvi ak sinkwonizasyon an

1. Louvri lyen an → onglè **Klèb** → kat **☁️ Sinkwonizasyon (Firebase)**.
2. **Kreye kont** (imèl + modpas) oswa **Google**.
3. Si w te gen done sou telefòn lan, yo monte sou nyaj la otomatikman (premye fwa a).
   Sou yon lòt aparèy: konekte ak menm kont lan; done yo parèt, epi chak chanjman sinkwonize an tan reyèl.
4. Si gen done sou nyaj la **ak** sou aparèy la, aplikasyon an mande kilès pou kenbe a (done aparèy la sove nan yon backup anvan).

> Fè toujou yon **Ekspòte** (kopi `.json`) pafwa. Sinkwonizasyon an se pa yon backup konplè.

## Sa pou konnen

- **Dènye ekriti a genyen**: si w modifye menm bagay sou 2 aparèy an menm tan, dènye chanjman an kenbe.
- Done yo estoke nan yon sèl dokiman Firestore (limit ~1 MB). Yon gwo foto logo ka depase l; aplikasyon an avèti w.
- Aplikasyon an kontinye mache san entènèt: chanjman yo sove sou aparèy la epi voye sou nyaj la lè rezo a retounen.
- Kòd PIN lan bloke ekran an sou aparèy la sèlman. Pwoteksyon an liy se kont ou (imèl/modpas) ak règ Firestore yo.
- Pou itilize **Google** login sou yon domèn pèsonalize, ajoute domèn nan nan Authentication → Settings → **Authorized domains**.
