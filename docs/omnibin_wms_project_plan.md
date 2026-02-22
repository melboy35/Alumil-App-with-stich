# OmniBin WMS Project Plan (SOP Style)

## Purpose
Deliver OmniBin WMS in gated stages (1–4 + LIVE), with clear acceptance criteria and end-of-stage demos to control go/no-go decisions.

## Scope by Stage

### Stage 1 — Foundation + Infra Setup
| Area | Pages / Modules | Core Tables (CSV now → Supabase later) | Acceptance checklist (Go/No-Go) |
| --- | --- | --- | --- |
| Auth + Roles | Login, Role-based Navigation/Guards | `users`, `roles`, `role_permissions` | Admin/Manager/Storekeeper/Sales/Auditor can log in; menus/actions hide correctly; blocked actions show “Not authorized”. |
| Warehouse Structure | Block config (WH07–WH13), Bin generator/loader | `block_config`, `rack_bins` | `rack_bins_WH07_WH13.csv` loads with no errors; search by `090701` and `091-A-01` finds correct bin. |
| Infra Rack UI | Infra → Rack Map, zone overlays, drawer tabs (WH09/WH10/WH11), bin drill-down | `warehouse_map_zones` (overlay config), `rack_bins` | Map opens; clicking “Profiles” opens tabs WH09/WH10/WH11; rows ordered A→H; bin drill-down shows levels list. |
| Logging (basic) | Activity log viewer | `activity_logs` | Any critical action writes a log row (who/what/when/page). |

**Stage 1 Demo (End-of-Stage):**
1. Role login walkthrough for all personas.
2. Bin import + search proof (`090701`, `091-A-01`).
3. Rack map navigation and bin drill-down.
4. Activity log entries after critical actions.

---

### Stage 2 — Catalog + Label Terminal
| Area | Pages / Modules | Core Tables | Acceptance checklist (Go/No-Go) |
| --- | --- | --- | --- |
| Admin Sync | Admin → XLSX/CSV Sync (Profiles + Accessories) | `catalog_profiles`, `catalog_accessories`, `supplier_master` (optional) | Upload/import works; duplicates handled; search returns expected items. |
| Catalog UI | Catalog → Tabs (Profiles/Accessories), Item details | same as above | Accessories search (code + description) works; Profiles search (description-first suggestions) works; item detail shows correct attributes. |
| Discontinued flow | Discontinued toggle + Alt code link | `catalog_*` columns: `is_discontinued`, `alt_code` | Discontinued items show badge + grey style; alt code redirects properly. |
| Label Terminal | Label templates + export | `print_logs` (optional), storage later | Prints/export in 100×150, 100×75, 50×25; correct code format shown (Profiles `091-A-01`, Accessories `090701`). |

**Stage 2 Demo (End-of-Stage):**
1. Catalog import with duplicate handling.
2. Search scenarios for profile and accessory SKUs.
3. Discontinued item + alternate code redirect.
4. Label output preview for all required paper sizes.

---

### Stage 3 — Bin Hub Operations (Receipt + Ledger)
| Area | Pages / Modules | Core Tables | Acceptance checklist (Go/No-Go) |
| --- | --- | --- | --- |
| Receipt | Bin Hub → Receipt (reasons, doc ref, bin selection) | `stock_moves` (append-only) | Commit creates a movement row; bin balance updates immediately; prevents negative balance. |
| Stock View | Bin contents view + item-by-location | `stock_balances` (materialized) or computed from `stock_moves` | Searching a bin shows all items + qty; searching an item shows all bins + qty. |
| Rules enforcement | Function restrictions | `function_rules`, `rack_bins` | Direct receiving into WH12 (HardPack) is blocked (unless later approved flow); wrong item type to wrong function shows error. |
| Alerts (basic) | Discrepancy warnings | `alerts` | Any invalid adjustment / mismatch creates an alert entry. |

**Stage 3 Demo (End-of-Stage):**
1. Receipt transaction and ledger append proof.
2. Stock by bin + stock by item cross-check.
3. Rule violation examples and user-facing errors.
4. Alert generation on mismatch/invalid attempts.

---

### Stage 4 — Pick → Hard Allocation → Dispatch
| Area | Pages / Modules | Core Tables | Acceptance checklist (Go/No-Go) |
| --- | --- | --- | --- |
| Pick Upload | Dashboard → Pick Upload (manual first) | `picklists`, `picklist_lines` | Create pick list; statuses move Draft→Verified→Authorized (manual verify ok). |
| Issue Stage 1 | Bin Hub → Issue Stage 1 (picking) | `pick_tasks`, `pick_moves` (or `stock_moves` with types) | Pick reserves qty; “free stock” reflects reservations; cannot over-pick. |
| Issue Stage 2 (Hard Allocation) | Move to WH12 work areas (Packing/QA/Staging/Dispatch Lane…) | `hard_allocations`, `stock_moves` | Only WH12 destinations allowed; zones show work-area names; partial lines remain pending; removal requires approval request. |
| Dispatch + DN | Dispatch screen, driver signature, DN status hub | `dn`, `dn_lines`, `dispatch_proofs` | DN Issued triggers final deduction; status flow works (Waiting→In Transit→Signed→Completed). |

**Stage 4 Demo (End-of-Stage):**
1. Create and authorize pick list.
2. Execute picking with reservation visibility.
3. Hard allocation to WH12 work areas only.
4. Dispatch with signature and DN lifecycle completion.

---

### LIVE — Supabase + Governance + Scale
| Area | Pages / Modules | Core Tables | Acceptance checklist (Go/No-Go) |
| --- | --- | --- | --- |
| Supabase migration | Switch data provider CSV→Supabase | all above tables in Supabase | Staging deploy works; data imported; parity checks pass (counts + sample SKUs). |
| Security | Auth + RLS | `users/roles` + RLS policies | RLS blocks cross-role access; API keys not exposed; audit logs immutable. |
| Approvals Hub | Manager approvals for exceptions | `approvals`, `alerts` | Adjustments/pick resets/HA removals require manager approve before ledger changes apply. |
| Monitoring + backup | Error logging + backups | `error_logs`, backup policy | Backups scheduled; error alerts visible; rollback plan documented. |
| Training + rollout | SOP + training | docs + in-app help | Storekeepers can run Receipt→Pick→Dispatch; managers can approve exceptions; go-live checklist signed. |

**LIVE Demo (Go-Live Readiness):**
1. CSV-to-Supabase parity report and smoke test.
2. RLS role test matrix execution.
3. Approval workflow proof for exception paths.
4. Backup/restore drill and incident response walkthrough.
5. Trained-user scenario run from receipt to dispatch.

---

## Go/No-Go Gates
- **Gate 1 (after Stage 1):** Infra rack page + bin search works + permissions work.
- **Gate 2 (after Stage 2):** Catalog + labels usable by warehouse.
- **Gate 3 (after Stage 3):** Receipt + bin-level stock stable with zero negative stock bugs.
- **Gate 4 (after Stage 4):** End-to-end order flow works and DN issuance correctly deducts.
- **LIVE Gate:** Supabase + RLS + approvals + backups ready.

## Milestone Timeline Template (fill with dates)
| Milestone | Target Date | Owner | Demo Required | Gate |
| --- | --- | --- | --- | --- |
| Stage 1 Complete | TBD | TBD | Yes | Gate 1 |
| Stage 2 Complete | TBD | TBD | Yes | Gate 2 |
| Stage 3 Complete | TBD | TBD | Yes | Gate 3 |
| Stage 4 Complete | TBD | TBD | Yes | Gate 4 |
| LIVE Readiness Complete | TBD | TBD | Yes | LIVE Gate |

## Operational SOP (Execution Rhythm)
1. Build against acceptance checklist only.
2. Run stage demo using the checklist and capture evidence (screenshots/log extracts/test outputs).
3. Hold go/no-go review with operations + IT owner.
4. If “Go”, promote stage baseline and unlock next stage scope.
5. If “No-Go”, open blockers list, assign owner/date, and re-demo.
