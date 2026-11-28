# Product substitutes (สินค้าทดแทน)

Operator + engineer runbook. App code: kcw-api `docs/substitutes/plan.md` and `src/substitutes/`.

| Item | Value |
|------|--------|
| Live suggestions | ICMAS signals — REMARKS, CODE1+SIZE, เบอร์แท้/โรงงาน 4-case (`suggest.py`) |
| Catalog DB | Supabase `catalog.substitute_groups` / `catalog.substitute_members` |
| Manage UI | PARTS9 Explorer `:8788` → `/parts9/substitutes` |
| Transfer UI | `kcw-transfer` `:8792` — แนะนำทดแทน + prepare **ส่งแทน** |
| Suggest API | `GET /parts9/api/substitutes/suggest/{bcode}` |

---

## Glossary (locked)

| Operator says | Means here | Not |
|---------------|------------|-----|
| L-1 / qtylo -1 / ไม่สั่งซ้ำ / ไม่สต็อก | `ICMAS.QTYMIN < 0` (usually `-1`), **per branch** | Out of stock (`QTYOH2 = 0`) |
| **แนะนำทดแทน / suggestion** | Live ICMAS hints (REMARKS, รหัส+ขนาด, เบอร์แท้/โรงงาน 4 กรณี) | Confirmed catalog / ส่งแทน |
| สินค้าทดแทน / กลุ่มทดแทน / catalog | Operator-**confirmed** mutual peer SKUs | Auto-import from Phase 0 dump |
| ส่งแทน | Prepare ships a **catalog peer** against the request line | Shipping a live-only suggestion |

See also [ICMAS dictionary §6](../dictionaries/kcw-icmas-data-dictionary.md) (`QTYMIN`), §4 (PCODE/MCODE), §7 (CODE1+SIZE), and [transfer.md](./transfer.md).

---

## Two layers (do not mix)

```text
Live suggestion  →  hint only on Transfer / Explorer
Catalog group    →  intentional confirm  →  can ส่งแทน
```

1. **Suggestion** — when ship-from is L-1 or stock &lt; need, UI shows peers from live ICMAS (badges + reason). Does **not** authorize ส่งแทน. Staff must review before use.
2. **Catalog** — operator creates/edits groups in Explorer (or promotes a suggestion). Only catalog peers can be chosen for **ส่งแทน**.

### Part-number compare (live suggestion)

Same logic in Explorer, Transfer, and HQ PO (all call `suggest.py`):

| Case | Meaning |
|------|---------|
| เบอร์แท้ = เบอร์แท้ | source `PCODE` ↔ peer `PCODE` |
| เบอร์โรงงาน = เบอร์โรงงาน | source `MCODE` ↔ peer `MCODE` |
| เบอร์แท้ = เบอร์โรงงาน | source `PCODE` ↔ peer `MCODE` |
| เบอร์โรงงาน = เบอร์แท้ | source `MCODE` ↔ peer `PCODE` |

Also: ignore hyphen / space / case (`011-684` ≡ `011684`); skip empty numbers; dedupe BCODE; keep REMARKS + รหัส+ขนาด; show match reason (แท้=แท้ / แท้=โรงงาน / …).

Do **not** bulk-seed Phase 0 candidates into catalog without human approval. Prefer create/promote in Explorer.

---

## Manage groups (Explorer)

1. Open Explorer (`:8788`) → product detail (แนะนำ + กลุ่ม) or **`/parts9/substitutes`**.
2. Review live suggestions; **เพิ่มเข้ากลุ่ม** to confirm, or create a group manually.
3. Add/remove peer BCODEs (must exist on HQ and/or SYP ICMAS). Optional name/note.

Auth: same LINE cookie / Tailscale gate as other `/parts9/api/*` routes.

API: `/parts9/api/substitutes` — `suggest/{bcode}`, `by-bcode`, groups CRUD. See kcw-api `docs/substitutes/plan.md`.

---

## Transfer: hints + ส่งแทน

### Suggest / prepare hints (read-only)

When ship-from has `QTYMIN < 0` or insufficient `QTYOH2`, transfer UI shows **แนะนำทดแทน (ตรวจก่อนใช้)** with dual stock + source badge + match reason. No ship change yet.

### Prepare ส่งแทน (catalog + confirm)

1. On prepare, type **รหัสส่งแทน** (peer BCODE). Empty = ship request BCODE.
2. If the pair is already in the same catalog group → ship immediately.
3. If not in catalog (but peer exists on ship-from ICMAS) → UI confirms **เพิ่มเข้า catalog แล้วจัดส่ง**; prepare retries with `confirm_add_catalog=true`.
4. TF/SIDET deducts **peer** stock; request line `qty_prepared` still bumps on the **original** line.
5. Receive sees shipped peer with note that it substituted the request SKU.

Peers already in a **different** catalog group are rejected (manage in Explorer).

### Prepare API contract

`POST /transfer/api/requests/{id}/prepare` line items:

| Field | Meaning |
|-------|---------|
| `line_id` | Request line (fulfillment bumps this line) |
| `qty_ship` | Qty on this wave |
| `ship_as_bcode` | Optional peer BCODE; omit/null/same = no substitute |
| `confirm_add_catalog` | Body flag: after UI confirm, create/link catalog pair then ส่งแทน |

Persistence:

- `shipment_lines.bcode` = shipped SKU
- `shipment_lines.requested_bcode` = original request BCODE (when ส่งแทน)
- Event `substitute_ship` `{line_id, from_bcode, to_bcode, qty}`

**Clash (v1):** reject if `ship_as_bcode` equals another request line’s `bcode` on the same transfer.

---

## Migrations

| Migration | Purpose |
|-----------|---------|
| `20260910120000_catalog_substitutes.sql` | `catalog.substitute_*` |
| `20260910130000_transfer_shipment_requested_bcode.sql` | `transfer.shipment_lines.requested_bcode` |

Apply on Supabase before staging E2E for ส่งแทน.

---

## Optional seed import

Phase 0 dump (`initial-seed-candidates.md`) is **review material only**. If ops ever exports an approved CSV:

```bash
cd /home/hqadmin/projects/kcw-api
.venv/bin/python scripts/load_substitute_seed.py docs/substitutes/approved-seed.csv
.venv/bin/python scripts/load_substitute_seed.py docs/substitutes/approved-seed.csv --apply
```

Default preference: confirm peers via Explorer promote, not bulk seed.

---

## Non-goals

- Relaxing ส่งแทน to accept live-only peers
- Auto-import Phase 0 CSV
- Writing substitutes back into `ICMAS.REMARKS`
- Multi-group membership per BCODE
- Silent auto-pick without preparer confirmation

---

## Changelog

| Date | Change |
|------|--------|
| 2026-11-28 | Part-number live match: 4 cases + normalize hyphen/space/case; reason on Explorer / Transfer / HQ PO |
| 2026-09-11 | Split live suggestions vs confirmed catalog; ส่งแทน catalog-gated |
| 2026-09-10 | Initial runbook |
