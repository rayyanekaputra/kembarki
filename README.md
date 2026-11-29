# kembarki

english · [bahasa indonesia](README.id.md)

![preview](preview.gif)

(thats the optional html report)

## about the project

kembarki means "theyre the same". i made this because my backups had soooo many dups lol. i have these files in the parent folder but i have the same shit in the nested dir too. imagine having like backups1, backups2, and inside one of them theres backups45 you accidentally pasted in there. yeah.

so this thing goes through a folder and every folder inside it, finds files with the same name, and gives you an excel file (.xlsx). open it in excel, libreoffice or google sheets and see whats doubled, how big it is, and where every copy lives. theres an html report too if you want it.

it only looks, it doesnt touch. no deleting, no moving, no renaming. it doesnt even open your files, it just reads the name, size and date. so even 10gb+ videos are checked instantly.

## setup

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # openpyxl for the xlsx, pytest for the tests
```

### if you use uv package manager like me, even better

```
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

or skip the activate thing and just do `uv run kembarki.py ./folder/you/want`

## how to use

### 1. quick and basic

```
python kembarki.py ./folder/you/want
```

thats it. it makes `kembarki-report.xlsx` right where you ran it. open it in your spreadsheet app, the header is frozen and every column has a filter.

wanna try it first before pointing it at your real backups? theres a sample folder in the repo, 3 levels deep with a bunch of animal .txt files duplicated everywhere (yes the monkey goes uu aa). theres even a `backups45` sitting inside `backups1/2024`, just like real life.

```
python kembarki.py ./sample_folder_to_test
```

you should get 18 duplicate names, some **same size** and some **size differs**.

### 2. advanced usage

```
python kembarki.py ./sample_folder_to_test/backups1 ./sample_folder_to_test/backups2 -o dupes.xlsx
python kembarki.py ./sample_folder_to_test --exclude backups45 --exclude "notes.txt"
python kembarki.py ./sample_folder_to_test --min-size 30B --ignore-case
python kembarki.py ./sample_folder_to_test --html dupes.html --layout table
python kembarki.py ./sample_folder_to_test --csv dupes.csv --json dupes.json
```

first one compares two folders against each other, second one skips the `backups45` mess and all the notes, third one only looks at files 30 bytes and up.

| option | what it does |
|---|---|
| `-o FILE` | where to save the xlsx report (default `kembarki-report.xlsx`) |
| `--html FILE` | also make the html report. heads up, with like 60k+ files your browser will choke on it |
| `--layout grouped` or `table` | which view the html report opens in, you can switch it in the page anyway |
| `--csv FILE`, `--json FILE` | extra reports if you want them for scripts or something |
| `--ignore-case` | treats `Photo.JPG` and `photo.jpg` as the same |
| `--min-size SIZE` | skips small files (`500K`, `10M`, `1G`) |
| `--exclude PATTERN` | skips files or folders that match, you can use it more than once |
| `--follow-symlinks` | follows links, off by default |
| `-q` | no progress text |

## the report

the xlsx has two sheets:

- **Summary**: what got scanned, how many dups, how much space you could get back
- **Duplicates**: one row per file with group, name, type, status, copies, size, date and path. biggest space wasters on top, use the filter arrows to slice it

the html report (`--html`) has:

- every name that shows up more than once, with size, date and location of each copy
- **same size** means its probably the same file, **size differs** means maybe not
- biggest space wasters on top
- grouped view or table view, switch anytime
- search box, file type filter (video, image, audio, etc) and same size / differs filter
- click the column headers to sort

heads up: it matches by name only for now. checking actual file contents (hashing) is in the backlog, see `PLAN.md`.

## tests

```
pytest
```
