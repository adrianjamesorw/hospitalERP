# hospitalERP
hospital-information-system, his, erp, accounting, double-entry, payroll, pharmacy, laboratory, mpesa, kenya, vanilla-js.
# Twin Heart Medical Hub: Hospital Information System (HIS)

A complete hospital information system for outpatient care: registration, consultations, laboratory, pharmacy, billing, insurance claims and a full double-entry accounting suite with payroll. It connects to M-Pesa, KRA eTIMS, SHA, SMS and laboratory analysers, so payments, tax receipts, claims and results flow without re-typing.

Built for Twin Heart Medical Hub, Kitale, Trans-Nzoia County, Kenya.

## Status

| Area | Status |
| --- | --- |
| Clinical, billing, accounting, payroll (web app) | Built and tested |
| M-Pesa Daraja (STK Push, Till/Paybill callbacks) | Planned |
| KRA eTIMS tax receipts | Planned |
| SHA / SHIF claims | Planned |
| SMS (lab results, reminders) | Planned |
| Lab analyser interfacing (HL7 / ASTM) | Planned |
| Server back end, database, real authentication | Planned |

The sections below describe the full system. Items marked Planned are the target design; until they ship, the web app runs as a single HTML file with browser storage and manual entry for those steps. Do not use it with real patient or financial data until the back end and authentication are in place.

## Patient flow

```
Reception: register + book (consultation KES 500, self pay or insurer)
   -> check in to a doctor on shift
   -> Physicians: doctor starts the consultation
   -> doctor orders tests and sends the patient to the lab
   -> Laboratory: sample, result (or analyser import), results return to the same doctor
   -> SMS / printable report to the patient
   -> doctor prescribes and completes the consultation
   -> Pharmacy: dispenses from batches (last stop)
   -> Billing: cashier takes payment (M-Pesa, cash, bank, card)
   -> eTIMS receipt issued; insurer claim sent to SHA or private payer
```

## Features

**Clinical and front desk**
- Patient registration, self-pay or insurer, KES 500 consultation fee
- Appointments, OPD queue, check-in to a doctor on shift
- Physicians tab with each doctor's live queue
- Consultation notes with ICD-10 diagnosis, lab orders, prescriptions with allergy warnings
- Laboratory worklist, reference ranges, normal / abnormal / critical flags
- Pharmacy dispensing by batch (FEFO/FIFO), expiry and reorder alerts, controlled-substance register

**Billing and payments**
- One consolidated invoice across consultation, lab and pharmacy
- Cash (with change), M-Pesa Till and Paybill, bank transfer, card
- Insurer and SHA claims, remittances, write-offs, refunds

**Accounting and finance**
- Immutable double-entry general ledger with reversal entries, hash-chain tamper detection, period lock, entity / department / service-line reporting
- Chart of accounts with patient, payer and supplier sub-ledgers
- Receivables and payer reconciliation, ageing
- Cash and mobile-money clearing accounts with settlement and reconciliation
- Payables, requisitions, purchase orders, goods receipt, three-way invoice matching, vendor contracts
- Inventory costing by batch, expired-stock write-off
- Fixed assets, depreciation, maintenance schedules
- Income statement, balance sheet, trial balance, account and sub-ledger reports

**Payroll** (posts to the ledger)
- Pay runs with PAYE, NSSF, SHIF, Affordable Housing Levy and NITA, payslips with logo, statutory remittances
- HR prepares, accountant approves

## Integrations

| Integration | What it does |
| --- | --- |
| **Safaricom Daraja (M-Pesa)** | STK Push from the cashier screen; C2B confirmation callbacks for Till and Paybill payments are matched to invoices automatically; settlement statements reconcile against the M-Pesa clearing accounts |
| **KRA eTIMS** | Every paid invoice is signed and transmitted to eTIMS; the receipt carries the KRA control unit data and QR code; credit notes for refunds |
| **SHA / SHIF** | Eligibility check at registration, claim submission from the invoice, remittance advice posted to receivables |
| **SMS (for example Africa's Talking)** | Lab results, appointment reminders and payment receipts to patients |
| **Lab analysers (HL7 / ASTM)** | Results from connected analysers are imported against the open lab order |
| **Banking** | Bank statement import for reconciliation of the bank clearing account |

Each integration can be switched on or off in **Settings → Integrations**, and every message sent or received is written to the audit log.

## Roles

| Role | Access |
| --- | --- |
| Admin | Everything, including users and the dashboard |
| HR | Dashboard, payroll |
| Receptionist | Patients, appointments, check-in |
| Doctor | Physicians tab and consultations |
| Lab technician | Laboratory |
| Pharmacist | Pharmacy and dispensing |
| Cashier | Invoices, payments, claims |
| Manager | Drug stock and procurement |
| Accountant | Accounting and finance, payroll approval |

Only the admin and HR see the dashboard.

## Quick start (web app)

1. Open `The HIS.html` in a modern browser, or deploy the file to any static host (for example GitHub Pages).
2. Sign in with a demo account. The password is the username followed by `123`, except `admin`, which uses `admin123`: `admin`, `reception1`, `doctor1`, `doctor2`, `lab1`, `pharmacy1`, `cashier1`, `manager1`, `accountant1`, `hr1`.
3. Change passwords and delete the demo users before real use.

## Configuration

In the app script:

| Setting | Purpose |
| --- | --- |
| `LOGO_SRC` | Hospital logo (URL or data URI) |
| `CONSULT_FEE` | Consultation fee, default KES 500 |
| `HOSPITAL`, `CURRENCY` | Display name and currency |

Integration credentials are supplied through environment variables on the server, never in the page:

```
MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_CALLBACK_URL=https://his.example.org/api/mpesa/callback
ETIMS_PIN=
ETIMS_DEVICE_SERIAL=
ETIMS_BASE_URL=
SHA_FACILITY_CODE=
SHA_API_KEY=
SMS_API_KEY=
SMS_SENDER_ID=
DATABASE_URL=
```

Payroll statutory rates (PAYE bands, NSSF, SHIF, Housing Levy, NITA) are editable in the app. Confirm them with KRA, NSSF and SHA before running real payroll.

## Security and data protection

- Role-based access, full audit log, tamper-evident ledger
- Patient data is processed under the Data Protection Act, 2019, with the hospital as data controller
- Automated encrypted backups; data export in CSV or JSON at any time
- Client Data remains the exclusive property of the hospital

## Support and maintenance

Year 1 support, bug fixes and SHA / eTIMS compliance updates are included; the Annual Maintenance Contract applies from Month 13. See the Software Licence and Services Agreement for terms.

## Licence

Proprietary. Licensed by Lekker Designs to Twin Hearts Medical Hub under a separate agreement. Do not redistribute without written permission.
