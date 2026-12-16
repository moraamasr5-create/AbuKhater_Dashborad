# REMEDIATION.md — AbuKhater (Dashboard + Menu)

> Status: evidence-based remediation plan. Every task below was verified against the two repositories
> (`AbuKhater_Dashborad` @ `605843d`, `AbuKhater_Menu` @ `5de25ad`) and against the live Supabase project
> `htpnxizfqmnnkhemvmdz` on **2026-12-10, 23:10–23:15 (Africa/Cairo)**.
> This document is written for an AI coding agent (Codex). Execute one task per commit. Do not batch.
>
> **Revision 2 — 2026-12-13, 23:25 (Africa/Cairo):** updated with the owner's decisions (thread
> `phoneconv-01M9GS13JS65TEPZH5RPG831J4`). Driver pay is settled as the code's scheme and the older monthly
> wording is withdrawn (T14); 200 orders/day is confirmed as delivery-only (baseline, T19); supervisor-only
> status recording is recorded as an accepted v1 constraint; the minimum order now covers pickup as well as
> delivery (T05); the planning pack is confirmed to describe AbuKhater itself, not a separate prospect; and
> T06, T07 and T08 became **verify-then-close** gates because the owner reports the secrets were already
> rotated and anonymous read already closed. Nothing else was re-reviewed: the code and live evidence below
> are still the 2026-12-10 review.

---

## الملخص بالعربي

الملف ده خطة إصلاح مقسّمة لمهام مستقلة، كل مهمة فيها مشكلة واحدة وسببها وإصلاحها المحدد واختبار قبول
وطريقة رجوع. الهدف إن Codex ينفّذ مهمة مهمة من غير ما يهد أي حاجة شغالة، ومن غير إضافات أو refactor،
ويوصل لنسخة ديمو أولى قابلة للاختبار بمصدر حقيقة واحد.

**معنى «خلصنا»:** عميل يفتح المنيو، يختار حجم وإضافات وعيش، يطلب، والأوردر يتسجل بنفس السعر اللي شافه
وبنفس الاختيارات اللي اختارها، والمطبخ يطبع الاسم كامل بالحجم، والكاشير يشوف نفس الرقم، ومفيش سر واحد
من أسرار المطعم بيوصل لمتصفح العميل.

### ترتيب المهام

| # | المهمة | الخطورة | المرحلة |
|---|--------|---------|---------|
| T00 | تأكيد حالة الداتابيز الحقيقية قبل أي تعديل | حاجز | P0 |
| T01 | اختيار الحجم والإضافات والملاحظات توصل لـ order_items | حرجة | P0 |
| T02 | نفس العيب في create_manual_order (أوردر الكاشير) | حرجة | P0 |
| T03 | فرق حساب التوصيل بين العميل والسيرفر | عالية | P0 |
| T04 | رسوم المنطقة الثابتة مش بتتحسب أبدًا | عالية | P0 |
| T05 | الحد الأدنى ١٧٥ مش مطبق (توصيل واستلام) | عالية | P0 |
| T06 | تأكيد إن أسرار المطعم مش بتوصل لمتصفح العميل، وبعدها إغلاق الباقي | حرجة أمنية | P0 |
| T07 | تأكيد إن قراءة anon مقفولة على ٧ جداول وview، وبعدها إغلاق الباقي | حرجة أمنية | P0 |
| T08 | تأكيد إن التوكن والسر القديمين ميتين، وتنضيف .env من git | حرجة أمنية | P0 |
| T09 | envPrefix بيمنع أي setup جديد من الإقلاع | عالية | P0 |
| T24 | توكن تجاوز الكابتشا مكتوب في الكود | حرجة أمنية | P0 |
| T10 | menu_availability جدول ميت مكرر | متوسطة | P1 |
| T11 | أربع نسخ من مناطق وأسعار التوصيل | متوسطة | P1 |
| T12 | ثلاث روابط للسواق على orders | متوسطة | P1 |
| T13 | سجلّان لتغيّر حالة الأوردر | متوسطة | P1 |
| T14 | عدادات السواق مكررة | منخفضة | P1 |
| T15 | app_config نسخة تانية من الإعدادات | متوسطة | P1 |
| T16 | مفيش CHECK على أعمدة الحالة | متوسطة | P1 |
| T17 | FK الصنف من غير ON DELETE | منخفضة | P1 |
| T18 | عربون الحجز ١٠٥ متحط في السكيما | منخفضة | P1 |
| T19 | فهارس ناقصة على المسارات الساخنة | متوسطة | P1 |
| T20 | المنيو مش PWA | منخفضة | P2 |
| T21 | وزن الصور والصور من Google Drive | منخفضة | P2 |
| T22 | Leaflet بيتحمّل لكل زائر | منخفضة | P2 |
| T23 | قيم مطعم واحد متحطّة في الكود | منخفضة | P2 |

**ابدأ بـ T00 ثم T01.** الباقي بالترتيب. T01 لوحدها هي الفرق بين منيو وضياع فلوس على ٣١ صنف.

**تحديث ٢٠٢٦-١٢-١٣:** قرارات صاحب المطعم اتسجلت في قسم *Settled owner decisions* فوق. باختصار: الدفع في
الكود صح وميتغيرش (٢٥ ج في الساعة حضور + نص إجمالي التوصيل، يومي)، والـ٢٠٠ أوردر في اليوم توصيل بس ومتأكد،
والمشرف بس هو اللي بيسجل «خرج للتوصيل» و«اتسلم» في النسخة الأولى، والحد الأدنى ١٧٥ على التوصيل والاستلام،
والمطعم اللي الخطة اتكتبت له هو أبو خاطر نفسه. ومهام الأمان T06/T07/T08 بقت «اتأكد إنها مقفولة الأول
وبعدها اقفل الباقي»، ولسه في P0 لحد ما الفحص يتسجل.

### اللي الديمو يقدر يوريه بعد كل مرحلة
- **بعد P0:** طلب كامل من المنيو بسعر صح، بحجم وإضافات وعيش صح، وبيوصل للمطبخ صح، والحد الأدنى ١٧٥ مطبق على التوصيل والاستلام، ومفيش أسرار مكشوفة بعد ما اتأكدنا بالفحص (T06–T08). ده ديمو قابل للعرض على صاحب مطعم.
- **بعد P1:** نفس الديمو بس بمصدر حقيقة واحد لكل رقم، فمفيش تناقض بين شاشة وشاشة.
- **بعد P2:** نفس الديمو على موبايل ضعيف، قابل للتثبيت على الشاشة الرئيسية، وأسرع في أول تحميل.

---

## Settled owner decisions (2026-12-13)

AbuKhater (the owner) answered the open questions on 2026-12-13. These are decisions, not options, and every
task below already reflects them. Do not re-open them, and do not change code to match an older document.

1. **Driver pay — the agreed rule.** A fixed **25 EGP per hour of attendance** (a shift is usually 10 hours)
   plus **half of the total delivery fee** (half of the order service fee), settled **daily**; monthly figures
   only when necessary. The earlier planning pack's scheme (monthly by hours worked + half of that day's orders)
   was wrong and is withdrawn.
   **Open discrepancy — do not resolve it silently.** `pilotCalculations.js` pays 15 EGP per 35 minutes of
   attendance. That is ≈25.7 EGP/hour only if attendance is paid continuously; if it pays completed 35-minute
   blocks, the rounding changes take-home pay. Treat this as a payroll discrepancy to reconcile with the owner
   before any payroll number is trusted. Do not change the formula, and do not change the rule to match the
   formula, until the owner confirms how the blocks are paid.
2. **Volume: ~200 orders a day, delivery only.** Confirmed by the owner, no caveat. Trip batching, ETA and
   driver-assignment work is sized on 200 **delivery** orders/day; pickup and dine-in are not in that number.
3. **Who records the delivery statuses in v1: the supervisor only.** There is no driver app in v1:
   `out_for_delivery` and `delivered` are recorded by the supervisor on the dashboard, on the driver's behalf.
   This is an accepted constraint, and its cost to status accuracy is real and accepted with it: the recorded
   times are the supervisor's entry times, not the driver's actual events, so they lag reality by however long
   the dashboard is unattended (minutes per order, and a whole trip when the supervisor is busy). Per-order
   durations are therefore approximate, any ETA built from them later must be presented as an estimate, and a
   dispute over whether an order was delivered is settled by the supervisor's record alone. Do not turn this
   back into a question, and do not add a driver app to any task below.
4. **Minimum order 175 EGP applies to pickup as well as delivery** (T05).
5. **One system, one restaurant.** The planning pack and this code describe the same system: the restaurant it
   was written for is AbuKhater itself. There is no separate prospect, so nothing below compares a plan for
   one client against code for another — this document is AbuKhater's launch plan.
6. **Security (owner report, 2026-12-13).** The owner reports that before tonight he had already rotated the
   Telegram bot token, rotated the Turnstile secret, and closed anonymous read on the private tables. T06, T07
   and T08 are therefore **verify-then-close gates in P0**, not first-time fixes: each starts by proving the
   hole is shut, with a probe that would catch the claim being wrong, and stays in P0 until that probe's raw
   output is committed.

---

## How to use this document (read this first)

1. Work **one task per commit**, in the order given. Never combine two task IDs in one commit.
2. Before starting any SQL task, complete **T00**. The repository SQL has drifted from production at least
   twice; every function change in this document is a `CREATE OR REPLACE` against the **deployed** body,
   never a re-run of a repo migration file.
3. After each task, run its **Acceptance** block. If it does not pass exactly, do not proceed and do not
   "improve" the fix.
4. Commit message format: `fix(T01): <one line>`. Put the task ID in the message so a reviewer can map
   commit → defect.
5. If the deployed object differs from what this document describes, **stop and report** the difference.
   Do not guess and do not force the repo version onto production.

---

## Global rules — DO NOT

These apply to every task. Violating one of them is worse than leaving the defect open.

- **DO NOT refactor.** No renaming of files, functions, columns, variables, routes or CSS classes.
- **DO NOT restructure `App.jsx`** (dashboard) or `MenuPage.jsx`. They stay as they are.
- **DO NOT add libraries or dependencies.** No state managers, no ORMs, no UI kits, no date libraries.
- **DO NOT add features.** No customers table, no trips, no kitchen stations, no multi-tenant, no
  dashboards, no driver app, no reports, no new screens, no new RPCs unless a task names one explicitly.
- **DO NOT change the schema beyond the exact statements in a task.** No "while I'm here" columns.
- **DO NOT touch files outside the task's listed scope.** If a fix seems to need another file, report it.
- **DO NOT re-run old migration files.** They are history, not state.
- **DO NOT change prices, fees, zones, settings values or menu data** in the live database.
- **DO NOT create test orders in production.** For end-to-end tests use the staging path described in
  T00 (`p_idempotency_key` + a menu item you create for testing, then delete), or intercept the network
  call as the review did.
- **DO NOT reformat** untouched lines. Keep diffs minimal so review stays possible.
- **DO NOT delete** anything marked "keep" in a task, even if it looks unused.
- **DO NOT commit secrets**, and do not print secret values in logs, commit messages or this file.

---

## Confirmed live baseline (2026-12-10 23:10 Africa/Cairo)

Use these numbers as the reference state. Re-check them in T00; if they moved, the tasks still hold but
the acceptance numbers must be recalculated.

```
menu_items                     174 rows  (status: available 159, out_of_stock 2, hidden 13)
menu_item_variants              84 rows across 31 items
items with >=1 variant price != menu_items.price : 31 of 31
menu_item_option_groups          2 rows  ("نوع العيش" required=true on شاورما فراخ; "النوع" required=true on بيبسي)
menu_item_options                6 rows
delivery_zones                  16 rows  (مدينة نصر = 75, مصر الجديدة = 60, المطرية الرئيسي = 20)
orders / order_items / order_status_history / order_assignments : 1 / 3 / 3 / 1
menu_availability                0 rows  (dead table)
applied_mutations              306 rows

restaurant_settings (30 keys) includes:
  delivery_base_fee=25  delivery_base_distance_km=0.5  delivery_per_km_rate=12.5
  delivery_rounding_step=5  max_delivery_distance_km=15  min_delivery_fee=25
  min_order_amount=175  is_restaurant_open=true  require_active_shift_for_orders=false
  payment_service_fee_enabled=true  payment_service_fee_chunk=500  payment_service_fee_per_chunk=10
  reservation_deposit_amount=100  turnstile_enabled=true
  AND: turnstile_secret_key, payment_wallet_number, payment_instapay_ipa, payment_account_name,
       fixed_delivery_zones

app_config (24 keys) includes: TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, test_setting,
  and 18 keys that duplicate restaurant_settings (delivery_base_fee, min_order_amount, ...)

anon read probe (apikey only, no login):
  delivery 1 row · order_items 3 · order_status_history 3 · order_assignments 1 · applied_mutations 306
  app_config 24 · shifts 2 · delivery_zones 16 · restaurant_settings 30
  orders 0 (blocked) · staff_roles 0 (blocked) · menu_availability 0
  reservations 401 · feedback 401 · telegram_logs 401

images: 80 of 174 items point at drive.google.com, 93 items have no image
```

**Operating facts confirmed by the owner on 2026-12-13** (not code facts — the numbers the design must fit):
~200 orders/day, **delivery only** · driver pay **25 EGP per hour of attendance** (a shift is usually 10 hours)
plus **half of the total delivery fee**, settled daily · the **supervisor** is the only person who records
`out_for_delivery` and `delivered`; there is no driver app in v1.

---

# P0 — money is wrong or a secret is exposed

---

## T00 — Confirm the deployed state before touching anything

**Severity:** blocker for every SQL task
**Symptom:** none by itself. This task exists because the repo SQL is not the database.

**Evidence:** `supabase/migrations/20261001_phase9_turnstile_security.sql:70` inserts into
`order_items(item_name, notes)`; `supabase/migrations/20261001_phase11_auth_phone_otp_and_user_orders.sql:413`
inserts into `order_items(product_name, ...)` and the live table has **no** `notes` column at all.
Three different bodies of `create_order` exist in the repo (`server_authoritative_create_order.sql:181`,
`phase9:70`, `phase11:78`). Only one is deployed, and the repo cannot tell you which.

**Minimal change:** no code. Produce evidence.

Run in the Supabase SQL editor and save the raw output into `docs/remediation/PREFLIGHT.md`:

```sql
-- 1. The deployed function bodies (the only source of truth)
select pg_get_functiondef('public.create_order'::regproc);
select pg_get_functiondef('public.create_manual_order'::regproc);

-- 2. Real policy inventory (names matter for DROP POLICY IF EXISTS)
select tablename, policyname, roles, cmd, qual
from pg_policies where schemaname = 'public'
order by tablename, policyname;

-- 3. Tables where RLS is not even enabled
select tablename from pg_tables
where schemaname = 'public' and rowsecurity = false
order by tablename;

-- 4. Actual columns of the tables this plan touches
select table_name, column_name, data_type, is_nullable, column_default
from information_schema.columns
where table_schema = 'public'
  and table_name in ('order_items','orders','delivery','reservations','delivery_zones','restaurant_settings','app_config','menu_items','menu_item_variants','menu_item_options')
order by table_name, ordinal_position;

-- 5. Existing indexes (T19 depends on this)
select tablename, indexname, indexdef from pg_indexes
where schemaname = 'public'
  and tablename in ('orders','order_items','order_status_history','order_assignments','applied_mutations')
order by tablename, indexname;

-- 6. Which constraints already exist on status columns (T16 depends on this)
select conrelid::regclass as tbl, conname, pg_get_constraintdef(oid) as def
from pg_constraint
where contype = 'c' and connamespace = 'public'::regnamespace
order by 1, 2;
```

**Acceptance:** `PREFLIGHT.md` contains all six outputs, committed in one commit.
Confirm in output 1 that the deployed `create_order` contains `v_unit_price := COALESCE(v_menu_item.price`
and does **not** mention `selected_variant`. If it *does* mention it, T01 is already partly done: stop and
report the difference instead of applying the patch blind.

**Rollback:** delete the file.

---

## T01 — Variant, option and note choices never reach the database

**Severity:** critical (money + kitchen ticket wrong on 31 of 174 items)
**Symptom:** customer picks a size, an add-on and writes a note; the order is booked at the base item price,
with the base item name, and the kitchen never learns the size.

**Evidence (code, both repos):**
- `AbuKhater_Menu/src/features/menu/DishDetailModal.jsx:186-209` builds `selected_variant {id,name,price}`
  and `selected_options [{group_id,group_name,option_id,option_name,price_delta}]`.
- `AbuKhater_Menu/src/core/utils/cartUtils.js:59-75` prices the line as variant price + option deltas.
- `AbuKhater_Menu/src/pages/PaymentPage.jsx:170-181` sends both to the order service.
- `AbuKhater_Menu/src/services/api/orderService.js:69-85` forwards `selected_variant`, `selected_options`,
  `notes`, and a composed `name` in `p_items`.
- Deployed `create_order` (`phase11...sql:218-264`) reads only `item_id`, `quantity`, `notes`;
  prices with `v_unit_price := COALESCE(v_menu_item.price, 0.0)` (line 252); stores `v_menu_item.name`
  (line 258); the INSERT at 413-428 writes only `order_id, item_id, product_name, quantity, unit_price,
  total_price`. `selected_variant`, `selected_options` and `notes` are never read.
- Live table: `order_items` columns are exactly `id, order_id, product_name, quantity, unit_price,
  total_price, created_at, item_id`. Nowhere to store the choice.

**Live money impact (verified against the production catalog):** 31 items have variants and **every one**
has at least one variant price different from `menu_items.price`:
`كباب ضاني` base 1000, variants ثمن كيلو 130 / ربع 250 / نصف 500.
`وجبة بروست` base 85, variants 85/125/135/**400**.
`شاورما فراخ` base 85, variants 50/60/60/70/80/85.
`فرخة شيش` base 370, variants نصف 200 / كاملة 370.
`سلطة تومية` base 15, variant كبير 20.
A real production row proves it: `order_items` currently holds `كباب ضاني, unit_price 1000, quantity 5`.
That is 5 × 1000 for an item whose variants are 130–500, with no size recorded.

**Root cause:** the server is authoritative for price (correct) but only knows `menu_items.price`.
The client's richer payload is discarded at the server boundary, and the table has no columns for it.

**Minimal change — one migration + one `CREATE OR REPLACE`:**

New file `supabase/migrations/20261211_phase15_order_item_configuration.sql`:

```sql
-- 1. Where the choice lives
alter table public.order_items
  add column if not exists variant_id   uuid references public.menu_item_variants(id) on delete set null,
  add column if not exists variant_name text,
  add column if not exists options      jsonb not null default '[]'::jsonb,
  add column if not exists notes        text;

-- 2. create_order: same signature, same behaviour, plus variant/option pricing
--    Base the body on pg_get_functiondef output from T00, NOT on the repo file.
```

Inside the item loop, replace the block from the availability check to the `v_validated_items`
append (`phase11...sql:246-263`) with this logic:

1. Read `v_item_elem->'selected_variant'`. If it is an object:
   - resolve by `id` against `menu_item_variants where menu_item_id = v_menu_item.id`;
     if no id, resolve by exact `name` within the same item;
   - if nothing resolves → `RAISE EXCEPTION 'الحجم المطلوب غير موجود للصنف "%": %'`;
   - if `is_available = false` → `RAISE EXCEPTION 'الحجم "%" غير متوفر حالياً.'`.
2. Read `v_item_elem->'selected_options'` (array). For each element, resolve the option by
   `option_id`/`id` or exact `option_name`/`name` **joined to `menu_item_option_groups` and constrained to
   `g.menu_item_id = v_menu_item.id`**. If it does not resolve → raise. If `is_available = false` → raise.
   Accumulate `price_delta` and build the stored array as
   `[{group_id, group_name, option_id, option_name, price_delta}]`.
3. Required-group check: if any `menu_item_option_groups` row for this item has `required = true` and no
   selected option from that group, raise `'يرجى اختيار "%" للصنف "%".'`.
4. Price: `v_unit_price := COALESCE(v_variant_price, v_menu_item.price, 0.0) + COALESCE(v_options_delta, 0);`
5. `v_validated_items` element gains `variant_id`, `variant_name`, `options`.
6. Change the INSERT (line 413-428) to:
   `INSERT INTO public.order_items (order_id, item_id, product_name, quantity, unit_price, total_price, variant_id, variant_name, options, notes)`
   selecting `NULLIF(item->>'variant_id','')::uuid`, `item->>'variant_name'`,
   `COALESCE(item->'options','[]'::jsonb)`, `item->>'notes'` alongside the existing five columns.

Keep `product_name` = the **base** `menu_items.name`. The base identity stays in one column; the
configuration lives in `variant_name` + `options`. Do not put the composed string in `product_name`.

**Dashboard side (same task, because otherwise the ticket still prints the base name):**
`AbuKhater_Dashborad/src/services/supabaseService.js:316-330` maps `order_items` rows to UI items. Compose
the display name there, once, for every screen and every printer:

```js
const cfg = [i.variant_name, ...(i.options || []).map(o => o.option_name)].filter(Boolean);
name: cfg.length ? `${i.product_name} (${cfg.join(' + ')})` : i.product_name,
```

and pass through `notes: i.notes || null`. `printerService.js:62-80` then prints the composed name with no
change of its own.

**Files and functions to touch:** the new migration; `create_order` only; `supabaseService.js` `fetchOrders`
mapping only. Nothing else.

**Out of scope:** `create_manual_order` (T02), the dashboard order form (no variant picker — do not add
one), `raw_payload` shape (leave the existing compact payload as is), reports, menu CRUD screens.

**Acceptance — proves the round trip without writing a production order.**
In the SQL editor, inside one transaction that you roll back:

First get the variant id you will order:
`select id, name, price from menu_item_variants where menu_item_id = '6eaa2900-6204-4129-b78a-917f29b36275';`
(`نصف كيلو` must be 500).

```sql
begin;
select public.create_order(
  p_customer_name => 'اختبار', p_customer_phone => '01000000000',
  p_order_type => 'pickup', p_payment_method => 'cash',
  p_turnstile_token => 'DEV_TEST_BYPASS_TOKEN',
  p_items => '[{"item_id":"6eaa2900-6204-4129-b78a-917f29b36275",
                "quantity":1,
                "selected_variant":{"id":"<id of نصف كيلو>","name":"نصف كيلو"},
                "selected_options":[],"notes":"بدون بصل"}]'::jsonb
);
select product_name, variant_name, unit_price, options, notes
from public.order_items order by created_at desc limit 1;
rollback;
```

Pass = `product_name = 'كباب ضاني'`, `variant_name = 'نصف كيلو'`, `unit_price = 500`, `notes = 'بدون بصل'`.
Then the same call with a bogus variant id must raise, and with `selected_variant` omitted must still book
`1000` (no regression for plain items).

**Rollback:** `drop column variant_id, variant_name, options, notes` is destructive once orders exist.
Roll back by restoring the previous `create_order` body from the T00 capture and leaving the columns in
place (they are nullable/defaulted, so an older body still works).

---

## T02 — Manual orders lose the composed name and the line notes

**Severity:** high (cashier path, same defect family as T01)
**Symptom:** a cashier types `استربس (فينو كبير)`; `order_items.product_name` stores `استربس` and the
cashier's line note is dropped.

**Evidence:** `AbuKhater_Dashborad/src/services/supabaseService.js:421-440` composes
`name + " (variant)" + " + [options]"` and sends `price`. `supabase/server_authoritative_manual_order.sql`
prices the line from `v_menu_item.price` (line 107) and writes `v_menu_item.name` (line 115). The client's
composed name is discarded exactly as in T01.

**Root cause:** identical to T01 — the server re-derives identity from the catalog and has no columns for
the rest. The dashboard has no variant picker (`grep -c variant src/App.jsx` = 0), so this path cannot
express a variant today; what it *can* lose is the cashier's typed name and note.

**Minimal change (after T01's columns exist):**
In `create_manual_order`, in the branch where the item **is** found in `menu_items`, change the insert
values to:
- `product_name` = `COALESCE(NULLIF(trim(item->>'name'),''), v_menu_item.name)`
- `notes` = `item->>'notes'`
- `variant_id` / `variant_name` / `options` = null / null / `'[]'`
- price unchanged: still `v_menu_item.price` (the dashboard cannot supply a variant, so nothing may price
  from one).

**Out of scope:** adding a variant picker to the cashier form, per-line price overrides, `p_delivery_fee`
handling, the offline queue.

**Acceptance:** with a manual order created through the dashboard UI for `استربس`, `order_items.product_name`
must equal exactly what the cashier sees on the ticket, and a typed note must survive in `notes`.
A cashier order for `كباب ضاني` must still book `1000` (base) — this task does not change manual prices.

**Rollback:** restore the previous `create_manual_order` body from T00.

---

## T03 — Client and server compute the delivery fee with different rounding

**Severity:** high (every mid-distance order differs by 5 EGP between the payment screen and the receipt)

**Evidence:**
- Client `AbuKhater_Menu/src/core/utils/calculations.js:39-46`:
  `rawFee = baseFee + Math.ceil(extra * 10) * (perKmRate / 10)` then
  `Math.round(rawFee / step) * step` (round **to nearest**).
- Server `phase11...sql:290-297`: `rawFee = baseFee + (distance - baseDistance) * perKmRate` then
  `ceil(rawFee / step) * step` (round **up**), with no 100 m chunking.

With the live settings (base 25, base distance 0.5, 12.5/km, step 5):
| distance | client | server |
|---|---|---|
| 1.0 km | 30 | 35 |
| 3.0 km | 55 | 60 |
| 5.0 km | 80 | 85 |

**Root cause:** two independent implementations of one formula. The client's 100 m chunking and
round-to-nearest were never the server's rule.

**Minimal change:** make the client compute exactly what the server computes. In
`calculations.js:39-46` replace the body after the `distanceKm <= baseDist` early return with:

```js
const rawFee = baseFee + (distanceKm - baseDist) * perKmRate;
if (roundingStep > 0) return Math.ceil(rawFee / roundingStep) * roundingStep;
return Math.round(rawFee * 100) / 100;
```

Do not change the server. Do not change `calculateServiceFee`.

**Files:** `src/core/utils/calculations.js` only (`getDeliveryFee`).

**Out of scope:** the server's fee logic, `min_delivery_fee` (a setting that exists and is unused — leave it),
zone fees (T04), the distance cap (server 15 km, client reads the same setting).

**Acceptance:** in the running menu, a delivery address 3.0 km away shows **60** on the payment screen, and
the confirmation screen shows **60**. Then run the SQL call from T01 with `p_latitude/p_longitude` for the
same point and confirm `delivery_fee = 60`.

**Rollback:** revert the two lines.

---

## T04 — Fixed-zone delivery fees never apply

**Severity:** high (zone fee 75 is charged as 25; the restaurant eats the difference on every zone order)

**Evidence:**
- Server `phase11...sql:268`: the zone branch requires `p_location_method = 'fixed_zone'`.
- Client `AbuKhater_Menu/src/core/context/CartContext.jsx:15` documents the vocabulary as
  `'gps', 'fixed', 'map'`; `CustomerPage.jsx:107,126` set `'fixed'`; `:417` sets `'map'`;
  the method buttons at `:611-613` are `gps` and `fixed`.
- `orderService.js:101` forwards `delivery_info.method` verbatim.
- So with a zone chosen: method is `fixed`, the zone branch is skipped, `p_latitude`/`p_longitude` are `0`
  (PaymentPage sends `location || {lat:0, lon:0}`), so the server falls to `else` and charges the base 25.
- Live zones: مدينة نصر = 75, مصر الجديدة = 60, المطرية الرئيسي = 20.

**Root cause:** the two sides never agreed on the value of `location_method`.

**Minimal change (both sides, one commit):**
1. Server: in `create_order`, accept both spellings:
   `IF p_location_method IN ('fixed_zone','fixed') AND p_area_id IS NOT NULL AND trim(p_area_id) <> '' THEN`.
2. Client: `orderService.js:101` → `p_location_method: payload.customer?.delivery_info?.method === 'fixed' ? 'fixed_zone' : (payload.customer?.delivery_info?.method || 'gps')`.

The zone id the client sends is `delivery_zones.id` (`CustomerPage.jsx:689-694` uses `zone.id` as the option
value), which matches the server's `id::text = trim(p_area_id)` lookup. No other change is needed.

**Out of scope:** retiring `AREAS_METADATA` or the two `fixed_delivery_zones` JSON copies (T11), the distance
formula, `min_delivery_fee`.

**Acceptance (rolled-back transaction).** Use an item priced at or above `min_order_amount` (175) — e.g.
`كباب ضاني` at 1000 — because T05 now enforces the minimum on delivery too, and a cheap item would raise the
minimum-order error instead of exercising the fee. If T24 is already merged, replace the `p_turnstile_token` line
with `update restaurant_settings set value='false' where key='turnstile_enabled';` as the first statement
inside the transaction (rolled back with everything else):
```sql
begin;
select public.create_order(p_customer_name=>'اختبار', p_customer_phone=>'01000000000',
  p_order_type=>'delivery', p_delivery_address=>'عنوان', p_payment_method=>'cash',
  p_location_method=>'fixed', p_area_id=>'zone-nasr-city',
  p_turnstile_token=>'DEV_TEST_BYPASS_TOKEN',
  p_items=>'[{"item_id":"<any item id>","quantity":1}]'::jsonb);
select delivery_fee, total_amount from public.orders order by created_at desc limit 1;
rollback;
```
Pass = `delivery_fee = 75`. Then the same with `p_area_id => 'zone-heliopolis'` → 60.
UI pass: choosing مدينة نصر shows 75 on the payment screen and 75 on the confirmation.

**Rollback:** restore both lines.

---

## T05 — `min_order_amount = 175` is enforced nowhere

**Severity:** high (a 55 EGP delivery **or pickup** order is accepted; the setting is a lie)

**Evidence:** live `restaurant_settings.min_order_amount = 175`. `grep -rn "min_order"` finds only the
dashboard settings screen (`SettingsView.jsx:111,175`) and the policy list. The deployed `create_order`
never reads it (`phase11...sql:176-189` loads eleven settings, none of them this one), and the menu client
never checks it (`PaymentPage.jsx:48-79`).

**Root cause:** the key was added to settings for the dashboard UI and never wired to a consumer.

**Minimal change:**
1. Server: load `v_min_order := COALESCE(NULLIF(_get_setting('min_order_amount','0'),'')::numeric, 0);`
   next to the other settings, and after the item loop (before the delivery fee block):
   `IF v_min_order > 0 AND v_subtotal < v_min_order THEN
      RAISE EXCEPTION 'الحد الأدنى للطلب % ج.م. الإجمالي الحالي % ج.م.', v_min_order, v_subtotal USING ERRCODE='P0001'; END IF;`
2. Client: in `PaymentPage.jsx`, compute `const minOrder = parseFloat(restaurantSettings?.min_order_amount) || 0;`
   and in the submit handler (`PaymentPage.jsx:233` onwards, the function that opens the OTP modal) return
   early with the same message when `subtotal < minOrder` — for **both** order types.

**Settled (owner, 2026-12-13): the minimum applies to delivery AND pickup.** Do not add
`p_order_type = 'delivery'` back into the condition, and do not exempt pickup on the client: a 55 EGP pickup
order must be refused exactly like a 55 EGP delivery order. There is no business decision left to confirm
here.

**Out of scope:** `min_delivery_fee` (leave unused), cart-page redesign, per-zone minimums,
`create_manual_order` (the cashier path does not enforce the minimum; whether it should was not asked and is
not decided — do not add it here).

**Acceptance:** a delivery cart of 55 EGP → server raises the Arabic minimum-order error and the client
blocks with the same text; a **pickup** cart of 55 EGP → the same error from both sides; a delivery cart of
200 EGP → passes; a pickup cart of 200 EGP → passes.

**Rollback:** remove the two blocks.

---

## T06 — Every customer's browser downloads the Turnstile secret (verify, then close)

**Severity:** critical (secret disclosure + the CAPTCHA can be defeated)
**Symptom:** the CAPTCHA secret, the InstaPay address and the wallet number are readable by anyone, and the
app ships the whole settings table to the browser.

**Status (owner report, 2026-12-13): verify, then close.** The owner says he had already closed anonymous
read on `restaurant_settings` and rotated the Turnstile secret before tonight. Treat that as a claim to
prove, not as done. Step 0 below is the probe that catches it if the claim is wrong. Steps 1–4 still have to
happen either way, because the client still selects the whole table and the whitelist view does not exist
— and if anon read really is already revoked, **the menu's settings call is failing right now**, which makes
steps 1 and 3 the most urgent thing in this document rather than a security cleanup.

**Evidence:**
- `AbuKhater_Menu/src/services/api/settingsService.js:29-31` selects the entire table:
  `.from('restaurant_settings').select('key, value')`.
- `AbuKhater_Dashborad/supabase/restaurant_settings_rls.sql:15-20` creates
  `"Allow anon read restaurant_settings"` for `anon` with `USING (true)`.
- Live, with only the public anon key: `GET /rest/v1/restaurant_settings` returns 30 rows, and the key list
  includes `turnstile_secret_key`, `payment_wallet_number`, `payment_instapay_ipa`, `payment_account_name`.

**Root cause:** one table serves two audiences (staff settings and public settings) and the public audience
gets the whole table.

**Minimal change — verify first, then close:**
0. **Probe before touching anything** (anon key only, no login, from a terminal):
   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -H "apikey: $KEY" -H "Authorization: Bearer $KEY" \
     "$URL/rest/v1/restaurant_settings?select=key,value&limit=1"          # expect 401 or 0 rows
   curl -s -H "apikey: $KEY" -H "Authorization: Bearer $KEY" \
     "$URL/rest/v1/restaurant_settings?select=key&key=eq.turnstile_secret_key" | jq 'length'   # expect 0
   ```
   Rows returned by either call = the claim is wrong, the secret is still readable, and steps 1–4 are a
   first-time fix, not a check. Both closed = record the two responses and the date in
   `docs/remediation/PREFLIGHT.md` and continue anyway; the menu is now depending on a table anon cannot read.
1. New migration: create `public.public_settings` as a view over `restaurant_settings` filtered to a
   **whitelist** of keys, and expose only the view:

```sql
create or replace view public.public_settings as
select key, value from public.restaurant_settings
where key in (
  'is_restaurant_open','working_hours_start','working_hours_end','working_hours_label',
  'delivery_enabled','delivery_base_fee','delivery_base_distance_km','delivery_per_km_rate',
  'delivery_rounding_step','max_delivery_distance_km','min_delivery_fee','min_order_amount',
  'payment_service_fee_enabled','payment_service_fee_chunk','payment_service_fee_per_chunk',
  'reservation_deposit_amount','reservation_service_fee',
  'restaurant_lat','restaurant_lng',
  'payment_instapay_ipa','payment_wallet_number','payment_account_name',
  'turnstile_enabled'
);
grant select on public.public_settings to anon, authenticated;
```
   `turnstile_secret_key` must not appear in the view.
2. Revoke the table read from `anon` (the exact policy name comes from T00's inventory; drop every
   permissive policy on `restaurant_settings` whose roles include `anon`):
```sql
drop policy if exists "Allow anon read restaurant_settings" on public.restaurant_settings;
revoke select on public.restaurant_settings from anon;
```
   Keep the staff policy and the realtime publication untouched.
3. `settingsService.js:29-31` → `.from('public_settings').select('key, value')`. Nothing else in the client
   changes: it already consumes a key/value map.
4. **Side effect you must handle:** `settingsService.subscribeToSettings` (`:84-105`) listens to
   `postgres_changes` on `restaurant_settings`. Realtime honours RLS, so once anon loses SELECT that channel
   goes silent for customers (it must: a change event carries row data). Remove the `restaurant_settings`
   channel from the customer app, keep the `delivery_zones` channel (still public), and refetch the settings
   when the tab regains focus (`window.addEventListener('focus', () => loadSettingsAndZones())` in
   `CartContext`). Without that, an open app keeps the old fees until a reload.

**Out of scope:** rotating the secret (T08), merging `app_config` (T15), the dashboard settings screen
(staff, authenticated — unchanged).

**Acceptance:** with the anon key only, `GET /rest/v1/restaurant_settings` returns 401/0 rows and
`GET /rest/v1/public_settings` returns the whitelist with **no** `turnstile_secret_key`. Paste the raw output
of both calls (keys only, never values) into `docs/remediation/PREFLIGHT.md` next to step 0's probe.
The menu still loads its settings, the payment screen still shows the IPA and the wallet number, and the
dashboard settings screen still saves. Change `delivery_base_fee` from the dashboard while a menu tab is
open, then focus that tab: the new fee must appear (this is the replacement for the lost realtime event).

**Rollback:** `create or replace view` → drop the view, re-create the anon policy, revert the client line.

---

## T07 — anon can read seven operational tables and one view (verify, then close)

**Severity:** critical (driver names and phones, order contents, driver shifts, idempotency cache)
**Symptom:** with the public anon key and no login, a stranger reads operational data.

**Status (owner report, 2026-12-13): verify, then close.** The owner says anonymous read was already closed.
Prove it before dropping any policy: run step 0 below from a terminal with the anon key. A table that still
returns rows is open and needs its fix; a table that returns 401 or an empty array is already closed and needs
nothing but the record. Keep this task in P0 until the probe is clean and its raw output is committed.

**Evidence (live probe, anon key only, 2026-12-10 23:13):**
`delivery` 1 row · `order_items` 3 · `order_status_history` 3 · `order_assignments` 1 ·
`applied_mutations` 306 · `app_config` 24 · `shifts` 2 · `pilot_shift_snapshot` (granted at
`pilot_sync_and_lifecycle.sql:686`, returns 1 row to anon). `delivery_zones` (16 rows) is intentionally public — keep it.
`orders`, `reservations`, `feedback`, `telegram_logs`, `staff_roles` are correctly closed.

**Root cause:** the repo defines staff-only policies for `delivery` and `order_items`
(`server_enforced_authorization.sql:653, :811`, both `TO authenticated`) but the live database still serves
anon, so the deployed state has either a leftover permissive policy or RLS disabled on those tables.
`app_config_select_all` is permissive **by design in the repo** (`server_enforced_authorization.sql:681-684`,
`TO anon USING (true)`), and `applied_mutations` is granted directly (`pilot_sync_and_lifecycle.sql:687`).

**Minimal change — verify first, then close:** for each of `delivery`, `order_items`, `order_status_history`, `order_assignments`,
`applied_mutations`, `app_config`, `shifts`:
0. **Probe the seven tables and the view from a terminal first** (anon key, no login) and paste the raw output
   into `docs/remediation/PREFLIGHT.md`:
   ```bash
   for t in delivery order_items order_status_history order_assignments applied_mutations app_config shifts; do
     printf "%-24s " "$t"
     curl -s -o /dev/null -w "%{http_code}\n" -H "apikey: $KEY" -H "Authorization: Bearer $KEY" \
       "$URL/rest/v1/$t?select=*&limit=1"
   done
   curl -s -w '\npilot_shift_snapshot %{http_code}\n' -H "apikey: $KEY" -H "Authorization: Bearer $KEY" \
     "$URL/rest/v1/pilot_shift_snapshot?select=*&limit=1"
   ```
   `200` with a row = still open, do steps 1–3 for that table. `401` or `[]` = already closed, record it and
   move on. Any table that comes back open contradicts the owner's report; report it before fixing it.
1. `alter table ... enable row level security;`
2. From the T00 policy inventory, `drop policy if exists "<name>" on ...` for **every** policy whose roles
   include `anon` and whose command is `SELECT`.
3. `revoke select on ... from anon;`
4. Keep every `authenticated` staff policy exactly as it is. Keep `delivery_zones` public. Keep
   `menu_items`, `categories`, `menu_item_variants`, `menu_item_option_groups`, `menu_item_options`,
   `public_settings` public.
5. `revoke select on public.pilot_shift_snapshot from anon;` (the view must not bypass the table policy).
6. `revoke insert, update on public.orders, public.order_items from anon;` — the menu never writes these
   directly; `create_order` is `SECURITY DEFINER` and runs as the owner. Verify with
   `grep -rn "from('orders')\|from('order_items')" AbuKhater_Menu/src` that no client insert exists.

**Out of scope:** staff policy redesign, storage buckets, `scratch/` scripts.

**Acceptance:** rerun the T00 probe script — every table above returns 401 or 0 rows, `delivery_zones`
still returns 16. The menu still loads, and the rolled-back `create_order` call from T01 still succeeds
(proving the RPC does not depend on anon table grants).

**Rollback:** re-create the dropped policies from the T00 capture.

---

## T08 — Rotate the exposed secrets and untrack `.env` (verify, then close)

**Severity:** critical
**Symptom:** the Telegram bot token and the Turnstile secret are readable by anyone; `.env` is committed.

**Status (owner report, 2026-12-13): verify, then close.** The owner says the Telegram bot token and the
Turnstile secret were already rotated before tonight. Step 0 proves it or disproves it. The `.env` removal
(step 3) was not part of his report and still has to be done.

**Evidence:**
- `git ls-files | grep -x .env` → `.env`. It contains `REACT_APP_SUPABASE_URL/KEY` and
  `VITE_SUPABASE_URL/KEY`. `.gitignore` has no `.env` entry.
- `app_config` (anon-readable at the 2026-12-10 probe, before the owner's closure) contains `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`
  (`src/services/telegramAlertService.js:67-68` reads them at runtime).
- `restaurant_settings.turnstile_secret_key` is anon-readable today (T06).
- `_verify_turnstile` (`phase11...sql:48`) accepts `'DEV_TEST_BYPASS_TOKEN'` and Cloudflare's three public
  test tokens, so the CAPTCHA can be bypassed by anyone who reads the repo. See T24.

**Minimal change — verify first, then close (owner actions + one commit):**
0. **Prove the old credentials are dead.** This is the check that catches the owner's report being wrong.
   Recover whatever old value you can still reach (git history of `.env`, the previously exposed
   `app_config` / `restaurant_settings` copy, or the owner's own record) and probe it **without printing it**:
   export it into a shell variable and print only the status line.
   ```bash
   # old Telegram bot token -> expect 401 Unauthorized
   curl -s -o /dev/null -w '%{http_code}\n' "https://api.telegram.org/bot${OLD_TG_TOKEN}/getMe"
   # old Turnstile secret -> expect error-codes ["invalid-input-secret"]
   curl -s -X POST 'https://challenges.cloudflare.com/turnstile/v0/siteverify' \
     --data-urlencode "secret=${OLD_TURNSTILE_SECRET}" \
     --data-urlencode 'response=XXXX.DUMMY.TOKEN.XXXX' | jq -r '.error-codes'
   # the value now live must still work -> expect ok:true and the bot username
   curl -s "https://api.telegram.org/bot${LIVE_TG_TOKEN}/getMe" | jq -r '.ok, .result.username'
   ```
   `401` on the old token and `invalid-input-secret` on the old secret = the rotation is real; record the three
   results in `docs/remediation/PREFLIGHT.md` and go to step 3. `200` on the old token, or no error code on
   the old secret = it was never rotated: do step 1 now and re-probe.
1. **Owner (reported already done on 2026-12-13):** revoke the Telegram bot token in BotFather and issue a new
   one; reset the Turnstile secret in the Cloudflare dashboard. Neither can be done by an agent. Repeat it only
   if step 0 shows an old value still alive.
2. Write the new values into `app_config` / `restaurant_settings` with SQL, never in a file or a message.
3. `git rm --cached .env`, add `.env` to `.gitignore`, add `.env.example` with placeholders only.
4. Do **not** rotate the Supabase anon key in this task: it is public by design, it is baked into the
   deployed Vercel build, and RLS (T06/T07) is the boundary that matters.

**Out of scope:** rewriting git history (the anon key stays in history; that is acceptable because it is
public), deleting `scratch/`, changing the deployed environment variables.

**Acceptance:** `git ls-files | grep -x .env` is empty; step 0's probes show the old bot token at 401 and the
old Turnstile secret at `invalid-input-secret`; the restaurant still receives an order notification; the
CAPTCHA still verifies a real order.

**Rollback:** none needed — but record the rotation date in `docs/remediation/PREFLIGHT.md`.

---

## T09 — `envPrefix` strips every `VITE_*` variable

**Severity:** high (anyone following the README gets a blank screen; in production the Turnstile site key is
never loaded and the widget falls back to a hardcoded key)

**Evidence:** `AbuKhater_Menu/vite.config.js:6` sets `envPrefix: 'REACT_APP_'`. `src/core/config/index.js:8-9`
reads `VITE_*` first, `.env.example` documents only `VITE_*`, and `TurnstileWidget.jsx:5-8` falls back to the
literal `0x4AAAAAAFLSA8pS0lQrz1I6`. A fresh clone with a correct `.env` throws "supabaseUrl is required".

**Minimal change:** `vite.config.js:6` → `envPrefix: ['VITE_', 'REACT_APP_'],` (Vite accepts an array, so
existing `REACT_APP_*` builds keep working). Add one line to `.env.example` noting both prefixes are read.

**Out of scope:** deleting the hardcoded site key fallback, Capacitor config, the build chunking.

**Acceptance:** fresh clone → `cp .env.example .env`, fill in the two Supabase values, `npm run dev` → the
menu renders. `npm run build` → no blank page on `npm run preview`, and the Turnstile widget mounts.

**Rollback:** revert the one line.

---

## T24 — The CAPTCHA can be bypassed with a documented string

**Severity:** critical (added by this review; not in the original defect list)
**Symptom:** anyone who reads the repository can submit orders with `p_turnstile_token = 'DEV_TEST_BYPASS_TOKEN'`
and skip Cloudflare entirely.

**Evidence:** `phase11...sql:47-50`:
```
IF p_token IN ('DEV_TEST_BYPASS_TOKEN', '1x00000000000000000000AA', '2x00000000000000000000AA', '3x00000000000000000000AA') THEN
  RETURN true;
```
The three `x0000…AA` values are Cloudflare's **publicly documented** always-pass test keys.

**Root cause:** a development convenience left in the production function.

**Minimal change:** in `_verify_turnstile`, replace that branch with a check against a setting that is
empty in production:
```sql
SELECT value INTO v_dev_bypass FROM public.restaurant_settings WHERE key = 'turnstile_dev_bypass_token';
IF COALESCE(v_dev_bypass,'') <> '' AND p_token = v_dev_bypass THEN RETURN true; END IF;
```
(declare `v_dev_bypass text`). Leave the setting absent in production. Do not add it to `public_settings` (T06).

**Out of scope:** the CAPTCHA itself, the widget, the site key.

**Acceptance:** `create_order` with `p_turnstile_token => 'DEV_TEST_BYPASS_TOKEN'` now raises the CAPTCHA
error; a real browser order still passes. **Note:** every acceptance test in this document that used that
token must switch to running the RPC while `turnstile_enabled` is temporarily `false` inside the same
rolled-back transaction (`update restaurant_settings set value='false' where key='turnstile_enabled';` …
`rollback;`), which changes nothing permanently.

**Rollback:** restore the previous branch from the T00 capture.

---

# P1 — correctness and one source of truth

Each task here removes exactly one duplicate. Do them in order; each is independently committable and
independently revertible. None of them changes a price by itself.

---

## T10 — `menu_availability` is a dead second source of availability

**Severity:** medium
**Symptom:** two places claim to say whether a dish is available; one of them is empty and nobody reads it.

**Evidence:** the table exists (`menu_availability`, PK `item_name` text) and holds **0 rows** live.
`grep -rn "menu_availability"` across `AbuKhater_Menu/src`, `AbuKhater_Dashborad/src` and `AbuKhater_Dashborad/supabase`
returns **no references at all**. Availability is really `menu_items.status`
(`menuService.js:75` filters `hidden`; the deployed `create_order` rejects `unavailable/hidden/out_of_stock`
at line 247).

**Decision:** `menu_items.status` is the single source. `menu_availability` is retired.

**Minimal change:** one migration:
```sql
drop table if exists public.menu_availability;
```
Only after T00 confirms 0 rows. Do not touch `menu_items.status`, its values, or the RPC's availability check.

**Out of scope:** adding `menu_item_variants.is_available` / `menu_item_options.is_available` enforcement
server-side (that is a real gap: the RPC never checks them — record it as a follow-up, do not fix it here).

**Acceptance:** `select * from public.menu_availability` → relation does not exist. The menu still hides the
13 `hidden` items and still shows the 2 `out_of_stock` items as blocked.

**Rollback:** `create table public.menu_availability (item_name text primary key, is_available boolean not null default true, updated_at timestamptz not null default now());`

---

## T11 — Four copies of the delivery zones and their fees

**Severity:** medium (the same area can be priced four different ways)
**Symptom:** a zone fee lives in `delivery_zones`, in `restaurant_settings.fixed_delivery_zones`, in
`app_config.fixed_delivery_zones`, and in a hardcoded array in the dashboard.

**Evidence:**
- `delivery_zones` — 16 rows live, read by the menu (`settingsService.js:54-79`) and by `create_order`
  (`phase11...sql:269-275`). This is the one the server actually charges.
- `restaurant_settings.fixed_delivery_zones` and `app_config.fixed_delivery_zones` — JSON copies.
  `grep -rn fixed_delivery_zones` finds exactly one consumer: the dashboard settings screen
  (`SettingsView.jsx:123-132,184`) which edits the JSON. **Nothing prices from it.**
- `AbuKhater_Dashborad/src/App.jsx:62-86` — `AREAS_METADATA`, 16 hardcoded areas with fees, used by the
  cashier area picker at `App.jsx:1271`. The dashboard never reads `delivery_zones`.

**Decision:** `delivery_zones` is the single source of name and fee. The two JSON copies are retired, and
the dashboard's area picker reads the table.

**Minimal change (three edits, one commit):**
1. Delete the `fixed_delivery_zones` field from `SettingsView.jsx` (the parse block at 123-132 and the entry
   at 184). Leave every other setting field untouched.
2. `delete from restaurant_settings where key = 'fixed_delivery_zones';`
   `delete from app_config where key = 'fixed_delivery_zones';` (after T07/T15 make these staff-only).
3. `App.jsx`: replace the `AREAS_METADATA` constant with a state loaded once from
   `supabase.from('delivery_zones').select('id,name,zone_number,fee').eq('is_active',true).order('zone_number')`,
   and use it at the picker (`App.jsx:1271`) with the same rendering, the same Arabic labels (the table's
   `name`) and the same fee. Keep `MATAREYA_AREAS` derived from it so the rest of the file is untouched.

**Out of scope:** `restaurant_lat/lng` in settings vs `RESTAURANT_COORDS` in `App.jsx:49` (T23), the menu's
`RESTAURANT_LOCATION` constant, adding zones, changing any fee value.

**Acceptance:** `select count(*) from delivery_zones` = 16 before and after; the cashier area dropdown still
lists the same 16 names in the same order with the same fees; a manual order to مدينة نصر carries 75;
`grep -rn fixed_delivery_zones src/` returns nothing.

**Rollback:** re-insert the two JSON keys from the T00 capture and restore the constant.

---

## T12 — Three driver links on one order

**Severity:** medium
**Symptom:** the driver is stored three ways, one of them a name copied from the client, so it goes stale the
day a driver is renamed and can disagree with the assignment.

**Evidence:** `orders` has `pilot_id text`, `pilot_name text`, and `delivery_id bigint references delivery(id)`.
All three are written in two different ways:
- inside the RPCs, from a **parameter**: `pilot_sync_and_lifecycle.sql:414` and
  `server_enforced_authorization.sql:346` both do `pilot_name = p_pilot_name`;
- **directly from the browser**, after the RPC returns: `supabaseService.js:515-531` builds
  `{pilot_id, pilot_name, delivery_id}` from `extraFields` and issues
  `supabase.from('orders').update(...)`, on both the failure and the success path.

The dashboard reads all three (`supabaseService.js:403-405`). The state machine already treats `delivery_id`
as the driver (`canonical_order_state_machine.sql:457`).

**Decision:** `orders.delivery_id` → `delivery.name` is the single source. `pilot_id` and `pilot_name` are
retired (kept as columns for one release, then dropped).

**Minimal change (one commit, deploy order matters):**
1. `supabaseService.js:403-405`: `pilotId: row.delivery_id || null, pilotName: row.delivery?.name || null,`
   (the `delivery:delivery_id(id,name,phone,state)` join already exists at `:298`).
2. Delete the direct writes at `supabaseService.js:515-531`. Before deleting, confirm that assignment goes
   through `assign_order_to_pilot` (server) and that nothing else depends on those two update blocks — the
   comment above them calls itself a fallback for "pilot re-assignment metadata", which the assignment RPC
   already owns. A status transition must never touch the driver.
3. In both RPCs, stop writing the name: delete the `pilot_name = p_pilot_name,` assignment. **Keep the
   `p_pilot_name` parameter** in the signature so callers do not break; it is simply ignored.
4. After (1)–(3) are live for a day: `alter table public.orders drop column if exists pilot_name, drop column if exists pilot_id;`

**Out of scope:** the `pilot_name` snapshot inside `order_status_history` / `status_history` (an audit record
must keep the name as it was at that moment), `order_assignments`, driver pay.

**Acceptance:** assign an order to driver X → `orders.delivery_id` set, `orders.pilot_name` null. Rename X in
`delivery` → every historical order view shows the new name, and the printed driver report shows it too.
Move the same order to `preparing` → the driver on the order does not change.

**Rollback:** re-add the assignment; restore the columns from the T00 schema capture (they are nullable, so
no data loss).

---

## T13 — Two order histories

**Severity:** medium (the jsonb copy grows on the hottest row and can disagree with the table)
**Symptom:** every status change is written twice, in two shapes.

**Evidence:** the trigger `trigger_orders_status_history` (`pilot_sync_and_lifecycle.sql:634-650`) inserts
into `order_status_history`. Independently, `transition_order_status` appends to `orders.status_history` jsonb
(`canonical_order_state_machine.sql:299-307`). The dashboard reads the jsonb copy
(`supabaseService.js:400`), not the table.

**Decision:** `order_status_history` is the single source. `orders.status_history` is retired.

**Minimal change (one commit):**
1. `supabaseService.js:298`: add the relation to the select:
   `.select('*, order_items(*), order_status_history(old_status,new_status,changed_by,created_at), delivery:delivery_id(id,name,phone,state)')`
2. `supabaseService.js:400`: build the timeline from that relation instead of `row.status_history`
   (same array shape the UI already consumes: `{from_status,to_status,changed_at,changed_by_role}`).
3. Remove the `status_history = COALESCE(status_history,'[]'::jsonb) || ...` line from the `UPDATE` in
   `transition_order_status` (leave the rest of that `UPDATE` exactly as it is).
4. After (1)–(3) are live: `alter table public.orders drop column if exists status_history;`

**Out of scope:** the trigger, the history UI, `changed_by` values.

**Acceptance:** move one order `pending → preparing → ready`; `select count(*) from order_status_history
where order_id = <id>` = 3; the dashboard order timeline shows three entries; `orders.status_history` no
longer exists.

**Rollback:** re-add the jsonb append; `alter table orders add column status_history jsonb default '[]'::jsonb;`

---

## T14 — Driver counters duplicated between `delivery` and `delivery_shift_logs`

**Severity:** low (do this one last in P1)
**Symptom:** the same two numbers (`total_minutes`, `orders_count`) are incremented independently in two
tables, at five call sites.

**Evidence:** `delivery.total_minutes/orders_count` and `delivery_shift_logs.total_minutes/orders_count` both
exist. Increments at `canonical_order_state_machine.sql:548,552`, `per_order_trip_start.sql:105`,
`pilot_sync_and_lifecycle.sql:245,348,549`, `server_enforced_authorization.sql:234`.

**Decision:** `delivery_shift_logs` is the ledger (one row per closed session). `delivery.*` becomes a cache
recomputed from it, never independently incremented.

**Minimal change:**
1. Add one helper:
```sql
create or replace function public._refresh_driver_counters(p_delivery_id bigint) returns void
language sql security definer set search_path = public as $$
  update public.delivery d set
    total_minutes = coalesce((select sum(l.total_minutes) from public.delivery_shift_logs l where l.delivery_id = d.id),0),
    orders_count  = coalesce((select sum(l.orders_count)  from public.delivery_shift_logs l where l.delivery_id = d.id),0)
  where d.id = p_delivery_id;
$$;
```
2. Replace each of the five independent increments with `PERFORM public._refresh_driver_counters(<driver id>);`
   **after** the `delivery_shift_logs` row is written. Do not change when the log row is written.

**Out of scope:** the pay formula (`pilotCalculations.js`, its header comment and the per-order share
calculation), the shift caps, `pilot_shift_snapshot` (it already derives `total_minutes_including_active`).
**The pay scheme is settled (owner, 2026-12-13):** 25 EGP per hour of attendance + half of the total delivery
fee, settled daily. `pilotCalculations.js` computes 15 EGP per 35 minutes, which equals ≈25.7/hour only if
attendance is paid continuously; block rounding may change take-home pay. This is an **open payroll
discrepancy, not a settled equivalence**: do not change the formula to match an older document, and do not
describe the code's rate as correct until the owner confirms how the blocks are paid. The acceptance below
still requires the computed pay to come out identical to the value before the change.

**Acceptance (must be done before committing):** open a test shift, assign 2 orders, close the shift.
`delivery.orders_count` must equal `sum(delivery_shift_logs.orders_count)` for that driver, and the driver's
computed pay must be **identical to the value before the change** (record both numbers in the commit message).

**Rollback:** restore the five increments.

---

## T15 — `app_config` is a second settings table

**Severity:** medium
**Symptom:** 24 keys in `app_config`, 18 of which duplicate `restaurant_settings`, plus a leftover
`test_setting`.

**Evidence (live key list):** `app_config` = `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `test_setting`, and
`delivery_base_distance_km, delivery_base_fee, delivery_enabled, delivery_per_km_rate, delivery_rounding_step,
fixed_delivery_zones, is_restaurant_open, max_delivery_distance_km, min_delivery_fee, min_order_amount,
payment_account_name, payment_instapay_ipa, payment_service_fee_chunk, payment_service_fee_enabled,
payment_service_fee_per_chunk, payment_wallet_number, require_active_shift_for_orders,
reservation_deposit_amount, reservation_service_fee, shift_close_time, shift_open_time`.
`restaurant_settings` holds the same keys and is the one the RPCs read through `_get_setting`
(`server_authoritative_create_order.sql:559`).

**Decision:** `restaurant_settings` is the single source for every business setting. `app_config` keeps only
integration secrets (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`).

**Minimal change:** after T11 has removed `fixed_delivery_zones`, and after
`grep -rn "<key>" AbuKhater_Dashborad/src AbuKhater_Menu/src supabase/` returns no reader for a key:
```sql
delete from public.app_config
where key <> 'TELEGRAM_BOT_TOKEN' and key <> 'TELEGRAM_CHAT_ID';
```
Verify first that the Telegram function reads the token from `app_config`
(`phase14_1_telegram_foundation_and_recovery.sql:116`) — it does — and that `telegramAlertService.js:67-68`
is the only client reader.

**Out of scope:** moving the Telegram keys anywhere, the Telegram functions themselves, `SettingsView`.

**Acceptance:** `select key from app_config order by key` → exactly 2 rows. Settings screens still save and
reload. A test order still fires the Telegram notification (check `telegram_logs` for a new row).

**Rollback:** re-insert the deleted rows from the T00 capture (values only; no secrets in the file).

---

## T16 — No `CHECK` on any status column

**Severity:** medium
**Symptom:** the order state machine exists only inside the RPCs; one direct `update` writes any string.

**Evidence (from the live schema dump):** every status column is free text with a default and no constraint:
`orders.status text default 'pending'`, `orders.payment_status text default 'cash_on_delivery'`,
`orders.order_type text`, `delivery.state text default 'off'`, `shifts.status text default 'open'`,
`reservations.status text default 'pending'`, `feedback.status text default 'new'`, `menu_items.status`.
The vocabulary lives in `_canonical_order_status` (`canonical_order_state_machine.sql:116-144`).

**Minimal change — constraints only, added `NOT VALID` so existing rows are never the reason a deploy fails:**
```sql
alter table public.orders add constraint orders_status_chk check (status in
  ('pending','pending_timer','preparing','ready','driver_assigned','out_for_delivery','delivered','failed_delivery','cancelled')) not valid;
alter table public.orders add constraint orders_type_chk check (order_type in ('delivery','pickup','dine_in')) not valid;
alter table public.orders add constraint orders_payment_status_chk check (payment_status in
  ('cash_on_delivery','pending_verification','pending_payment')) not valid;
alter table public.delivery add constraint delivery_state_chk check (state in ('off','available','out')) not valid;
alter table public.shifts add constraint shifts_status_chk check (status in ('open','closed')) not valid;
alter table public.menu_items add constraint menu_items_status_chk check (status in
  ('available','out_of_stock','hidden','paused')) not valid;
```
Before running, confirm each list against the code (T00 output 6 plus `grep`): `pending_timer` **must** stay
in the orders list because the dashboard's grace-period countdown reads it (`OrderInbox.jsx:448-459`), and
`_canonical_payment_status` is the authority for the payment list. If the function maps a value that is not
in the list, add it — do not remove the mapping.

Do **not** validate the constraints (`validate constraint`) in this task. Validation is a later, separate
decision once the data is known clean.

**Out of scope:** enums, changing defaults, changing the RPCs, normalising existing rows, and any
driver-facing status path — in v1 the supervisor is the one who records `out_for_delivery` and `delivered`
(see *Settled owner decisions*); do not add a driver screen or RPC here.

**Acceptance:** `update orders set status = 'banana' where id = <any id>;` fails with a constraint violation;
a normal `transition_order_status` call still works; `create_order` still inserts `pending_timer` successfully.

**Rollback:** `alter table ... drop constraint ...` for each.

---

## T17 — `order_items.item_id` has no `ON DELETE` behaviour

**Severity:** low
**Symptom:** deleting an old menu item either fails or is blocked by history.

**Evidence:** live constraint `order_items_item_id_fkey foreign key (item_id) references menu_items(id)` —
no `ON DELETE`. Deleting a menu item that has ever been ordered raises a foreign-key error.

**Minimal change:**
```sql
alter table public.order_items drop constraint order_items_item_id_fkey;
alter table public.order_items add constraint order_items_item_id_fkey
  foreign key (item_id) references public.menu_items(id) on delete set null;
```
`product_name` and `unit_price` on the line already preserve history, so a null `item_id` loses nothing.

**Out of scope:** the dashboard's delete/soft-delete behaviour, `menu_items.status`.

**Acceptance (rolled back):**
```sql
begin;
insert into menu_items (id,name,price,status) values (gen_random_uuid(),'اختبار حذف',10,'available');
-- order one line referencing it via create_manual_order or a direct insert
delete from menu_items where name = 'اختبار حذف';
select product_name, item_id from order_items where product_name = 'اختبار حذف';
rollback;
```
Pass = the row survives with `item_id = null`.

**Rollback:** re-add the constraint without `ON DELETE`.

---

## T18 — `reservations.deposit_amount` has a hardcoded `DEFAULT 105`

**Severity:** low
**Symptom:** the schema carries one restaurant's deposit, and it disagrees with the setting (live
`reservation_deposit_amount = 100`).

**Evidence:** schema dump: `deposit_amount numeric DEFAULT '105'::numeric`. The booking RPC already resolves
the value from settings (`phase9_turnstile_security.sql:585-589`, `_get_setting('reservation_deposit_amount')`),
so the column default is never the intended path — it is only what a direct insert would silently use.

**Minimal change:**
```sql
alter table public.reservations alter column deposit_amount drop default;
```

**Out of scope:** changing the value 100, the reservation UI, `reservation_service_fee`.

**Acceptance:** `insert into reservations (customer_name) values ('x') returning deposit_amount;` → null.
`submit_reservation(...)` still writes 100 (from settings).

**Rollback:** `alter table public.reservations alter column deposit_amount set default 105;`

---

## T19 — Missing indexes on the hot paths

**Severity:** medium (matters at volume, invisible at 3 orders)
**Symptom:** every order lookup, tracking call and shift screen does a sequential scan.
**Volume to size for (settled, 2026-12-13):** ~200 orders a day, **delivery only**, on one branch — the
owner's confirmed number, not an estimate. Pickup and dine-in are not in it.

**Evidence:** the only indexes defined anywhere in the repo are `idx_orders_user_id`
(`phase11...sql:9`), `idx_applied_mutations_created`, `idx_staff_roles_user_id/role`, and the three
`telegram_logs` indexes. There is **no** index on `orders.customer_phone`, `orders(shift_id, status)`,
`order_items(order_id)`, `order_status_history(order_id)`, `order_assignments(order_id)`, or
`delivery_shift_logs(delivery_id)`. Confirm against T00 output 5 before creating anything.

**Minimal change:**
```sql
create index if not exists idx_orders_customer_phone      on public.orders (customer_phone);
create index if not exists idx_orders_shift_status        on public.orders (shift_id, status);
create index if not exists idx_order_items_order_id       on public.order_items (order_id);
create index if not exists idx_order_status_history_order on public.order_status_history (order_id);
create index if not exists idx_order_assignments_order    on public.order_assignments (order_id);
create index if not exists idx_delivery_shift_logs_driver on public.delivery_shift_logs (delivery_id);
```
Run each statement on its own. Do not use `concurrently` from the SQL editor's transaction context; if you
need it, run it outside a transaction block.

**Out of scope:** query rewrites, partial indexes, dropping any existing index.

**Acceptance:** `select indexname from pg_indexes where schemaname='public'` lists all six; `explain analyze`
on `select * from orders where customer_phone = '01…'` shows an index scan instead of a seq scan.

**Rollback:** `drop index if exists ...` for each.

---

# P2 — demo readiness and the customer app

Nothing in P2 changes money, data or security. It changes how the demo feels on a real phone.
All four tasks are independent of each other.

---

## T20 — The menu is not installable and has no service worker

**Severity:** low
**Symptom:** no manifest, no icon set, no offline shell; the Capacitor app is a webview pointed at the Vercel
URL (`capacitor.config.json` → `server.url`), so the "app" is the website in a frame.

**Evidence:** `public/` contains only `favicon.png` (546 KB) and a `Menu/` folder. `index.html` has no
`<link rel="manifest">`. No `navigator.serviceWorker` registration anywhere in `src/`.

**Minimal change:**
1. `public/manifest.webmanifest`: `name`, `short_name`, `start_url: "/"`, `display: "standalone"`,
   `background_color`/`theme_color` matching the current dark theme, and 192/512 PNG icons generated from
   `logo.png`.
2. `index.html`: `<link rel="manifest" href="/manifest.webmanifest">` plus `theme-color` and
   `apple-touch-icon`.
3. `src/main.jsx`: register a **cache-the-shell-only** service worker (`public/sw.js`) that precaches
   `/`, `/index.html` and the built asset manifest. No API caching, no background sync, no offline orders.

**Out of scope:** offline order queue, push notifications, Capacitor changes, app-store packaging.

**Acceptance:** Chrome on Android (or DevTools → Application) offers "Install app"; with the network offline
the shell loads and shows the app's own error state, not the browser's dinosaur. A submitted order still
requires the network.

**Rollback:** delete the three additions.

---

## T21 — 3.2 MB of bundled images and 80 dishes served from Google Drive

**Severity:** low
**Symptom:** first paint on a slow phone is dominated by three PNGs; most dish photos depend on Drive's
thumbnail redirect.

**Evidence:** `src/assets/banner2.png` = 2,116,679 bytes, `logo.png` = 546,220, `public/favicon.png` =
546,220. Live catalog: 80 of 174 items use `drive.google.com` URLs and 93 have no image at all.

**Minimal change:**
1. Recompress the three bundled assets **in place, same filenames** (banner to ~150 KB at 1080px wide,
   logo to ~40 KB at 256px, favicon to 32×32). No import changes, no code changes.
2. Dish images: keep the existing `normalizeGoogleDriveImageUrl` path, but add `width`/`height` attributes and
   `decoding="async"` where the image tag is rendered so the layout stops jumping.

**Out of scope:** moving the 80 Drive images into Supabase Storage, generating responsive `srcset`, filling
the 93 missing images. That is a content migration, not a fix; schedule it separately.

**Acceptance:** `npm run build` output for `dist/assets` shows the three assets under the targets; the menu
renders identically at 390 px width; Lighthouse "properly size images" no longer flags them.

**Rollback:** restore the originals from git.

---

## T22 — Leaflet loads for every visitor

**Severity:** low
**Symptom:** two unpkg requests (CSS + JS, ~150 KB) on first load for a map most orders never open.

**Evidence:** `index.html:9-10` (CSS) and `index.html:20-21` (JS) load Leaflet 1.9.4 from unpkg with SRI,
unconditionally.

**Minimal change:** remove both tags from `index.html` and load them on demand in `CustomerPage.jsx` only
when the user picks the map method (a 15-line `loadLeaflet()` that appends the same two tags once and resolves
on `load`). The existing code already guards on `window.L` (`CustomerPage.jsx:277,381`), so nothing else
changes.

**Out of scope:** replacing Leaflet, changing the map UI, the GPS path.

**Acceptance:** loading `/` shows no `unpkg.com` request in the network panel; choosing "تحديد على الخريطة"
loads Leaflet and the map renders with the restaurant marker.

**Rollback:** restore the two tags.

---

## T23 — Single-restaurant values baked into the code

**Severity:** low (blocks a second client, not this demo)
**Symptom:** coordinates and payment fallbacks are literals in two apps.

**Evidence:** `AbuKhater_Dashborad/src/App.jsx:49` `RESTAURANT_COORDS` and
`src/components/orders/OrderInbox.jsx:17` (same literal); `AbuKhater_Menu/src/core/constants/index.js:4-7`
`RESTAURANT_LOCATION`; `PaymentPage.jsx:61-62` fall back to a hardcoded InstaPay IPA and wallet number.
The live settings already carry `restaurant_lat`, `restaurant_lng`, `payment_instapay_ipa`,
`payment_wallet_number`, `payment_account_name`.

**Minimal change:**
1. Menu: `RESTAURANT_LOCATION` stays as the fallback, but `CartContext` must prefer
   `restaurantSettings.restaurant_lat/lng` when present (it already reads the settings object).
2. Menu: delete the hardcoded IPA/wallet fallbacks in `PaymentPage.jsx:61-62`; if the setting is missing show
   `—` and block the electronic-payment confirm with a clear message.
3. Dashboard: read the coordinates from `restaurant_settings` where it already loads settings, falling back
   to the existing constant.

**Out of scope:** branding strings, the manager list, the app id, the "Developed by" footer, tenant columns,
multi-branch. Those belong to a productisation project, not to this remediation.

**Acceptance:** changing `restaurant_lat/lng` in settings changes the distance the menu computes without a
redeploy; a missing IPA setting no longer shows a stranger's number.

**Rollback:** revert the four edits.

---

# Dependencies

```
T00  ──> every SQL task (T01,T02,T04,T05,T06,T07,T10,T11,T12,T13,T14,T15,T16,T17,T18,T19,T24)
T01  ──> T02   (T02 writes variant_id/options/notes columns)
T01  ──> T03   (parity can only be true once item prices match; the rounding fix itself is independent)
T01  ──> T13   (both edit the fetchOrders mapping in supabaseService.js — do T01 first, then T13)
T06  ──> T07   (close the settings table before sweeping the rest)
T06  ──> T08   (rotate only after the secret is no longer readable)
T11  ──> T15   (fixed_delivery_zones must be gone before app_config is trimmed)
T12  ──> T13   (both edit supabaseService.js fetchOrders — T12 first)
T14  ──> last in P1 (touches five functions that pay depends on)
T20,T21,T22,T23  independent; any time after P0
```

Everything not listed is independent and can be committed on its own.

---

# Execution order and what the demo can show

| Phase | Tasks | What the demo can honestly show | What it still cannot |
|---|---|---|---|
| **P0** | T00, T01, T02, T24, T03, T04, T05, T06, T07, T08, T09 | A customer picks size, add-ons, bread and a note; the order is booked at the price they saw, with their choices stored and printed on the kitchen ticket; zone fees are right; the minimum order is enforced on delivery **and pickup**; the anon exposure is verified closed by a committed probe (T06–T08), not assumed, and no secret is readable from a browser; a fresh clone runs | Manual orders still price from the base item; two copies of some data still exist |
| **P1** | T10–T19 | The same demo, plus: one source of truth for availability, zones, driver, history, counters, settings; the database refuses invalid statuses; the system stays responsive as orders grow | Images and first-load speed unchanged |
| **P2** | T20–T23 | The same demo on a cheap phone: installable, fast first paint, map only when needed | Nothing multi-tenant; still one restaurant per install |

**The demo is testable when:** P0 is fully merged and the acceptance block of T01 passes on the deployed
project. Do not show a demo with P0 half done — a single variant order is enough to expose the wrong price.

---

# Appendix A — Verification commands

Run these from the repository root with the public anon key. They are read-only.

```bash
URL="https://htpnxizfqmnnkhemvmdz.supabase.co"
KEY="<anon key>"

# 1. anon exposure (T06, T07). Expect 401 or 0 rows for every table except menu/delivery_zones/public_settings
for t in delivery order_items order_status_history order_assignments applied_mutations app_config shifts \
         pilot_shift_snapshot orders reservations feedback telegram_logs restaurant_settings staff_roles; do
  printf "%-24s " "$t"
  curl -s -o /dev/null -w "%{http_code}\n" -H "apikey: $KEY" -H "Authorization: Bearer $KEY" \
    "$URL/rest/v1/$t?select=*&limit=1"
done

# 2. catalog shape (T01). Expect 174 / 84 / 31
curl -s -H "apikey: $KEY" -H "Authorization: Bearer $KEY" "$URL/rest/v1/menu_items?select=id&limit=500" | jq 'length'
curl -s -H "apikey: $KEY" -H "Authorization: Bearer $KEY" "$URL/rest/v1/menu_item_variants?select=id&limit=500" | jq 'length'

# 3. the two required option groups (T01, T02)
curl -s -H "apikey: $KEY" -H "Authorization: Bearer $KEY" \
  "$URL/rest/v1/menu_item_option_groups?select=name,required,menu_items(name)&limit=10" | jq -c '.[]'
```

```sql
-- 4. after T01: a booked line must carry its configuration
select product_name, variant_name, unit_price, options, notes
from public.order_items order by created_at desc limit 5;

-- 5. after T16: the vocabulary is enforced
select conrelid::regclass, conname, pg_get_constraintdef(oid)
from pg_constraint where conname like '%_chk' order by 1,2;

-- 6. after T19: the six indexes exist
select indexname from pg_indexes where schemaname='public'
and indexname in ('idx_orders_customer_phone','idx_orders_shift_status','idx_order_items_order_id',
                  'idx_order_status_history_order','idx_order_assignments_order','idx_delivery_shift_logs_driver');
```

---

# Appendix B — Findings beyond the original defect list

These were verified during this review and are **not** turned into tasks above, either because they need the
owner's decision or because fixing them would mean adding a feature.

1. **Variant and option availability is not enforced server-side.** `create_order` never reads
   `menu_item_variants.is_available` or `menu_item_options.is_available`; only the browser hides them. T01
   adds the variant check as part of its own change; the *option* check should be added in the same block if
   it costs nothing, otherwise log it as a follow-up. A sold-out size is currently orderable by anyone
   calling the RPC directly.
2. **The manual/external order form cannot express a variant at all** (`grep -c variant src/App.jsx` = 0).
   That is a missing feature, not a bug; T02 only stops the loss of the typed name and note.
3. **The dashboard writes the driver onto the order from the browser** (`supabaseService.js:515-531`),
   including `delivery_id`, with a plain table update rather than the assignment RPC. T12 removes the
   `pilot_id`/`pilot_name` writes; whether the `delivery_id` write should also go is a decision for the
   owner, because a cashier reassignment may currently rely on it.
4. **`scratch/` holds 46 committed scripts that talk to production auth**, one of which resets staff
   passwords. They are a real risk (a leaked repository is a staff-account reset kit). Recommendation: move
   the folder out of the repository, not part of any task above.
5. **`Login.jsx:6-10` pre-fills the three staff emails** on the login screen, and every source file carries a
   developer name and phone number. Cosmetic to a demo, embarrassing to a client.
6. **13 hidden items and 93 items without an image** — a content problem, not a code problem. The demo should
   use a curated category rather than the full 174 items.
7. **`min_delivery_fee` exists in settings and is read by nothing.** Left alone deliberately: wiring it would
   change prices, which needs the owner's decision, not a coding agent's.
8. **`menu_items` has no `pricing_model` column**; the commercial type of every dish is inferred from Arabic
   name and category heuristics in `pricingEngine.js:11-77`. Any new dish can silently change how it prices.
   This is the single biggest productisation risk and it is out of scope here.
9. **There is no trips table, no ETA and no kitchen-station model**, and this plan deliberately does not add
   them (Global rules: no new features). Now that volume is settled at ~200 **delivery** orders a day, the
   three gaps that will bite first are: batching several orders per trip (nothing records a trip), an ETA the
   call center can quote (nothing records per-order durations beyond status timestamps, which in v1 are the
   supervisor's entry times), and a collections ledger (driver money is still computed from a formula over
   `delivery_shift_logs`, not recorded as entries). Those are the next project, sized on 200 delivery
   orders/day; they are not part of this remediation.

---

# Decisions the owner must make (do not guess these)

The minimum-order scope was decided on 2026-12-13: **delivery and pickup both** (T05). It is no longer open.
Driver pay is settled too, in favour of the code (see *Settled owner decisions*). What remains:

1. **Retiring duplicates** (T10–T15): each task states which copy survives. The owner should confirm that
   `delivery_zones`, `menu_items.status`, `order_status_history`, `delivery_shift_logs`, `restaurant_settings`
   and `delivery_id` are the survivors before they are enforced.
2. **Dropping columns** (T12, T13): the columns are dropped only after the read path is deployed. The owner
   decides when that is, and whether to keep them as read-only history instead.

---

# Definition of done for the first demo

- [ ] T00 evidence file committed.
- [ ] P0 complete, every acceptance block green on the deployed project.
- [ ] One real order placed from a phone at 390 px width, from menu to confirmation, with a variant, an
      option, a note and a fixed zone.
- [ ] The same order visible in the dashboard with the composed name, and the kitchen ticket printing the
      size.
- [ ] `select product_name, variant_name, unit_price, options, notes from order_items order by created_at desc limit 1;`
      returns the choice the customer made.
- [ ] The anon probe in Appendix A returns no operational data.
- [ ] The T06, T07 and T08 verification probes (the seven tables, `pilot_shift_snapshot`, the dead old token
      and secret) are committed in `docs/remediation/PREFLIGHT.md` with their raw output.
- [ ] A fresh clone of the menu repo runs with only `.env.example` filled in.
