# finflow-transaction-recommendation-v2

**v2** of the Transaction Recommendation Engine — enhanced with PostgreSQL-backed invoice deduplication, multi-environment support (dev/uat/prod), and stricter credit score thresholds.

This service selects an optimal set of unlinked sales invoices for a borrower, scores each via the CRE API, and filters out previously accepted or in-progress invoices to prevent duplicate financing.

---

## What's New in v2 (vs v1)

| Feature | v1 | v2 |
|---|---|---|
| Invoice deduplication | ✗ | ✓ PostgreSQL-backed exclusion of previously accepted/in-progress invoices |
| Minimum credit score threshold | 30 | 35 |
| Overflow tolerance | 10% | 20% |
| Rejection tracking | ✗ | ✓ Invoices rejected 3+ times permanently excluded (prod) |
| Multi-environment config | Single | dev / uat / prod |
| Mandatory field validation | ✗ | ✓ |

---

## Architecture

```
POST /transaction-recommendation
        │
        ├── AWS Athena      ──► Fetch unlinked sales invoices
        ├── PostgreSQL      ──► Exclude previously accepted / in-progress invoices
        └── CRE API         ──► Score each candidate invoice

POST /transaction-recommendation-refine
        │
        └── CRE API         ──► Score caller-supplied invoices with additional metrics
```

---

## Files

| File | Environment |
|---|---|
| `trxn_reco_dev.py` | Development |
| `trxn_reco_uat.py` | UAT |
| `trxn_reco_prod.py` | Production (also tracks rejection counts) |

Each file loads its own `config_<env>.json`.

---

## Prerequisites

- Python 3.8+
- Docker
- AWS credentials with Athena + S3 access
- PostgreSQL access (cbapis / cbapis_new schema)
- Running CRE scoring API

---

## Configuration

All credentials are in the config JSON files. **Never commit them with real values** — they are in `.gitignore`.

Copy and fill the template for your environment:

```bash
cp config_dev.json config_dev.local.json
# fill with real values, then rename back
```

### config_<env>.json structure

```json
{
  "aws": {
    "aws_access_key_id": "YOUR_AWS_ACCESS_KEY_ID",
    "aws_secret_access_key": "YOUR_AWS_SECRET_ACCESS_KEY",
    "region_name": "ap-south-1",
    "bucket_name": "YOUR_S3_BUCKET_NAME"
  },
  "athena": {
    "s3_output_location": "s3://YOUR_S3_BUCKET_NAME/"
  },
  "postgres": {
    "host": "YOUR_POSTGRES_HOST",
    "port": "YOUR_POSTGRES_PORT",
    "db": "YOUR_POSTGRES_DB",
    "user": "YOUR_POSTGRES_USER",
    "password": "YOUR_POSTGRES_PASSWORD"
  }
}
```

### Environment variables (CRE API)

```bash
export CRE_API_URL=https://your-gateway/api/service/cre/compute_credit_score
export CRE_API_URL_V2=https://your-gateway/api/service/crev2/compute_credit_score
export API_BEARER_TOKEN=your-bearer-token
```

---

## Running Locally

```bash
git clone https://github.com/your-org/finflow-transaction-recommendation-v2.git
cd finflow-transaction-recommendation-v2

python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Set env vars
export CRE_API_URL=https://your-gateway/api/service/cre/compute_credit_score
export API_BEARER_TOKEN=your-bearer-token

# Run the environment you need
python trxn_reco_dev.py    # dev
python trxn_reco_uat.py    # uat
python trxn_reco_prod.py   # prod
```

Service runs on `http://localhost:8113`.

---

## Docker

```bash
docker build -t trxn-reco-v2 .
docker run -p 8113:8113 \
  -e CRE_API_URL=https://your-gateway/compute_credit_score \
  -e API_BEARER_TOKEN=your-token \
  trxn-reco-v2
```

---

## API Reference

### `POST /transaction-recommendation`

Auto-selects invoices from Athena, deduplicates against PostgreSQL history, scores via CRE.

**Request**
```json
{
  "borrower_gst": "27XXXXXXXXXXXXX",
  "total_amount": 400000
}
```

### `POST /transaction-recommendation-refine`

Scores a caller-supplied list of invoices with additional document metrics.

**Request**
```json
{
  "trxn_reco_refine": [
    {
      "invoice_data": {
        "invoice_details": {
          "borrower_gst": "27XXXXXXXXXXXXX",
          "trader_gst": "29XXXXXXXXXXXXX",
          "current_invoice_amount": 50000,
          "invoice_id": "INV-001",
          "invoice_date": "2024-03-02",
          "lgl_nm": "Trader Legal Name"
        },
        "additional_metrics": {
          "grn_present": true,
          "e_invoice_present": true,
          "e_way_bill_present": false,
          "trader_partner_confirmation": true
        }
      }
    }
  ]
}
```

Both endpoints return a `cumulative_assessment` (weighted trade score) and `individual_assessment` (per-invoice credit scores, highlights, observations, verdict).

---

## Invoice Deduplication Logic

Invoices are excluded from recommendations if they appear in:
- **Active finance requests** (`REQUEST_CREATED` + `INPROCESS_LATEST`) — prevents double-financing an in-flight invoice
- **Accepted trades** — prevents re-recommending already-financed invoices
- **prod only:** Invoices rejected 3 or more times are permanently excluded

---

## Related Services

- `finflow-cre-v11` — Core credit scoring engine
- `finflow-ekg-cre-metrics-v11` — Enterprise knowledge graph manager
- `finflow-transaction-recommendation-v1` — Previous version (no deduplication)
- `finflow-transaction-recommendation-v2` — This service

---

## Security Notes

- Never commit config files with real credentials — all three are in `.gitignore`
- Inject `API_BEARER_TOKEN` via environment variables or a secrets manager at runtime
- Rotate Bearer tokens regularly and never store them in source code
