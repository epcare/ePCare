# Menu Tile Privileges

How access control works for the app menu tiles (the icon grid under the
search bar on the home page), and how to configure which users see which
tiles.

## Overview

Every menu tile is hidden unless the logged-in user holds the privileges
required for it. There are two sources of tiles, and both are gated the
same way:

| Tile source | Where privileges are declared |
| --- | --- |
| **Config tiles** — the `menuItems` array in the `@ugandaemr/esm-ugandaemr-app` frontend config | A `privileges` array on each item |
| **Extension tiles** — components registered on the `app-menu-item-slot` by other frontend modules | The extension's `privileges` field in its `routes.json`, or `Display conditions > privileges` set via config |

Filtering is done by the OpenMRS SPA framework's `userHasAccess`, so both
sources behave identically:

- Privileges are matched by **privilege display name** (exact string match
  against the privileges the user's roles grant).
- If an item lists several privileges, the user must hold **ALL** of them.
- **System Developers** (users with the `System Developer` role) see every
  tile regardless of configuration.
- Tiles that require privileges stay hidden until the session has loaded,
  so they never flash for unauthorized users.
- Unauthorized tiles are **hidden entirely** — they are never shown
  greyed out or disabled.

## Configuring a config tile

Set `privileges` on an item in the `menuItems` array of the frontend
config (`frontendconfigs/configuration/frontend-config.json` in this
distribution):

```json
{
  "name": "Run Reports",
  "icon": "play",
  "path": "report-builder/run",
  "privileges": ["Run Reports"]
}
```

Fields per item:

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | yes | Display title of the tile (also used by the menu search) |
| `icon` | yes | Carbon icon name in kebab-case, e.g. `settings`, `report-data` |
| `path` | if no `href` | Route relative to the SPA base URL |
| `href` | optional | Absolute URL; takes precedence over `path` |
| `privileges` | optional | Privilege display names; user must hold ALL. Omit to show the tile to everyone |
| `online` | optional | Show when online (default `true`) |
| `offline` | optional | Show when offline (default `true`) |

Setting the `menuItems` array replaces the default list entirely, so a
distribution tailors both the tiles and their gates in one place.

## Configuring an extension tile

Extensions contributed to `app-menu-item-slot` by other frontend modules
are filtered by the framework itself. Two ways to gate them:

1. **In the contributing module's `routes.json`:**

```json
{
  "name": "my-app-menu-link",
  "component": "myMenuLink",
  "privileges": ["Manage Forms"]
}
```

2. **In the frontend config**, under the slot's extension settings:

```json
{
  "@openmrs/esm-my-module": {
    "app-menu-item-slot": {
      "my-app-menu-link": {
        "Display conditions": {
          "privileges": ["Manage Forms"]
        }
      }
    }
  }
}
```

## Privileges used in this distribution

The current mapping in `frontend-config.json`, with the backend module
each privilege comes from:

| Tile | Privilege | Defined by |
| --- | --- | --- |
| Bed Management | `Edit Beds` | openmrs-module-bedmanagement |
| Supplies Dispensing | `Get Medication Dispense` | openmrs-core REST (medication dispense) |
| Form Builder | `Manage Forms` | openmrs-core |
| System Admin | `Manage Global Properties` | openmrs-core |
| Legacy Admin | `View Administration Functions` | openmrs-core |
| Cohort Builder | `View Cohorts In Cohort Module` | openmrs-module-cohort |
| Form Render | `Add Encounters` | openmrs-core |
| Dispensing | `Get Medication Dispense` | openmrs-core REST (medication dispense) |
| Report Builder | `Manage Reports` | openmrs-module-reporting |
| Run Reports | `Run Reports` | openmrs-module-reporting |
| Billable Services | `App: View Cashier App` | openmrs-module-billing |
| Care Model | `Care Models: View HIV Care` | openmrs-module-caremodels |

To find the exact display name of any other privilege, check
*Admin → Manage Privileges* on the server, or query
`GET /openmrs/ws/rest/v1/privilege`.

### Known gaps

- **Bed Management** is gated on `Edit Beds` because the bed management
  module defines no view-only privilege for beds.
- **Supplies Dispensing** is gated the same as Dispensing
  (`Get Medication Dispense`). If it actually fronts the stock
  management module, one of the `App: stockmanagement.*` privileges may
  be more appropriate.
- The **Care Model** tile points at `care-models-admin`; confirm a
  module in the distribution still registers that route.

## Important limitations

- **Hiding a tile is not access control.** A user who knows the URL can
  still navigate directly to the route. The backend's API-level
  privilege checks remain the real enforcement; the tile gates are a UX
  layer on top.
- **Exact strings matter.** If a configured privilege name does not
  exactly match a privilege's display name on the server, the tile is
  hidden for everyone (except System Developers). This is the failure
  mode to check first when a tile "goes missing" after an upgrade.
- In offline mode, connectivity-based hiding (`online` / `offline`) is
  applied on top of the privilege check.

## Planned expansion

This tile-level privilege gating is the first step of a broader
access-configuration effort. Later phases will introduce a features /
roles / privileges configuration so that implementers no longer have to
guess which roles carry which privileges: the mapping from a feature (a
menu tile or app capability) to the roles that should see it will be
declared and managed as configuration, instead of each tile listing raw
privilege display names by hand.

Until that lands, the tile-level `privileges` arrays above are the
supported way to control visibility.

## Where the implementation lives

- `esm-ugandaemr-app` `src/config-schema.ts` — `menuItems` schema,
  including the `privileges` field.
- `esm-ugandaemr-app` `src/app-menu/app-search-bar/app-search-bar.component.tsx`
  — `MenuItemsGrid`, which renders config tiles (filtered with
  `userHasAccess`) alongside privilege-filtered extension tiles.

The filtering shipped in `esm-ugandaemr-app` commit `278240f` ("Gate
config menu tiles through userHasAccess"); deployed bundles older than
that show config tiles without privilege gating.
