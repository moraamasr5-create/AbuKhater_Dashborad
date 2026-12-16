# Abu Khater Dashboard (orders, pilots, shifts)

The staff-facing control panel for Abu Khater restaurant: the order inbox, pilot (driver) dispatch, shift open and close, reservations, complaints, reports and settings.
Used by three roles in one UI: `admin`, `casher` (cashier, spelled that way in the code and in the database) and `driver`. The navigation each role sees is defined in `src/components/layout/Sidebar.jsx` (`NAV_ITEMS`).
It has no server of its own. It is a static React build that talks to Supabase directly with the anon key, so RLS policies and RPCs are the only thing enforcing anything.

## Architecture

- React 19 and Vite 7, no router: the screen is a tab held in state in `src/App.jsx` (`activeTab`). `@supabase/supabase-js`, `framer-motion`, `date-fns`, `lucide-react` (`package.json`).
- Path to the database: component → `src/context/AppContext.jsx` → `src/services/supabaseService.js` → `src/services/supabase/supabaseClient.js` → Supabase project `htpnxizfqmnnkhemvmdz`, with the anon key from `VITE_SUPABASE_URL` and `VITE_SUPABASE_KEY` (`REACT_APP_*` accepted as fallbacks).
- Business logic lives in Postgres functions called by name from the browser (`create_manual_order`, `transition_order_status`, `verify_order_payment`, `open_shift`, `close_shift`, `toggle_pilot_shift`, `assign_order_to_pilot`, `start_pilot_trip`, `complete_order_delivery`, `fail_order_delivery`, `update_menu_item_status`, `get_menu_items_admin`, `calculate_shift_stats`, `get_my_staff_profile`). The `supabase/` folder is the only committed copy of that SQL, and it is not in apply order (see Known issues).
- Staff sign in with Supabase Auth email and password (`signInStaff`); the role comes from `get_my_staff_profile`, with a direct read of `staff_roles` as fallback.
- Offline: writes pass through `withOfflineSupport`, which queues the call in localStorage and retries up to `MAX_QUEUE_RETRIES = 3` (`src/services/supabaseService.js:12`).

## System map (identical in both repositories)

Both apps are static clients for the same Supabase project, `htpnxizfqmnnkhemvmdz`. Neither app calls the other. Everything they share, they share through this database.

| Entity | Written by | Read by | Owned in the database by |
| --- | --- | --- | --- |
| `menu_items` | Dashboard (`createMenuItem`, `updateMenuItem`, `deleteMenuItem`, `updateMenuItemStatus`) | Menu (nested select), Dashboard | direct table writes; `update_menu_item_status`, `toggle_menu_item_availability`, `get_menu_items_admin` |
| `categories` | Dashboard (`createCategory`, `updateCategory`, `deleteCategory`) | Menu (joined through `menu_items`), Dashboard | direct table writes |
| `menu_item_variants`, `menu_item_option_groups`, `menu_item_options` | nothing in either repository | Menu (nested select) | none |
| `orders`, `order_items` | Menu (`create_order`), Dashboard (`create_manual_order`, `transition_order_status`, `verify_order_payment`, pilot RPCs) | Dashboard (`fetchOrders` with `order_items`), Menu (tracking RPCs, and a realtime subscription on `orders` in the tracking modal) | `create_order`, `create_manual_order`, `transition_order_status` |
| `delivery` (pilots) | Dashboard (insert/update/delete, `toggle_pilot_shift`, `assign_order_to_pilot`) | Dashboard | `toggle_pilot_shift`, `assign_order_to_pilot` |
| `shifts` | Dashboard (`createShift`, `open_shift`, `close_shift`) | Dashboard; `create_order` attaches the open shift | `open_shift`, `close_shift`, `assign_shift_to_order_trigger` |
| `reservations` | Menu (`submit_reservation`) | Dashboard (`fetchReservations`, `updateReservationStatus`, `deleteReservation`) | `submit_reservation` |
| `feedback` | Menu (`submit_feedback`) | Dashboard (`fetchFeedbacks`, `deleteFeedback`) | `submit_feedback` |
| `restaurant_settings` | Dashboard (`updateRestaurantSetting`) | Menu (`settingsService.fetchRestaurantSettings`), Dashboard | `_get_setting` (read helper) |
| `app_config` | Dashboard (`updateAppConfig`) | Dashboard only | none |
| `delivery_zones` | nothing in either repository | Menu (`fetchDeliveryZones`), `create_order` | none |
| `staff_roles` | nothing in either repository (accounts made in the database) | Dashboard (`get_my_staff_profile`, direct read as fallback) | `get_my_staff_profile`, `current_staff_role` |
| `applied_mutations` | database only | database only | `_claim_mutation`, `_finish_mutation` |
| `order_status_history`, `order_assignments` | database only | nothing in either repository | `_log_order_status`, `transition_order_status`, `assign_order_to_pilot` |
| `telegram_logs` | database only | nothing in either repository | `send_telegram_message` |
| Storage bucket `payment-screenshots` | Menu (order and reservation receipts), Dashboard (reservation receipts) | Dashboard (signed URLs) | policies in `supabase/migrations/20261001_phase5_private_storage.sql` |

Rules that hold across both apps:

- The anon key is the only credential either client has. Every server-side rule must be an RPC or an RLS policy; the browser is not trusted.
- Money is computed twice: in the browser for display, and again inside `create_order` for the amount charged. The database wins.
- Order status is one state machine, `_canonical_order_status` in `supabase/canonical_order_state_machine.sql` of the dashboard repo: `pending` → `preparing` → `ready` → `driver_assigned` → `out_for_delivery` → `delivered`, with `failed_delivery` and `cancelled` as exits.
- Neither repository contains a `CREATE TABLE` for `orders`, `order_items`, `menu_items`, `categories`, `menu_item_variants`, `shifts`, `delivery`, `reservations`, `feedback`, `order_status_history` or `order_assignments`. The schema lives in the database, not in git.

## Screens

- `dashboard`: counters and the current shift. Reads `orders` and `delivery`. Admin and cashier.
- `inbox` `src/components/orders/OrderInbox.jsx`: the order list, status moves through `transition_order_status`, payment checks through `verify_order_payment`, manual and call-center orders through `create_manual_order`, and thermal printing through `src/services/printerService.js`. All three roles.
- `pilots` (inline in `src/App.jsx`): the `delivery` table, `toggle_pilot_shift`, `assign_order_to_pilot`, `start_pilot_trip`, `complete_order_delivery`, `fail_order_delivery`, and pay computed in `src/utils/pilotCalculations.js`. Admin and cashier.
- `reservations`: `fetchReservations`, `updateReservationStatus`, `deleteReservation`, receipt images through signed URLs (`src/services/storageService.js`). Admin and cashier.
- `feedback` `src/components/feedback/FeedbackView.jsx`: `fetchFeedbacks`, `deleteFeedback`. Admin.
- `reports` `src/components/reports/ReportsView.jsx`: reads `orders` and `shifts`, calls `calculate_shift_stats`. Admin.
- `settings` `src/components/settings/SettingsView.jsx` and `MenuManagementView.jsx`: `app_config`, `restaurant_settings`, `categories`, `menu_items` and the shift times. Admin.

## Modules that matter

- `src/services/supabaseService.js`: every read and write, the offline queue, and the realtime subscriptions (`orders`, `reservations`, `delivery`, `app_config`, `restaurant_settings`).
- `src/context/AppContext.jsx`: order and pilot state, the shift gate, and the actions the screens call.
- `src/utils/pilotCalculations.js`: the pay rules (15 EGP per 35 attended minutes capped at 600, plus half the delivery fee, or all of it for a private trip).
- `src/utils/shiftGovernance.js`: the operating window in Africa/Cairo, with overnight windows and the admin-only force close.
- `src/utils/safeOrderParser.js`: repairs an order row before it reaches the UI, and parses external orders into `EXT-` ids.
- `src/utils/commercialItemParser.js`: splits a formatted line name back into product, variant and options for printing.
- `src/services/printerService.js`: 80 mm thermal receipts, with HTML escaping and a printed-orders cache.
- `src/services/telegramAlertService.js`: admin action alerts sent from the browser, reading the bot token from `app_config`.
- `supabase/`: the SQL for the functions, policies and triggers, plus the `telegram-order-alert` function folder.

## Local setup

Environment variables actually read by the code: `VITE_SUPABASE_URL` and `VITE_SUPABASE_KEY` (or `REACT_APP_SUPABASE_URL` and `REACT_APP_SUPABASE_KEY`). `.env` is committed in the repository.

```bash
npm install
npm run dev      # vite
npm run build    # vite build -> dist/
npm run preview
npm run lint
```

No Capacitor, no hosting config and no CI in this repository: `dist/` is the deployable output. `supabase/config.toml` and the SQL files are applied to the hosted project by hand or through the Supabase CLI; nothing in the repository records which ones were applied.

## Known issues (verified in this repository)

- `.env` is committed with the project URL and the anon key, and `.gitignore` does not exclude it.
- As the policies are written, settings are open to anyone. `restaurant_settings` grants `FOR ALL` to `anon` with `USING (true) WITH CHECK (true)` (`supabase/restaurant_settings_rls.sql:23`), and `app_config` allows select, insert and update with `USING (true)` (`supabase/shift_governance.sql:38-44`). The anon key is in the repository.
- Zone fees edited here go nowhere. `SettingsView.jsx:123-184` saves them as JSON in `restaurant_settings.fixed_delivery_zones`, while the menu app and `create_order` read the `delivery_zones` table, and nothing in either repository copies one to the other.
- Pilot state has two writers. Lifecycle changes go through RPCs, but `updatePilotState` (`supabaseService.js:678`) and `updateDriverStatus` write the `delivery` row straight from the browser.
- Pay is computed only in the browser. `fetchDeliveryDrivers` hardcodes `balance: 0` and `vehicle: 'موتوسكيل'` (`supabaseService.js:622-623`) because those columns do not exist, so the figures in reports are not stored anywhere.
- The committed SQL cannot be applied in order. There are three different `create_order` bodies (`migrations/20261001_phase9_...`, `migrations/20261001_phase11_...`, `server_authoritative_create_order.sql`), four `close_shift` and four `start_pilot_trip` definitions, and `create_order` calls `public.calculate_delivery_distance_km`, which no file in either repository defines; the one file with a distance helper calls it `_haversine_distance_km`.
- The minimum order is never enforced. `min_order_amount` is a settings row edited at `SettingsView.jsx:175` and read by nothing in either app or in the SQL, and `create_manual_order` accepts `p_delivery_fee` and `p_service_fee` from the caller.
- Pickup and delivery end in the same state: `updateOrderStatus` maps `completed`, `delivered` and `picked_up` all to `delivered` (`supabaseService.js:500`).
- Menu variants and option groups cannot be edited here. `supabaseService` writes `categories` and `menu_items` only; the variant and option tables are read by the menu app and written by nothing in either repository.
- The `telegram-order-alert` edge function is the Supabase starter template and does nothing (`supabase/functions/telegram-order-alert/index.ts`). Actual order alerts come from database triggers (`send_order_to_telegram_fn` in the phase 14.1 migration).

## Intended but not implemented

- Driver balance and vehicle as stored fields, rather than the placeholders in the driver mapping.
- A working edge function for order alerts.
- Editing menu variants and option groups from the dashboard.
