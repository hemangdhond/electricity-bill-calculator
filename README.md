# Electricity Bill Management System

A Streamlit application for generating electricity bills, managing bill records, and reviewing payment and revenue reports. User accounts and bills are stored in SQLite.

## Features

- User registration and login with user and admin roles
- Domestic and commercial bill calculation using progressive unit slabs
- Fixed charges and GST calculation
- Save bills to a local SQLite database
- Download individual bills as PDF or CSV
- Filter reports by date, customer type, and payment status
- View revenue and average consumption summaries with charts
- Admin tools to update payment status, manage users, and back up or restore the database

## Bill calculation

The current example tariff uses progressive energy rates. Each rate applies only to the units in its band.

| Customer type | Units in band | Rate (₹/kWh) |
| --- | ---: | ---: |
| Domestic | 0–100 | 1.50 |
| Domestic | 101–200 | 2.50 |
| Domestic | 201–500 | 4.00 |
| Domestic | Above 500 | 6.00 |
| Commercial | 0–100 | 3.50 |
| Commercial | 101–200 | 5.00 |
| Commercial | 201–500 | 6.50 |
| Commercial | Above 500 | 7.50 |

A fixed charge (₹50 domestic or ₹100 commercial) is added. GST is 18% of the energy charge. These are example rates configured in `backend.py`, not an official utility tariff.

## Requirements

- Python 3.9 or newer
- Packages listed in `requirements.txt`

The PDF helper imports `qrcode`. If it is missing from `requirements.txt`, install it separately:

```bash
pip install "qrcode[pil]"
```

## Run locally

1. Clone or download the repository and open a terminal in its folder.
2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies and start the app:

   ```bash
   pip install -r requirements.txt
   streamlit run app.py
   ```

The app creates `electricity_bills.db` in the working directory on first run.

## Login and roles

On first launch, `app.py` creates an administrator account if one does not exist:

- **Username:** `admin`
- **Password:** `1234`

Change or remove this default account before using the app with real or sensitive data. Users can also register through the login screen. Admins can create accounts, update bill status, and use the database backup and restore tools.

## Project files

| File | Purpose |
| --- | --- |
| `app.py` | Main Streamlit interface, login, bill generation, reports, and admin tools |
| `backend.py` | Bill calculations, bill number generation, and password hashing helpers |
| `database.py` | SQLite initialization and user/bill operations |
| `utils.py` | PDF bill generation with QR code and optional signature image |
| `electricity_bill_app.py` | Older single-file app version; the run instructions above use `app.py` |
| `requirements.txt` | Python package dependencies |
| `signature.png` | Image placed on generated PDFs when present |
| `electricity_bills.db` | Local database used by the app |

## Before publishing to GitHub

- Do not commit `electricity_bills.db` if it contains personal or real customer data. Add it to `.gitignore`.
- Only publish `signature.png` if you have permission to share it.
- Do not commit your virtual environment (`venv/`) or Python cache files (`__pycache__/`).
- The file named `streamlit run app.csv` contains the launch command `streamlit run app.py`; it is not required to run the app.
