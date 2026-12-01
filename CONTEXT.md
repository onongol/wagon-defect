# wagon-defect — context

Inspection and defect tracking for wheelsets of 1520 mm gauge **freight** wagons.
FastAPI backend first; a React frontend is stage 2, after the backend is done.
Portfolio project: production-grade practices (migrations, real-Postgres tests, CI),
no production deployment.

Step-by-step build plan: tab "wagon-defect" in the "План обучения AI-инженера" doc.

## Glossary

| Term | Russian | Meaning here |
| --- | --- | --- |
| Wheelset | колесная пара | Two wheels on one axle. Identified by `(manufacturer_code, year_made, axle_number)`, shown as `29-2019-123456`. |
| Axle type | тип оси | `RU1` (РУ1), `RU1SH` (РУ1Ш), `RV2SH` (РВ2Ш). Attribute only; does not change tolerances. |
| Component | — | Part of a wheelset a measurement or defect belongs to: `left_wheel`, `right_wheel`, `axle`. No separate Wheel table: wheels and axle carry the wheelset number. |
| Installation | подкатка / установка | Wheelset placed under a wagon (8-digit number with check digit) at axle position 1–4, with `installed_at` / `removed_at`. |
| Workshop | участок (цех) депо | Where an inspection happened. Reference table managed by admin. |
| Zone | зона контроля | Area of the component (tread, flange, rim, disc, hub; axle journal, axle middle, ...). Must match the component. |
| Inspection | осмотр | Immutable record: wheelset, wagon + position at that moment, workshop, inspector, date, purpose. Can only be voided by admin. |
| Purpose | — | `in_service` (default) or `loading` — selects the column of table 3.1. |
| Measurement | замер | One row per `(inspection, component, parameter)`, value in mm. |
| Tolerance | допуск | Limit per `(parameter, purpose)` with a citation to the norm. Seeded by data migration, read-only via API. |
| Defect | дефект / неисправность | Attached to a wheelset + component + zone. Auto-created from a violating measurement or entered manually. |
| Rejectable | браковочный | Defect whose dimensions exceed the norm. |

## Normative basis

- **Инструкция № 808-2022 ПКБ ЦВ** (Instruction for wagon inspectors), section 3.2 and
  table 3.1 "Допускаемые значения параметров колесных пар грузовых вагонов".
- **ПР НК В.1–В.5** (non-destructive testing rules): only as `detection_method` on a defect
  (visual, measurement, eddy_current, magnetic_particle, ultrasonic). A full NDT entity is later.

Tolerances, table 3.1:

| parameter | component | in_service, mm | loading, mm | source |
| --- | --- | --- | --- | --- |
| flange_thickness | wheel | 24–33 | 25–33 | t. 3.1 i. 1; measured 18 mm from flange top, 3.2.1-1 |
| rim_thickness | wheel | ≥ 22 | ≥ 22 | t. 3.1 i. 2 |
| hollow_wear (uniform) | wheel | ≤ 9 | ≤ 8.5 | t. 3.1 i. 3 |
| uneven_wear | wheel | ≤ 2 | ≤ 2 | t. 3.1 i. 4 |
| slid_flat_depth | wheel | ≤ 1 | ≤ 1 | t. 3.1 i. 6 |
| buildup_height | wheel | ≤ 1 | ≤ 1 | t. 3.1 i. 11 |
| axle_middle_wear | axle | ≤ 2.5 | ≤ 2.5 | t. 3.1 i. 13 |
| flange_height | wheel | — | — | informational: not normed for 1520 mm in 808-2022 (27.5–36 mm is for 1435 mm only). Add a row by migration once a source is found. |

Required per wheel on every inspection: flange_thickness, rim_thickness, hollow_wear.
Optional: flange_height, uneven_wear, slid_flat_depth, buildup_height. Axle: axle_middle_wear.

Manual defect rules (rejectable): chip deeper than 10 mm or longer than 50 mm; vertical flange
undercut higher than 18 mm; local rim widening over 5 mm; ring groove at flange root deeper than
1 mm, on the 1:3.5 taper deeper than 2 mm or wider than 15 mm; any crack.

## Decisions

- **Stack:** Python 3.14, uv, FastAPI, async SQLAlchemy 2.0 + asyncpg, Alembic, Postgres.
  Tests: pytest on real Postgres via testcontainers, migrations applied in tests. Ruff.
- **Layout:** monorepo, `backend/` now, `frontend/` later, one `docker-compose.yml`.
- **Language:** code, API, README in English; norm names kept in Russian.
- **Measurements in long form** (`component, parameter, value_mm`) with CHECK parameter↔component.
- **Violation → defect automatically,** in the same transaction, linked to the measurement.
- **Defect status:** `open → in_repair → closed`, `open → closed` only with reason `false_positive`.
  No reopening (a new finding is a new defect). Closing requires a comment.
  Only master changes status. Every transition goes to `defect_status_history`.
- **Inspections are immutable.** Admin voids with a reason; its auto-defects close as `false_positive`.
- **Installations history** (`WheelsetInstallation`); no Wagon CRUD entity.
- **Roles:** inspector (inspections, manual defects), master (wheelsets, installations, defect
  status), admin (users, workshops, voiding, API keys), agent (read-only via API key).
  First admin via CLI; no self-registration.
- **Auth:** JWT access 15 min (in memory on the client) + refresh 7 days in httpOnly cookie.
  Agent uses `X-API-Key` (hash stored).
- **Photos:** local volume behind a `PhotoStorage` protocol; jpeg/png by magic bytes, ≤ 10 MB.
- **Lists:** `limit/offset` pagination, filters by status, wagon, dates.
- **Agent integration:** defect-analysis-agents calls REST read-only:
  `get_wheelset_history(number)`, `get_wagon_wheelsets(wagon_number)`.

## Out of scope (v1)

- Repair release norms (ТР, ДР; РД ВНИИЖТ 27.05.01-2017).
- Full NDT records (method, zone, flaw detector, result).
- Distance between inner wheel faces (not in 808-2022; norm source not confirmed).
- Passenger wagons, 1435 mm gauge.
- React frontend (stage 2).
