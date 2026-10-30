# Getting Started

## Requirements

- Python **3.10+** (tested 3.10.11)
- Node.js 18+ *(only for JS projects / `npm` tooling)*
- Godot 4.x *(only for Godot projects; export templates for web builds)*
- Git (recommended: enables refactor parity guard)

## Install

```powershell
git clone https://github.com/termikprogram/neurocore.git
cd neurocore
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m neurocore.app --port 8791
```

Open <http://127.0.0.1:8791>.

## First run

1. Pick a **workspace** (project folder) from the sidebar.
2. Describe a task in the chat box.
3. Watch **Activity** for tool calls; **Project** for the architecture card;
   **Puzzle** for the phase plan.

## Autonomy levels

| Level | Behaviour |
|---|---|
| `supervised` | asks before writes/commands |
| `yolo` | executes within sandbox limits |

```powershell
python -m neurocore.app --autonomy yolo
```


## Portable Python detection (v0.2.1)

No hardcoded interpreter path. `Kurulum.bat`, `Run*.bat` and `kur_istemci.ps1`
share one finder: `tools\py_bul.bat`.

```
NC_PYTHON → .venv → py -3.13…3.10 / py -3 → PATH
          → %LOCALAPPDATA%\Programs\Python\PythonXY
          → %ProgramFiles%\PythonXY · C:\PythonXY
          → HKCU/HKLM Software\Python\PythonCore (ExecutablePath)
```

Every candidate must be **Python 3.10+**. If none is found the installer prints
`winget install --id Python.Python.3.12 -e`.

```bat
Kurulum.bat               :: .venv + requirements
Kurulum.bat --no-venv     :: system interpreter
set NC_PYTHON=C:\tools\Python312\python.exe
Kurulum.bat               :: explicit interpreter
Kurulum.bat --help        :: show detection order
```

## Large projects

Before asking questions about a big repository:

```
code.index   → build/update the index (incremental)
code.map     → languages, biggest files
code.find_symbol("name") / code.callers("name")
```

---

# Kurulum (Türkçe)

## Gereksinimler

- Python **3.10+** (3.10.11 ile test edildi)
- Node.js 18+ *(yalnız JS projeleri / `npm` araçları için)*
- Godot 4.x *(yalnız Godot projeleri; web export için şablonlar)*
- Git (önerilir: refactor parite kapısı için)

## Kurulum

```powershell
git clone https://github.com/termikprogram/neurocore.git
cd neurocore
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m neurocore.app --port 8791
```

<http://127.0.0.1:8791> adresini açın.

## İlk çalıştırma

1. Kenar çubuğundan **çalışma alanı** (proje klasörü) seçin.
2. Sohbet kutusuna görevi yazın.
3. **Activity** araç çağrılarını, **Project** mimari kartını,
   **Puzzle** faz planını gösterir.

## Özerklik seviyeleri

| Seviye | Davranış |
|---|---|
| `supervised` | yazma/komut öncesi onay ister |
| `yolo` | sandbox sınırları içinde çalıştırır |

## Büyük projeler

Büyük bir depoda soru sormadan önce:

```
code.index   → indeksi kur/güncelle (artımlı)
code.map     → diller, en büyük dosyalar
code.find_symbol("ad") / code.callers("ad")
```

## Taşınabilir Python tespiti (v0.2.1)

Sabit yorumlayıcı yolu yok. `Kurulum.bat`, `Run*.bat` ve `kur_istemci.ps1`
aynı bulucuyu kullanır: `tools\py_bul.bat`.

```
NC_PYTHON → .venv → py -3.13…3.10 / py -3 → PATH
          → %LOCALAPPDATA%\Programs\Python\PythonXY
          → %ProgramFiles%\PythonXY · C:\PythonXY
          → HKCU/HKLM Software\Python\PythonCore (ExecutablePath)
```

Her aday **Python 3.10+** olmalı. Bulunamazsa kurulum şu komutu yazar:
`winget install --id Python.Python.3.12 -e`.

```bat
Kurulum.bat               :: .venv + gereksinimler
Kurulum.bat --no-venv     :: sistem Python'u
set NC_PYTHON=C:\tools\Python312\python.exe
Kurulum.bat               :: belirli yorumlayıcı
Kurulum.bat --help        :: tespit sırasını göster
```
