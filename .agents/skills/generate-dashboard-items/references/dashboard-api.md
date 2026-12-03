# Dashboard API reference (NAE 7.1.1)

Extract of the dashboard part of `ActionDelegate` and the body classes it uses.
Source: `../application-engine` at tag `v7.1.1`. Line numbers point into
`application-engine/src/main/groovy/com/netgrif/application/engine/petrinet/domain/dataset/logic/action/ActionDelegate.groovy`.
Body classes live in `nae-object-library`, package
`com.netgrif.application.engine.objects.workflow.domain.menu.dashboard`. When
the NAE image version in `docker-compose.yaml` changes, re-check this file
against the source.

## Contents

- Process template
- Dashboard methods
- DashboardItemBody
- DashboardManagementBody
- Constants
- Engine quirks
- Deprecated, do not use

## Process template

Passes `validate_process` (Petriflow 1.0.9, schema, semantic rules and the
static compile of the action) and was run on NAE 7.1.1 (2026-12-03): the first
deploy creates the tile, a re-deploy updates it, `main_dashboard` keeps the
tiles already there. `action1` creates or updates one tile that points to a
menu item and lists it in the dashboard `main_dashboard`.
Replace `hello_world`, the identifiers, names and icons with real ones.

```xml
<document xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://petriflow.com/petriflow.schema.xsd">
    <id>hello_world/dashboard_import</id>
    <version>1.0.0</version>
    <initials>HDI</initials>
    <title>Hello World dashboard import</title>
    <icon>device_hub</icon>
    <defaultRole>false</defaultRole>
    <anonymousRole>false</anonymousRole>
    <transitionRole>false</transitionRole>
    <processEvents>
        <event type="upload">
            <id>dashboard_import_upload</id>
            <actions phase="post">
                <action id="action1">
                    <![CDATA[
                    // find reads Elasticsearch, which lags behind a create by about a second:
                    // retry a lookup of something that must exist, then fail visibly
                    def awaitCase = { Closure find, String what ->
                        for (int attempt = 0; attempt < 5; attempt++) {
                            def found = find()
                            if (found != null) return found
                            Thread.sleep(2000)
                        }
                        throw new IllegalStateException("${what} not found after 5 attempts".toString())
                    }

                    // Tile that opens the menu item hello_world_cases
                    def menuItem = awaitCase({ findMenuItem("hello_world_cases") }, "menu item hello_world_cases")

                    def tileName = i18n("Hello cases", ["sk": "Hello prípady", "en": "Hello cases"])
                    def tile = new com.netgrif.application.engine.objects.workflow.domain.menu.dashboard.DashboardItemBody(
                            "hello_world_tile", menuItem.stringId as String, "emoji_people", tileName, true)
                    tile.setInheritIcon(false) // keep the icon of the body, not the one of the menu item
                    tile.setInheritName(false) // keep the name of the body
                    tile.setActive(false) // the engine sets it to true when the item is finished
                    tile.setIconColor("blue")

                    // create the tile, or update it on a re-deploy (NAE 7.1.0 and newer)
                    def tileCase = findDashboardItem("hello_world_tile")
                    if (tileCase == null) {
                        tileCase = createDashboardItem(tile)
                        // wait until the tile is searchable, so a re-deploy right after this one finds it
                        // instead of creating a duplicate
                        awaitCase({ findDashboardItem("hello_world_tile") }, "dashboard item hello_world_tile")
                    } else {
                        tileCase = updateDashboardItem(tileCase, tile)
                    }

                    // Dashboard: create when missing, then merge the tile into the existing ones
                    def dashboardCase = findDashboardManagement("main_dashboard")
                    if (dashboardCase == null) {
                        dashboardCase = createDashboardManagement(new com.netgrif.application.engine.objects.workflow.domain.menu.dashboard.DashboardManagementBody("main_dashboard", i18n("Main", ["sk": "Hlavná", "en": "Main"])))
                    }
                    // keep the tiles already there; the key order is the tile order
                    def items = new LinkedHashMap<String, com.netgrif.application.engine.objects.petrinet.domain.I18nString>()
                    def existing = dashboardCase.dataSet["dashboard_item_list"].options
                    if (existing != null) {
                        items.putAll(existing as Map<String, com.netgrif.application.engine.objects.petrinet.domain.I18nString>)
                    }
                    items.put(tileCase.stringId as String, tileName as com.netgrif.application.engine.objects.petrinet.domain.I18nString)

                    def dashboard = new com.netgrif.application.engine.objects.workflow.domain.menu.dashboard.DashboardManagementBody()
                    dashboard.setDashboardItems(items)
                    dashboard.setSimpleDashboard(true)
                    dashboard.setProfileDashboard(true)
                    dashboard.setLogoutDashboard(true)
                    updateDashboardManagement(dashboardCase, dashboard)
                    ]]>
                </action>
            </actions>
        </event>
    </processEvents>
    <transition>
        <id>noop</id>
        <x>100</x>
        <y>100</y>
        <label>Dashboard import</label>
    </transition>
</document>
```

Notes:
- The schema requires at least one `<transition>`; `noop` has no roles, and
  `defaultRole`/`anonymousRole` are `false`, so no one can create a case of
  the import.
- `dashboardCase.dataSet["dashboard_item_list"].options` is the map
  `item stringId -> I18nString` of the current tiles; its key order is the
  tile order. Put the tile name (`I18nString`) as the value, not
  `tileCase.title`: that is a `String` and the case title does not change on
  update.
- The casts (`as String`, `as Map<...>`, `as I18nString`) are needed by the
  static type check of `validate_action` / `validate_process`, which does not
  know the return types of `i18n` and `createDashboardItem`.
- `updateDashboardManagement` computes `menuItemsToDashboardItems` itself from
  the item cases; do not set it.
- To manage several dashboards use one action per dashboard.
- The engine test resource `dashboard_management_test.xml` shows the same flow
  with the NAE 6 package names; do not copy them.

## Dashboard methods

| Line | Signature                                                           | Behavior                                                                                                                      |
|------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| 2617 | `Case createDashboardItem(DashboardItemBody body)`                  | Get-or-create by `body.id`: returns the existing item unchanged, or creates it and sets its data. Id is sanitized.            |
| 2625 | `Case findDashboardItem(String identifier)`                         | Item by `item_id`, or null (Elasticsearch search, so a just-created item may appear with a short delay).                      |
| 2633 | `Case updateDashboardItem(Case itemCase, DashboardItemBody body)`   | Writes the body into an existing item, in phases so that the set events of `dashboard_item` do not overwrite icon and name. On a failure it restores the old values and cancels the task. Works since NAE 7.1.0 (NAE-2502), tested on 7.1.1. |
| 2613 | `Case createDashboardManagement(DashboardManagementBody body)`      | Get-or-create by `body.id`. Fills `menuItemsToDashboardItems` from the item cases in `dashboardItems`.                        |
| 2621 | `Case findDashboardManagement(String identifier)`                   | Dashboard by `dashboard_id`, or null.                                                                                         |
| 2629 | `Case updateDashboardManagement(Case managementCase, DashboardManagementBody body)` | Replaces item list, item order and toolbar flags with the body values. Fills `menuItemsToDashboardItems`. |
| 2726 | `I18nString i18n(String value, Map<String,String> translations)`    | Builds a translated name.                                                                                                     |

Menu item methods used with tiles (`findMenuItem`, `createOrUpdateMenuItem`)
are in `generate-menu-import/references/menu-api.md`.

## DashboardItemBody

`@Data @Builder @AllArgsConstructor`, plus a 5-argument constructor. Lombok
names the setters of `boolean isX` fields `setInternal` and `setActive`.

| Field          | Type         | Dataset field   | Meaning                                                                    |
|----------------|--------------|-----------------|----------------------------------------------------------------------------|
| `id`           | `String`     | `item_id`       | Identifier, snake_case, unique in the deployment.                          |
| `menuItems`    | `String`     | `menu_items_list` | `stringId` of the target `menu_item` case (internal tiles).              |
| `isInternal`   | `boolean`    | `is_internal`   | `true`: opens a menu item; `false`: opens `externalUrl`.                   |
| `externalUrl`  | `String`     | `external_url`  | URL of an external tile.                                                   |
| `externalIcon` | `String`     | `external_icon` | See quirks; leave unset.                                                   |
| `iconColor`    | `String`     | `icon_color`    | Icon color.                                                                |
| `itemIcon`     | `String`     | `item_icon`     | Material icon name.                                                        |
| `fontColor`    | `String`     | `font_color`    | Title color.                                                               |
| `fontWeight`   | `String`     | `font_weight`   | Title weight.                                                              |
| `name`         | `I18nString` | `item_name`     | Title; its default value becomes the case title.                           |
| `inheritIcon`  | `boolean`    | `inherit_icon`  | Take the icon from the menu item.                                          |
| `inheritName`  | `boolean`    | `inherit_name`  | Take the name from the menu item.                                          |
| `isActive`     | `boolean`    | `is_active`     | Shown on the dashboard.                                                    |

Constructor: `DashboardItemBody(String id, String menuItems, String itemIcon, I18nString name, boolean isInternal)`.
Other fields default to `null` / `false`. Leave `isActive` `false`: the
engine activates the item when its configuration finishes (see findings).
`toDataSet` writes `item_id` only when `id` is set (since 7.1.0).

## DashboardManagementBody

`@Data @Builder @AllArgsConstructor @NoArgsConstructor`.

| Field                      | Type                       | Dataset field                  | Meaning                                                                       |
|----------------------------|----------------------------|--------------------------------|-------------------------------------------------------------------------------|
| `id`                       | `String`                   | `dashboard_id`                 | Dashboard identifier.                                                         |
| `name`                     | `I18nString`               | `dashboard_name`               | Dashboard title.                                                              |
| `logo`                     | `String`                   | `dashboard_logo`               | Logo path from the frontend assets.                                           |
| `dashboardItems`           | `HashMap<String,I18nString>` | `dashboard_item_list`        | `item stringId -> title`, in display order. Also writes `items_order`.        |
| `menuItemsToDashboardItems`| `HashMap<String,I18nString>` | `dashboard_item_to_menu_item`| Computed by the service; do not set.                                          |
| `simpleDashboard`          | `boolean`                  | `simple_dashboard_toolbar`     | Toolbar with a menu of options.                                               |
| `profileDashboard`         | `boolean`                  | `profile_dashboard_toolbar`    | Toolbar with the profile menu.                                                |
| `languageDashboard`        | `boolean`                  | `language_dashboard_toolbar`   | Toolbar with language selection. See quirks.                                  |
| `logoutDashboard`          | `boolean`                  | `logout_dashboard_toolbar`     | Toolbar with a logout button.                                                 |

Constructor: `DashboardManagementBody(String id, I18nString name)`. The toolbar
flags default to `false` and are always written, `name` is written only when
`id` is set, `logo` only when not null, `dashboardItems` only when not null.

## Constants

| Process                | Process id             | Task        | Fields                                  |
|------------------------|------------------------|-------------|-----------------------------------------|
| `dashboard_item`       | `dashboard_item`       | `configuration` | see DashboardItemBody table         |
| `dashboard_management` | `dashboard_management` | `configure` | see DashboardManagementBody table, plus `add_new_item` |

Both processes ship with the engine (`petriNets/engine-processes/`); they are
not part of the application and must not be redeployed.

## Engine quirks

Read from the 7.1.1 source; the first two are not confirmed on a running NAE
yet. Confirm them in Stage 2 and update this section.

- `DashboardItemBody.toDataSet` writes `externalIcon` (a `String`) into the
  `external_icon` field as `BOOLEAN`. Leave `externalIcon` unset.
- `DashboardManagementBody.toDataSet` writes `languageDashboard` from the
  `profileDashboard` value, so `setLanguageDashboard` has no effect. Use
  `setProfileDashboard` knowing that it also drives the language toolbar, and
  tell the user.
- `createDashboardManagement` and `createDashboardItem` return the existing
  case without applying the body (tested). Use `updateDashboardItem` /
  `updateDashboardManagement` to change an existing one.

## Live test findings

### NAE 7.1.1, starter, 2026-12-03

- The template above: first deploy creates the tile and `main_dashboard`; a
  re-deploy (`replaceExisting`) finds the tile and updates it; a second
  template with another tile id adds a tile and keeps the first one in
  `items_order`.
- **`updateDashboardItem` works** (fixed in 7.1.0, NAE-2502): an existing
  internal tile changed icon, name and icon color, stayed active, its
  `configuration` task was free afterwards, and a second update worked too.
- **`itemIcon` and `name` from the body are applied** to an internal tile when
  `setInheritIcon(false)` and `setInheritName(false)` (a tile created with
  icon `home` kept it; 7.0.3 replaced it with the menu item's icon). External
  tiles were not tested on 7.1.1.
- The case title of a tile stays the name from its creation; an update does
  not change it.
- A failed upload action still leaves the import process deployed: fix the
  action and re-deploy with `replaceExisting`.
- The static type check of `validate_process` rejects
  `new LinkedHashMap(options ?: [:])` and untyped values from `i18n` and
  `tileCase.title`; see the casts in the template.

### Still valid from NAE 7.0.3 (2026-10-28)

- The engine imports `dashboard_item` and `dashboard_management` only when
  `netgrif.engine.dashboard.enabled=true` (set in the starter
  `docker-compose.yaml`). Without it `createDashboardItem` fails with
  `Could not find the process for the Case from provided inputs on case creation`.
- `find*` methods search Elasticsearch, which indexes a new case about a second
  after the create. A lookup right after a create can return null, and
  `createDashboardItem` then creates a second item with the same id. The
  template therefore retries lookups with `awaitCase` (5 attempts, 2 s apart,
  then an exception) and waits for a new tile to be searchable before the
  action ends.
- Keep `setActive(false)` on create and update: `configuration_finish` sets it
  to true itself.
- A case deleted with `delete_case` can stay in Elasticsearch as a ghost
  document (seen again on 7.1.1). While a ghost with the same `item_id` exists,
  `createDashboardItem` does not find the item and creates a duplicate on every
  deploy (seen on 7.0.3: 1 to 4 items). Delete the ghost in Elasticsearch, or
  reset the database.
- `delete_case` of the engine MCP needs the full case id including the
  process prefix (`<shortProcessId>-<objectId>`).

## Deprecated, do not use

- NAE 6 package `com.netgrif.application.engine.menu.domain.dashboard`
  (`DashboardItemBody`, `DashboardManagementBody`).
- Setting `menuItemsToDashboardItems` by hand.
- Case ids copied from a local database; look the cases up by identifier.
