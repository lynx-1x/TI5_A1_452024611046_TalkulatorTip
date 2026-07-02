Tip Time — Kalkulator Tip Kustom

NAMA	: ANDIKA KURNIAWAN YULIANTO
NIM	: 452024611046
PRODI	: TI 5 A1
Fitur yang sudah diimplementasikan

- Input **Jumlah Tagihan** (`EditNumberField` yang reusable, `@StringRes label` + `@DrawableRes leadingIcon`).
- Input **Persentase Tip** kustom (menggantikan hardcode 15%).
- State dikelola dengan `mutableStateOf` + `remember` (state hoisting: `amountInput`, `tipInput`, `roundUp` di-hoist ke `TipTimeLayout()`).
- Konversi String → Double aman memakai `toDoubleOrNull() ?: 0.0`, sehingga aplikasi **tidak crash** saat field dikosongkan atau diisi karakter non-angka.
- Tombol aksi keyboard: `ImeAction.Next` (Jumlah Tagihan) dan `ImeAction.Done` (Persentase Tip).
- Composable `Switch` (`RoundTheTipRow`) untuk membulatkan tip ke atas (`kotlin.math.ceil`).
- Dukungan orientasi landscape dengan `verticalScroll(rememberScrollState())`.
- Ikon utama (leading icon) pada tiap TextField (`money.xml`, `percent.xml`).
- String sudah dilokalisasi ke Bahasa Indonesia (`strings.xml`).

Struktur proyek

```
TipTimeCalculator/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/tiptime/
│       │   ├── MainActivity.kt          <- seluruh logic UI & kalkulasi tip
│       │   └── ui/theme/                <- Color.kt, Type.kt, Theme.kt
│       └── res/
│           ├── drawable/                <- money.xml, percent.xml, ic_launcher_*
│           ├── mipmap-anydpi-v26/
│           └── values/                  <- strings.xml, themes.xml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradle/wrapper/gradle-wrapper.properties
└── .gitignore
```


Cara push ke GitHub

```bash
cd TipTimeCalculator
git init
git add .
git commit -m "feat: susun layout awal"
# ... lakukan commit tambahan sesuai progres, misal:
# git commit -m "feat: menambahkan logika kalkulasi tip"


lalu hubungkan sebagai remote:
git branch -M main
git remote add origin 
git push -u origin main
```


