# Flowline interface

The interface follows the supplied mobile Figma reference, with responsive desktop spacing. Edit `src/main.tsx` for screen content and `src/style.css` for appearance. SVG icons are defined in the `Icon` component; no external icon package is required.

## Screens

- Overview, water usage with period filters and CSV export, and filter health.
- Filter installation confirmation and replacement success screen.
- Monitor details, browser-local rename, and measurement guidance.
- In-app notification history and mark-all-read.
- Bluetooth scan/pairing layouts and alert preference layouts, explicitly labeled as previews.

The top `Try design preview` control uses isolated sample readings. Filter replacement in this mode changes only React state. Switching back to live data restores the server view, and entering preview again resets sample data. It never writes sample data into SQLite.

## Current integration

Live readings use the existing `/api/dashboard`, `/api/filters/replace`, and `/api/notifications/read` endpoints. Charts show current-filter daily history using UTC dates. Earlier filter records remain in the database after replacement but are not returned by the current history endpoint.

The backend does not expose flow rate, a flow trace, or session aggregates. Live screens therefore do not display invented rate/session values. The reference's sample flow graph is available in design preview. Rate telemetry, lifetime chart history, BLE pairing, push delivery, server alert preference integration, and editable calibration require further backend/firmware work.

Monitor names and preview alert preferences persist in browser localStorage. Alert toggles currently do not modify backend alert behavior. Calibration remains controlled by the device payload; no firmware files are modified by this redesign.
