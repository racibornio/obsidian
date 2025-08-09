Tworzysz środowisko wirtualne:
python -m venv .venv


**Aktywujesz środowisko**:
.\.venv\Scripts\Activate.ps1


Dezaktywujesz środowisko komendą:
deactivate

Listuj wszystkie .venv na całym dysku:
Get-ChildItem -Path "C:" -Recurse -Filter python.exe -ErrorAction SilentlyContinue