# OLX Flats Parser -> Google Sheets (Playwright + Jupyter)

Тут зібрано тестове завдання:
- парсинг оголошень OLX (квартири) через `playwright`,
- поля: `price`, `floor`, `total_floors`, `city`, `area_m2`, `url`,
- запис даних у Google Sheet.

## Швидкий старт

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m playwright install
```

Створи `.env` в корені:

```env
GOOGLE_SHEET_ID=your_google_sheet_id_here
GOOGLE_SERVICE_ACCOUNT_FILE=service_account.json
```

Потім відкрий `olx_playwright_to_gsheet_v3.ipynb` у VSCode і натисни `Run All`.

## Безпека

- Не коміть `.env` і `service_account.json`.
- Вони вже додані до `.gitignore`.
- Публікуй у GitHub тільки `.env.example` без секретів.
