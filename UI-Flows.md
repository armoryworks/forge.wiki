[`docs/ui-flows/`](https://github.com/armoryworks/forge/tree/main/docs/ui-flows) describes each feature's complete UI structure — screens, routes, dialogs, user flows and a UX analysis. It exists to train the in-app help system and to onboard humans, and it complements [[Feature Reference]]: the functional reference tells you what a field *means*, the UI flow tells you what the *screen* does.

> These flows describe the **desktop employee shell**. The phone web UI, the native app shell, the shop-floor kiosk and the customer portal are separate surfaces with their own chrome and auth — see [[App Surfaces]].

| # | Flow | Doc |
|---|---|---|
| 00 | App Shell & Navigation | [00-app-shell.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/00-app-shell.md) |
| 01 | Dashboard | [01-dashboard.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/01-dashboard.md) |
| 02 | Kanban Board | [02-kanban.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/02-kanban.md) |
| 03 | Backlog | [03-backlog.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/03-backlog.md) |
| 04 | Planning Cycles | [04-planning.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/04-planning.md) |
| 05 | Parts Catalog | [05-parts.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/05-parts.md) |
| 06 | Inventory | [06-inventory.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/06-inventory.md) |
| 07 | Assets | [07-assets.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/07-assets.md) |
| 08 | Quality Control | [08-quality.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/08-quality.md) |
| 09 | Leads (CRM Pipeline) | [09-leads.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/09-leads.md) |
| 10 | Customers | [10-customers.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/10-customers.md) |
| 11 | Quotes (Estimates) | [11-quotes.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/11-quotes.md) |
| 12 | Sales Orders | [12-sales-orders.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/12-sales-orders.md) |
| 13 | Purchase Orders | [13-purchase-orders.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/13-purchase-orders.md) |
| 14 | Shipments | [14-shipments.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/14-shipments.md) |
| 15 | Invoices ⚡ (Standalone Mode) | [15-invoices.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/15-invoices.md) |
| 16 | Payments ⚡ (Standalone Mode) | [16-payments.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/16-payments.md) |
| 17 | Expenses | [17-expenses.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/17-expenses.md) |
| 18 | Time Tracking | [18-time-tracking.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/18-time-tracking.md) |
| 19 | Vendors | [19-vendors.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/19-vendors.md) |
| 20 | Reports (Dynamic Builder) | [20-reports.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/20-reports.md) |
| 21 | Calendar | [21-calendar.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/21-calendar.md) |
| 22 | Chat | [22-chat.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/22-chat.md) |
| 23 | AI Assistant | [23-ai-assistant.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/23-ai-assistant.md) |
| 24 | Shop Floor / Worker View | [24-shop-floor.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/24-shop-floor.md) |
| 25 | Admin Panel | [25-admin.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/25-admin.md) |
| 26 | Account & Employee Self-Service | [26-account-employee.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/26-account-employee.md) |
| 27 | Notifications | [27-notifications.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/27-notifications.md) |
| 28 | Authentication Flows | [28-authentication.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/28-authentication.md) |

### Cross-cutting

| Doc | Covers |
|---|---|
| [dialogs-spatial-guide.md](https://github.com/armoryworks/forge/blob/main/docs/ui-flows/dialogs-spatial-guide.md) | When a dialog is the right answer, and where it comes from spatially |

---

Related UI documentation in the umbrella repo:

- [`docs/ui-components.md`](https://github.com/armoryworks/forge/blob/main/docs/ui-components.md) — the shared component library
- [`docs/entity-detail-pattern.md`](https://github.com/armoryworks/forge/blob/main/docs/entity-detail-pattern.md) — the tabbed entity-detail page pattern every major record follows
- [`docs/workflow-pattern.md`](https://github.com/armoryworks/forge/blob/main/docs/workflow-pattern.md) — the workflow narrative model behind multi-step screens
- [`docs/ux/concurrency-conflict-ux.md`](https://github.com/armoryworks/forge/blob/main/docs/ux/concurrency-conflict-ux.md) — what a user sees when two people edit the same record
