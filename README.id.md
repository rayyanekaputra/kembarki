# kembarki

[english](README.md) · bahasa indonesia

![preview](preview.gif)

(itu report html yang opsional)

## tentang project ini

kembarki artinya "mereka sama". aku bikin ini soalnya backup aku dupnya banyak bgt wkwk. file filenya ada di folder utama, tapi ternyata hal yang sama persis ada lagi di folder dalemnya. bayangin punya backups1, backups2, terus di dalemnya ada backups45 yang ga sengaja kamu paste disitu. ya gitu deh.

jadi tool ini ngecek satu folder plus semua folder di dalemnya, nyari file yang namanya sama, terus bikin file excel (.xlsx). tinggal buka di excel, libreoffice atau google sheets, keliatan file mana yang dobel, ukurannya berapa, dan copyannya ada dimana aja. report html juga ada kalo mau.

cuma ngeliat doang, ga nyentuh apa apa. ga ngehapus, ga mindahin, ga ganti nama. bahkan filenya ga dibuka, cuma baca nama, ukuran sama tanggalnya. jadi video 10gb lebih pun langsung kelar.

## setup

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # openpyxl buat xlsx, pytest buat test
```

### kalo kamu pake uv package manager kayak aku, lebih mantep

```
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

atau ga usah activate segala, langsung aja `uv run kembarki.py ./folder/yang/mau/dicek`

## cara pake

### 1. cepet dan basic

```
python kembarki.py ./folder/yang/mau/dicek
```

udah gitu doang. nanti muncul `kembarki-report.xlsx` di folder tempat kamu jalanin. buka di aplikasi spreadsheet, headernya udah di freeze dan tiap kolom ada filternya.

mau nyobain dulu sebelum dipake ke backup beneran? ada sample folder di repo ini, dalemnya 3 level dan isinya file .txt hewan hewan yang dobel dimana mana (iya, monyetnya bunyi uu aa). bahkan ada `backups45` nyelip di dalem `backups1/2024`, persis kayak kejadian aslinya.

```
python kembarki.py ./sample_folder_to_test
```

harusnya keluar 18 nama yang dobel, ada yang **same size** ada yang **size differs**.

### 2. pemakaian lanjutan

```
python kembarki.py ./sample_folder_to_test/backups1 ./sample_folder_to_test/backups2 -o dupes.xlsx
python kembarki.py ./sample_folder_to_test --exclude backups45 --exclude "notes.txt"
python kembarki.py ./sample_folder_to_test --min-size 30B --ignore-case
python kembarki.py ./sample_folder_to_test --html dupes.html --layout table
python kembarki.py ./sample_folder_to_test --csv dupes.csv --json dupes.json
```

yang pertama ngebandingin dua folder sekaligus, yang kedua skip `backups45` sama semua notes, yang ketiga cuma ngecek file yang 30 byte ke atas.

| opsi | fungsinya |
|---|---|
| `-o FILE` | tempat nyimpen report xlsx (default `kembarki-report.xlsx`) |
| `--html FILE` | bikin report html juga. hati hati, kalo filenya 60rb lebih browsernya bakal ngelag |
| `--layout grouped` atau `table` | tampilan awal report htmlnya, bisa diganti di halamannya juga |
| `--csv FILE`, `--json FILE` | report tambahan kalo mau dipake buat script atau apa gitu |
| `--ignore-case` | `Photo.JPG` sama `photo.jpg` dianggap sama |
| `--min-size SIZE` | skip file kecil (`500K`, `10M`, `1G`) |
| `--exclude PATTERN` | skip file atau folder yang cocok, bisa dipake berkali kali |
| `--follow-symlinks` | ngikutin link, defaultnya mati |
| `-q` | ga usah nampilin progress |

## reportnya

file xlsxnya ada dua sheet:

- **Summary**: apa aja yang discan, berapa yang dobel, berapa tempat yang bisa dibalikin
- **Duplicates**: satu baris per file, isinya group, nama, tipe, status, jumlah copy, ukuran, tanggal sama path. yang paling makan tempat di paling atas, pake panah filternya buat nyaring

report htmlnya (`--html`) isinya:

- semua nama yang muncul lebih dari sekali, plus ukuran, tanggal sama lokasi tiap copyan
- **same size** artinya kemungkinan file yang sama, **size differs** artinya belum tentu
- yang paling makan tempat ada di paling atas
- tampilan grouped atau table, bisa ganti kapan aja
- ada kolom search, filter tipe file (video, gambar, audio, dll) sama filter same size / differs
- klik judul kolom buat sorting

catatan: sekarang masih nyocokin dari nama doang. ngecek isi file beneran (hashing) masih di backlog, liat `PLAN.md`.

## test

```
pytest
```
