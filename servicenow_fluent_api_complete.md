# servicenow fluent api reference

## overview
servicenow fluent is a domain-specific language (dsl) based on typescript for defining application metadata (`sys_metadata`).  
- replaces ui form entry with code definitions.  
- supports two-way sync: source ↔ servicenow instance metadata.  
- compatible with servicenow ide + servicenow sdk.  

## key features
- **metadata definition**: tables, roles, acls, business rules, atf tests, etc.  
- **two-way synchronization**: updates flow both directions.  
- **apis available**:  
  - access control lists (acls)  
  - application menus  
  - automated test framework tests  
  - business rules  
  - client scripts  
  - cross-scope privileges  
  - lists  
  - properties  
  - records  
  - roles  
  - script actions  
  - script includes  
  - scripted rest apis  
  - service portal widgets  
  - tables  
  - ui actions  
  - ui pages  

⚠️ note: some metadata (e.g., snapshots, ux assets) cannot be expressed in fluent; remain as xml.

## usage
- file extension: `.now.ts`  
- required imports: `@servicenow/sdk/core`  
- can import js modules for server-side logic.  
- external file reference: `Now.include('path/to/file')`  

### directives
- `@fluent-ignore`: suppress warnings/errors  
- `@fluent-disable-sync`: disable sync for specific object  
- `@fluent-disable-sync-for-file`: disable sync for entire file  

---

# api reference

## access control list api

defines access control lists (`sys_security_acl`) that secure parts of an application.  
- use `Acl` object to configure custom acl rules.  
- must include ≥1 of: role, security attribute, condition, or script.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string/number | required. unique id. format: `Now.ID['string' or number]`. |
| `operation` | string | required. operation to secure (`execute`, `create`, `read`, `write`, `delete`, etc.). |
| `type` | string | required. secured object type (`record` default, or `rest_endpoint`, `ui_page`, `processor`, etc.). |
| `active` | boolean | enforce acl. default: true. |
| `adminOverrides` | boolean | allow admins by default. default: true. |
| `script` | script | must resolve true/false. inline, include, or import. not supported for graphql. |
| `description` | string | description. |
| `localOrExisting` | string | `Local` (default) or `Existing`. |
| `decisionType` | string | `allow` (default) or `deny`. |
| `condition` | string | filter query. |
| `roles` | array | roles required. |
| `securityAttribute` | string | predefined security attribute. |
| `table` | string | table name (required for type=record etc). |
| `field` | string | field name, or `*` for all. |
| `name` | string | required if securing non-record type. |
| `$meta` | object | install method. |

### example
```ts
import { Acl, Role } from "@servicenow/sdk/core";

const managerRole = Role({ 
  $id: Now.ID['manager_role'], 
  name: 'x_snc_example.manager' 
})

const adminRole = Role({ 
  $id: Now.ID['admin_role'], 
  name: 'x_snc_example.admin', 
  containsRoles: [managerRole] 
})

export default Acl({
  $id: Now.ID['task_delete_acl'],
  active: true,
  adminOverrides: true,
  type: 'record',
  table: 'task',
  field: 'description',
  operation: 'delete',
  roles: [adminRole, managerRole],
})

## application menu api

defines menus in the application navigator (`sys_app_application`).  
- for general info: *create an application menu*.  
- use `ApplicationMenu` object to create a menu.

### properties
| name      | type             | description |
|-----------|------------------|-------------|
| `$id`     | string or number | **required.** unique id → hashed into `sys_id`. format: `Now.ID['string' or number]`. |
| `title`   | string           | **required.** label for the menu in the navigator. |
| `active`  | boolean          | show/hide the menu. **default:** `true`. |
| `roles`   | array            | role objects or names allowed to access the menu. |
| `category`| reference        | `sys_app_category` record that defines the nav style. define via **Record api**. |
| `hint`    | string           | tooltip text. |
| `description` | string      | what the application/menu is about. |
| `name`    | string           | internal unique name (useful if duplicate titles). |
| `order`   | number           | relative position in navigator. **default:** `100`. |
| `$meta`   | object           | metadata; `installMethod`: `demo` \| `first install`. |

> `$meta.installMethod` values  
> - `demo`: outputs to `metadata/unload.demo` (installed when **Load demo data** is selected).  
> - `first install`: outputs to `metadata/unload` (installed only on first app install).

### example
```ts
import { ApplicationMenu, Record } from "@servicenow/sdk/core";

// menu category record (sys_app_category), referenced by the menu
export const appCategory = Record({
  table: 'sys_app_category',
  $id: Now.ID[9],
  data: {
    name: 'example',
    style: 'border-color: #a7cded; background-color: #e3f3ff;',
  },
})

// the application menu
ApplicationMenu({
  $id: Now.ID['my_app_menu'],
  title: 'My App Menu',
  hint: 'This is a hint',
  description: 'This is a description',
  category: appCategory,
  roles: ['admin'],
  active: true,
})


## automated test framework test api

defines automated tests (`sys_atf_test`) that confirm instance behavior after changes.  
- for general info: automated test framework (atf).  
- use `Test` object to create automated tests with steps.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. format: `Now.ID['string' or number]`. |
| `name` | string | unique name for the test. |
| `description` | string | what the test does. |
| `active` | boolean | whether the test runs. **default:** `true`. |
| `failOnServerError` | boolean | fail if a server error occurs. **default:** `true`. |
| `configurationFunction` | function | the test steps, written as `(atf) => { /* steps */ }`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

> `$meta.installMethod` values  
> - `demo`: output to `metadata/unload.demo` (installed when **Load demo data** is selected)  
> - `first install`: output to `metadata/unload` (installed only on first app install)

### example
```ts
import { Test } from '@servicenow/sdk/core'
import '@servicenow/sdk-core/global'

Test({
  active: true,
  failOnServerError: true,
  name: 'Simple example',
  description: 'An illustrative test written in fluent',
  $id: Now.ID[1],
}, (atf) => {
  atf.form.openNewForm({
    table: 'sn_table_app_reptile_table',
    formUI: 'standard_ui',
    view: '',
  })
  atf.form.setFieldValue({
    table: 'sn_table_app_reptile_table',
    formUI: 'standard_ui',
    fieldValues: { reptiles: 'lizard' as any },
  })
  const output = atf.form.submitForm({ assertType: 'form_submitted_to_server', formUI: 'standard_ui' })
  atf.server.recordValidation({
    recordId: output.record_id,
    table: 'sn_table_app_reptile_table',
    assertType: 'record_validated',
    enforceSecurity: true,
    fieldValues: 'reptiles=lizard',
  })
  atf.server.log({
    log: `Submitted record with sys_id: ${output.record_id} to table ${output.table}`
  })
})


## automated test framework test api — supported test steps

the following test step categories and representative steps are supported.

- **application navigator**
  - `atf.applicationNavigator.applicationMenuVisibility`
  - `atf.applicationNavigator.moduleVisibility`
  - `atf.applicationNavigator.navigateToModule`

- **email**
  - `atf.email.generateInboundEmail`
  - `atf.email.generateInboundReplyEmail`
  - `atf.email.generateRandomString`
  - `atf.email.validateOutboundEmail`
  - `atf.email.validateOutboundEmailGeneratedByFlow`
  - `atf.email.validateOutboundEmailGeneratedByNotification`

- **form**
  - `atf.form.addAttachmentsToForm`
  - `atf.form.clickDeclarativeAction`
  - `atf.form.clickModalButton`
  - `atf.form.clickUIAction`
  - `atf.form.declarativeActionVisibility`
  - `atf.form.fieldStateValidation`
  - `atf.form.fieldValueValidation`
  - `atf.form.openExistingRecord`
  - `atf.form.openNewForm`
  - `atf.form.setFieldValue`
  - `atf.form.submitForm`
  - `atf.form.uiActionVisibility`

- **forms (service portal)**
  - `atf.form_SP.addAttachmentsToForm`
  - `atf.form_SP.clickUIAction_SP`
  - `atf.form_SP.fieldStateValidation_SP`
  - `atf.form_SP.fieldValueValidation_SP`
  - `atf.form_SP.openForm_SP`
  - `atf.form_SP.openServicePortalPage`
  - `atf.form_SP.setFieldValue_SP`
  - `atf.form_SP.submitForm_SP`
  - `atf.form_SP.uiActionVisibilityValidation_SP`

- **dashboards**
  - `atf.reporting.responsiveDashboard`
  - `atf.reporting.responsiveDashboardSharing`

- **rest**
  - `atf.rest.assertJsonResponsePayloadElement`
  - `atf.rest.assertResponseHeader`
  - `atf.rest.assertResponseJSONPayloadIsValid`
  - `atf.rest.assertResponsePayload`
  - `atf.rest.assertResponseTime`
  - `atf.rest.assertResponseXMLPayloadIsWellFormed`
  - `atf.rest.assertStatusCode`
  - `atf.rest.assertStatusCodeName`
  - `atf.rest.assertXMLResponsePayloadElement`
  - `atf.rest.sendRestRequest`

- **server**
  - `atf.server.addAttachmentsToExistingRecord`
  - `atf.server.checkoutShoppingCart`
  - `atf.server.createUser`
  - `atf.server.impersonate`
  - `atf.server.log`
  - `atf.server.recordDelete`
  - `atf.server.recordInsert`
  - `atf.server.recordQuery`
  - `atf.server.recordUpdate`
  - `atf.server.recordValidation`
  - `atf.server.replayRequestItem`
  - `atf.server.runServerSideScript`
  - `atf.server.searchForCatalogItem`
  - `atf.server.setOutputVariables`

- **service catalog**
  - `atf.catalog.addItemToShoppingCart`
  - `atf.catalog.openCatalogItem`
  - `atf.catalog.openRecordProducer`
  - `atf.catalog.orderCatalogItem`
  - `atf.catalog.setCatalogItemQuantity`
  - `atf.catalog.setVariableValue`
  - `atf.catalog.submitRecordProducer`
  - `atf.catalog.validatePriceAndRecurringPrice`
  - `atf.catalog.variableStateValidation`
  - `atf.catalog.validateVariableValue`

- **service catalog (service portal)**
  - `atf.catalog_SP.addItemtoShoppingCart_SP`
  - `atf.catalog_SP.addOrderGuidetoShoppingCart_SP`
  - `atf.catalog_SP.addRowToMultiRowVariableSet_SP`
  - `atf.catalog_SP.navigatewithinOrderGuide_SP`
  - `atf.catalog_SP.openCatalogItem_SP`
  - `atf.catalog_SP.openOrderGuide_SP`
  - `atf.catalog_SP.openRecordProducer_SP`
  - `atf.catalog_SP.orderCatalogItem_SP`
  - `atf.catalog_SP.reviewIteminOrderGuide_SP`
  - `atf.catalog_SP.reviewOrderGuideSummary_SP`
  - `atf.catalog_SP.saveCurrentRowOfMultiRowVariableSet_SP`
  - `atf.catalog_SP.setCatalogItemQuantity_SP`
  - `atf.catalog_SP.setVariableValue_SP`
  - `atf.catalog_SP.submitOrderGuide_SP`
  - `atf.catalog_SP.submitRecordProducer_SP`
  - `atf.catalog_SP.validateOrderGuideItem_SP`
  - `atf.catalog_SP.validatePriceAndRecurringPrice_SP`
  - `atf.catalog_SP.variableStateValidation_SP`
  - `atf.catalog_SP.validateVariableValue_SP`


---

## business rule api

defines server-side scripts (`sys_script`) that run when records are displayed, inserted, updated, deleted, or queried.  
- for general info: classic business rules.  
- use `BusinessRule` to automate logic.

### properties
| name | type | description |
|---|---|---|
| `$id` | string or number | unique id → hashed into `sys_id`. |
| `name` | string | rule name. |
| `table` | string | target table. |
| `script` | script | inline js, `Now.include`, or imported function. |
| `order` | number | execution sequence; lower runs first. **default:** `100`. |
| `active` | boolean | enable/disable. **default:** `true`. |
| `when` | string | `before` (default) \| `after` \| `async` \| `display`. |
| `action` | array | `insert` \| `update` \| `delete` \| `query`. |
| `addMessage` | boolean | show message on run. **default:** `false`. |
| `abortAction` | boolean | abort db transaction. **default:** `false`. |
| `message` | string | message text. |
| `roleConditions` | array | role objects required to run. |
| `condition` | string | js conditional (inline or via `Now.include`). don’t mix with `filterCondition` or `script`. |
| `filterCondition` | string | encoded query for condition. |
| `setFieldValue` | string | encoded field updates. |
| `description` | string | description. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### examples
```ts
import { BusinessRule } from '@servicenow/sdk/core'
import { FunctionExport, FunctionExpression } from '../server/scripts.js'
import DefaultExportFunction from '../server/scripts.js'

// imported function
const BR1 = BusinessRule({
  name: 'exportedFunction',
  table: 'x_snc_table',
  when: 'after',
  action: ['update', 'delete', 'insert'],
  script: FunctionExport,
  order: 100,
  active: true,
  addMessage: false,
  message: '<p>message</p>',
  abortAction: false,
  $id: Now.ID[0],
})

// function expression
const BR2 = BusinessRule({
  name: 'businessrule2',
  table: 'x_snc_table',
  script: FunctionExpression,
  when: 'after',
  action: ['update'],
  $id: Now.ID[1],
})

// default export + filterCondition
const BR3 = BusinessRule({
  name: 'businessrule3',
  table: 'x_snc_table',
  script: DefaultExportFunction,
  when: 'after',
  action: ['update'],
  filterCondition: `sys_updated_onSTARTSWITHb^sys_updated_bySTARTSWITHm^EQ
  <item goto="false" or="false" field="sys_updated_on" endquery="false" value="b" operator="STARTSWITH" newquery="false"/>
  <item goto="false" or="false" field="sys_updated_by" endquery="false" value="m" operator="STARTSWITH" newquery="false"/>
  <item goto="false" or="false" field="" endquery="true" value="" operator="=" newquery="false"/>`,
  $id: Now.ID[2],
})

// inline script + role condition
const BR4 = BusinessRule({
  name: 'templateBR',
  action: ['insert'],
  when: 'after',
  table: 'x_snc_table',
  roleConditions: [admin],
  order: 100,
  active: true,
  addMessage: true,
  message: '<p>message</p>',
  script: `gs.info('info')`,
  abortAction: false,
  $id: Now.ID[3],
})

## client script api

defines client-side scripts (`sys_script_client`) that run in the browser on events (form load/submit, field change, list edit).  
- for general info: client scripts.  
- use `ClientScript` to configure behavior.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `table` | string | **required.** target table. |
| `name` | string | **required.** script name. |
| `active` | boolean | enable/disable. **default:** `true`. |
| `appliesExtended` | boolean | applies to tables that extend the target. **default:** `false`. |
| `uiType` | string | `desktop` \| `mobile_or_service_portal` \| `all`. **default:** `desktop`. |
| `description` | string | purpose of the script. |
| `messages` | string | localized keys for `getMessage()`. |
| `isolateScript` | boolean | strict mode (blocks DOM/jQuery/window). **default:** `false`. |
| `script` | script | inline js, `Now.include`, or imported file. |
| `global` | boolean | run on all views. **default:** `true`. |
| `view` | string | specific views (if `global=false`). |
| `type` | string | when script runs: `onCellEdit` \| `onChange` \| `onLoad` \| `onSubmit`. |
| `field` | string | field name (required if `type` is `onChange` or `onCellEdit`). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { ClientScript } from '@servicenow/sdk/core'

export const cs = ClientScript({
  $id: Now.ID['my_scripts'], 
  name: 'my_scripts',
  table: 'incident',
  active: true, 
  appliesExtended: false, 
  global: true,
  uiType: 'all', 
  messages: '', 
  isolateScript: false, 
  type: 'onLoad',
  script: Now.include('../client/client-script.js'),
})


// ../client/client-script.js
function onLoad() { 
  const x = 'util'
  g_form.addInfoMessage(x) 
}


## record api

defines records in any table.  
- fallback api → use when no dedicated fluent api exists.  
- use `Record` object to add data into tables.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `table` | string | **required.** target table name. |
| `data` | object | field/value pairs. can include inline values or file references via `Now.include('./file')`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### examples

**menu category record**
```ts
import { Record } from "@servicenow/sdk/core";

export const appCategory = Record({
  table: 'sys_app_category',
  $id: Now.ID[9],
  data: {
    name: 'example',
    style: Now.include('./css-file.css'),
  },
})


incident record
import { Record } from '@servicenow/sdk/core';

export const incident1 = Record({
  $id: Now.ID['incident-1'],
  table: 'incident',
  data: {
    active: 'true',
    approval: 'not requested',
    description: 'Unable to send or receive emails.',
    incidentState: '1',
    shortDescription: 'Email server is down.',
    subcategory: 'email',
    callerId: '77ad8176731313005754660c4cf6a7de',
  }
})

cmdb server record
import { Record } from '@servicenow/sdk/core';

export const ciserver1 = Record({
  $id: Now.ID['cmdb-ci-server-1'],
  table: 'cmdb_ci_server',
  data: {
    assetTag: 'P1000199',
    attested: 'false',
    canPrint: 'false',
    company: 'e7c1f3d53790200044e0bfc8bcbe5deb',
    cost: '2160',
    costCc: 'USD',
    cpuSpeed: '633',
    cpuType: 'GenuineIntel',
    diskSpace: '100',
    manufacturer: 'b7e7d7d8c0a8016900a5d7f291acce5c',
    name: 'DatabaseServer1',
    os: 'Linux Red Hat',
    shortDescription: 'DB Server',
    subcategory: 'Computer',
  }
})

## role api

defines roles (`sys_user_role`) that grant permissions to users of an application.  
- for general info: managing roles.  
- use `Role` to create roles and group permissions.

### properties
| name | type | description |
|------|------|-------------|
| `name` | string | **required.** name must start with application scope: `<scope>.<name>`. |
| `assignableBy` | string | roles that can assign this role to users. |
| `canDelegate` | boolean | can this role be delegated. **default:** `true`. |
| `description` | string | description of what the role can access. |
| `elevatedPrivilege` | boolean | require users to manually accept privilege before use. **default:** `false`. |
| `grantable` | boolean | whether role can be granted independently. **default:** `true`. |
| `containsRoles` | array | list of other role objects contained within this role. |
| `scopedAdmin` | boolean | whether role is an Application Administrator role. **default:** `false`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { Role } from "@servicenow/sdk/core";

const managerRole = Role({ 
  $id: Now.ID['manager_role'], 
  name: 'x_snc_example.manager' 
})

const adminRole = Role({ 
  $id: Now.ID['admin_role'], 
  name: 'x_snc_example.admin', 
  containsRoles: [managerRole] 
})

## script action api

defines script actions (`sysevent_script_action`) that run when an event occurs.  
- use `ScriptAction` to define actions triggered by events.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** unique script action name. |
| `script` | script | **required.** server-side script (inline, `Now.include`, or imported function). |
| `eventName` | string | **required.** the event that triggers execution. |
| `active` | boolean | enable/disable. **default:** `false`. |
| `description` | string | description of purpose. |
| `order` | number | execution order. **default:** `100`. |
| `conditionScript` | string | js condition that must evaluate to true (inline or include). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { ScriptAction } from '@servicenow/sdk/core'
import { insertIncident } from '../server/scripts.js'

ScriptAction({
  $id: Now.ID['sample-script-action'],
  name: 'SampleScriptAction',
  active: true,
  description: 'Insert an incident',
  script: insertIncident,
  eventName: 'sample.event',
  order: 100,
  conditionScript: "gs.hasRole('my_role')"
})

// ../server/scripts.js
import { GlideRecord } from '@servicenow/glide'

export const insertIncident = () => {
  var gr = new GlideRecord('incident')
  gr.initialize()
  gr.setValue('short_description', 'New incident from event')
  gr.insert()
}

## script include api

defines script includes (`sys_script_include`) that store javascript functions and classes for server-side use.  
⚠️ for new code, prefer **javascript modules** to support reuse and libraries.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** name of the script include. must match class/function name. |
| `script` | script | **required.** server-side script defining a single class or global function. inline, `Now.include`, or imported file. |
| `apiName` | string | internal name for cross-scope calls. **default:** `<scope>.<name>`. |
| `description` | string | description of purpose/function. |
| `clientCallable` | boolean | available to client scripts via GlideAjax. **default:** `false`. |
| `mobileCallable` | boolean | available to mobile scripts. **default:** `false`. |
| `sandboxCallable` | boolean | available to scripts invoked from the script sandbox. **default:** `false`. |
| `callerAccess` | string | cross-scope privilege setting: `restriction` (manual approval) \| `tracking` (auto approve + log). |
| `accessibleFrom` | string | application access. values: `public` or `package_private` (**default**). |
| `active` | boolean | enabled flag. **default:** `true`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { ScriptInclude } from '@servicenow/sdk/core';

ScriptInclude({
  $id: Now.ID['sample-script-include'],
  name: 'SampleScriptInclude',
  script: Now.include("./SampleClass.server.js"),
  description: 'some description',
  apiName: 'x_scope.SampleScriptInclude',
  callerAccess: 'tracking',
  clientCallable: true,
  mobileCallable: true,
  sandboxCallable: true,
  accessibleFrom: 'public',
  active: true,
})


import { ScriptInclude } from '@servicenow/sdk/core';

ScriptInclude({
    $id: Now.ID['sample-script-include'],
    name: 'SampleScriptInclude',
    script: Now.include("./SampleClass.server.js"),
    description: 'some description',
    apiName: 'x_scope.SampleScriptInclude',
    callerAccess: 'tracking',
    clientCallable: true,
    mobileCallable: true,
    sandboxCallable: true,
    accessibleFrom: 'public',
    active: true,
})


## scripted rest api

defines scripted rest apis (`sys_ws_definition`) including endpoints, query parameters, headers, and versions.  
- use `RestApi` to define services.  
- nested objects: **routes**, **parameters/headers**, **versions**.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string/number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** api name. |
| `serviceId` | string | **required.** unique identifier for uri paths. |
| `active` | boolean | enable/disable. **default:** `true`. |
| `shortDescription` | string | short description. |
| `consumes` | string | media types accepted. **default:** `application/json,application/xml,text/xml`. |
| `docLink` | string | link to static docs. |
| `enforceAcl` | array | acls to enforce. empty = none. |
| `produces` | string | media types produced. |
| `routes` | array | resources (see routes). |
| `policy` | string | file protection: `read` \| `protected`. |
| `versions` | array | list of versions (see versions). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { RestApi } from '@servicenow/sdk/core'
import { process } from '../server/handler.js'
import { Acl } from "@servicenow/sdk/core"

const acl = Acl({
  name: 'My random ACL',
  type: 'rest_endpoint',
  script: `answer = (Math.random() > 0.5)`,
  active: true,
  adminOverrides: false,
  operations: ['execute'],
})

RestApi({
  $id: Now.ID['rest1'],
  name: 'customAPI',
  serviceId: 'custom_api',
  consumes: 'application/json',
  routes: [
    {
      $id: Now.ID['route1'],
      path: '/home/{id}',
      script: process,
      parameters: [{ $id: Now.ID['param1'], name: 'n_param' }],
      headers: [{ $id: Now.ID['header1'], name: 'n_token' }],
      enforceAcl: [acl],
      version: 1,
    },
  ],
  enforceAcl: [acl],
  versions: [{ $id: Now.ID['v1'], version: 1 }],
})

## routes object (`sys_ws_operation`)

a scripted rest api (`RestApi`) uses **routes** to define individual resources/endpoints.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | name of the resource (used in api docs). **default:** value of `path`. |
| `script` | script | **required.** the processing logic. inline, `Now.include`, or imported function. |
| `parameters` | array | list of query parameters (`sys_ws_query_parameter`). |
| `headers` | array | list of headers (`sys_ws_header`). |
| `active` | boolean | whether the resource is used. **default:** `true`. |
| `path` | string | relative uri path (supports placeholders like `/abc/{id}`). **default:** `/`. |
| `shortDescription` | string | brief description (for docs). |
| `consumes` | string | media types accepted. **default:** inherits from parent `RestApi`. |
| `enforceAcl` | array | acls enforced for the route. empty array = none. **default:** external default. |
| `produces` | string | media types produced. **default:** inherits from parent `RestApi`. |
| `requestExample` | string | sample request body payload (for docs). |
| `method` | string | http method. **default:** `GET`. allowed: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. |
| `authorization` | boolean | require authentication. **default:** `true`. |
| `authentication` | boolean | enforce acls. **default:** `true`. |
| `internalRole` | boolean | require `snc_internal` role if explicit roles plugin enabled. **default:** `true`. |
| `policy` | string | file protection policy: `read` \| `protected`. |
| `version` | number | version number (required if parent defines versions). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { RestApi } from '@servicenow/sdk/core'
import { process } from '../server/handler.js'
import { Acl } from '@servicenow/sdk/core'

const acl = Acl({
  $id: Now.ID['acl1'],
  name: 'Custom ACL',
  type: 'rest_endpoint',
  script: `answer = true`,
  active: true,
  adminOverrides: false,
  operations: ['execute'],
})

RestApi({
  $id: Now.ID['rest1'],
  name: 'customAPI',
  serviceId: 'custom_api',
  routes: [
    {
      $id: Now.ID['route1'],
      name: 'homeRoute',
      path: '/home/{id}',
      method: 'GET',
      script: process,
      parameters: [{ $id: Now.ID['param1'], name: 'n_param' }],
      headers: [{ $id: Now.ID['header1'], name: 'n_token' }],
      enforceAcl: [acl],
      shortDescription: 'Example GET route with parameter and header',
      version: 1,
    },
  ],
})

## routes object (`sys_ws_operation`)

a scripted rest api (`RestApi`) uses **routes** to define individual resources/endpoints.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | name of the resource (used in api docs). **default:** value of `path`. |
| `script` | script | **required.** the processing logic. inline, `Now.include`, or imported function. |
| `parameters` | array | list of query parameters (`sys_ws_query_parameter`). |
| `headers` | array | list of headers (`sys_ws_header`). |
| `active` | boolean | whether the resource is used. **default:** `true`. |
| `path` | string | relative uri path (supports placeholders like `/abc/{id}`). **default:** `/`. |
| `shortDescription` | string | brief description (for docs). |
| `consumes` | string | media types accepted. **default:** inherits from parent `RestApi`. |
| `enforceAcl` | array | acls enforced for the route. empty array = none. **default:** external default. |
| `produces` | string | media types produced. **default:** inherits from parent `RestApi`. |
| `requestExample` | string | sample request body payload (for docs). |
| `method` | string | http method. **default:** `GET`. allowed: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. |
| `authorization` | boolean | require authentication. **default:** `true`. |
| `authentication` | boolean | enforce acls. **default:** `true`. |
| `internalRole` | boolean | require `snc_internal` role if explicit roles plugin enabled. **default:** `true`. |
| `policy` | string | file protection policy: `read` \| `protected`. |
| `version` | number | version number (required if parent defines versions). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { RestApi } from '@servicenow/sdk/core'
import { process } from '../server/handler.js'
import { Acl } from '@servicenow/sdk/core'

const acl = Acl({
  $id: Now.ID['acl1'],
  name: 'Custom ACL',
  type: 'rest_endpoint',
  script: `answer = true`,
  active: true,
  adminOverrides: false,
  operations: ['execute'],
})

RestApi({
  $id: Now.ID['rest1'],
  name: 'customAPI',
  serviceId: 'custom_api',
  routes: [
    {
      $id: Now.ID['route1'],
      name: 'homeRoute',
      path: '/home/{id}',
      method: 'GET',
      script: process,
      parameters: [{ $id: Now.ID['param1'], name: 'n_param' }],
      headers: [{ $id: Now.ID['header1'], name: 'n_token' }],
      enforceAcl: [acl],
      shortDescription: 'Example GET route with parameter and header',
      version: 1,
    },
  ],
})
## parameters and headers objects

parameters (`sys_ws_query_parameter`) and headers (`sys_ws_header`) are used inside a **routes object** to define query parameters and request/response headers for a scripted rest api.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** the name of the parameter or header, shown in api documentation. |
| `required` | boolean | whether the parameter/header is required. **default:** `false`. |
| `exampleValue` | string | example of a valid value for docs. |
| `shortDescription` | string | brief description of the parameter/header for docs. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { RestApi } from '@servicenow/sdk/core'
import { process } from '../server/handler.js'

RestApi({
  $id: Now.ID['rest1'],
  name: 'customAPI',
  serviceId: 'custom_api',
  routes: [
    {
      $id: Now.ID['route1'],
      path: '/home/{id}',
      script: process,
      parameters: [
        { 
          $id: Now.ID['param1'],  
          name: 'n_param',  
          required: true,  
          exampleValue: '12345',  
          shortDescription: 'numeric id parameter'  
        }
      ],
      headers: [
        { 
          $id: Now.ID['header1'],  
          name: 'n_token',  
          required: true,  
          exampleValue: 'Bearer abc123',  
          shortDescription: 'auth token header'  
        }
      ],
      method: 'GET',
      version: 1,
    },
  ],
})

## versions object (`sys_ws_version`)

versions allow you to manage multiple iterations of a scripted rest api.  
they define availability, default status, and deprecation of endpoints.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `version` | number | **required.** the version number of the api. |
| `active` | boolean | whether this version serves requests. **default:** `true`. |
| `deprecated` | boolean | whether this version is marked as deprecated. **default:** `false`. |
| `shortDescription` | string | brief description shown in api docs. |
| `isDefault` | boolean | whether this version is the default. **default:** `false`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { RestApi } from '@servicenow/sdk/core'

RestApi({
  $id: Now.ID['rest1'],
  name: 'customAPI',
  serviceId: 'custom_api',
  versions: [
    {
      $id: Now.ID['v1'],
      version: 1,
      active: true,
      deprecated: false,
      shortDescription: 'Initial version of customAPI',
      isDefault: true,
    },
    {
      $id: Now.ID['v2'],
      version: 2,
      active: true,
      deprecated: false,
      shortDescription: 'Second version with new routes',
      isDefault: false,
    }
  ]
})


## service portal api

defines custom widgets (`sp_widget`) for portal pages, along with supporting includes and dependencies.

### SPWidget (`sp_widget`)
Create a custom widget to include on a portal page.

#### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** widget name. |
| `category` | string | widget type: `standard` \| `otherApplications` \| `custom` (default) \| `sample` \| `knowledgeBase` \| `servicePortal` \| `serviceCatalog`. |
| `clientScript` | script | angular controller (inline js or `Now.include`). **default:** `api.controller=function(){var c=this;};` |
| `serverScript` | script | server-side initializer (inline js or `Now.include`). **default:** `(function(){ /* populate data */ })();` |
| `controllerAs` | string | controller alias. **default:** `c`. |
| `htmlTemplate` | string | html template (inline or `Now.include`). **default:** `<div><!-- your widget template --></div>`. |
| `customCss` | string | css/scss (inline or `Now.include`). |
| `dataTable` | string | table to store widget instance options. **default:** `sp_instance`. |
| `demoData` | string or object | demo payload (inline string, inline json, or `Now.include` json). |
| `description` | string | description. |
| `docs` | reference | `sp_documentation` record (define via Record api). |
| `fields` | array | column names from `dataTable` used in option schema. |
| `hasPreview` | boolean | preview in widget editor. **default:** `false`. |
| `id` | string | unique widget id (no spaces). |
| `linkScript` | script | angular link function (inline or `Now.include`). **default:** `function link(scope, element, attrs, controller) { }`. |
| `roles` | array | role objects or names allowed to access. |
| `optionSchema` | array | list of parameters for widget instances: `{ name, label, section, type, defaultValue?, hint? }`. sections: `data|behavior|documentation|presentation|other`. types: `string|boolean|integer|reference|choice|fieldList|fieldName|glideList|glyphIcon`. |
| `public` | boolean | allow unauthenticated users. **default:** `false`. |
| `dependencies` | array | `SPWidgetDependency` refs/sys_ids. |
| `angularProviders` | array | `SPAngularProvider` refs/sys_ids. |
| `templates` | array | ng-templates: `{ $id, id, htmlTemplate }` (inline or `Now.include`). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

#### example
```ts
import { SPWidget } from '@servicenow/sdk/core'

SPWidget({
  $id: 'my_simple_widget',
  name: 'My Simple Widget',
  category: 'knowledgeBase',
  clientScript: Now.include('./client.js'),
  serverScript: Now.include('./server.js'),
  controllerAs: '$ctrl',
  customCss: Now.include('./custom_css.css'),
  dataTable: 'sp_instance',
  demoData: { message: 'Hello, World!' },
  description: 'This is a test widget',
  docs: widgetDoc,
  htmlTemplate: Now.include('./template.html'),
  fields: ['color', 'class_name'],
  hasPreview: true,
  id: 'my-simple-widget',
  linkScript: Now.include('./link.client.js'),
  optionSchema: [
    { name: 'my_option', label: 'My Option', type: 'string', section: 'behavior' }
  ],
  roles: [manager, 'admin'],
})

# service portal + table + ui action + ui page (markdown)

## SPAngularProvider (`sp_angular_provider`)

reusable angular provider to share code across widgets.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** provider name. |
| `clientScript` | script | client code (inline js or `Now.include`). |
| `type` | string | `directive` (**default**) \| `factory` \| `service`. |
| `requires` | array | other angular providers (refs/sys_ids). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { SPAngularProvider } from '@servicenow/sdk/core'
const OTHER_ANGULAR_PROVIDER = 'd11f285fe069e1f119b44bd05c0770aa'

SPAngularProvider({
  $id: 'my_angular_provider',
  name: 'my_angular_provider',
  clientScript: Now.include('my_angular_provider.client.js'),
  type: 'directive',
  requires: [OTHER_ANGULAR_PROVIDER]
})

## SPWidgetDependency (`sp_dependency`)

bundle css/js dependencies (external or on-instance) for widgets.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** dependency name. |
| `angularModuleName` | string | angular module name (if js include is an angular module). |
| `includeOnPageLoad` | boolean | load on initial page load. **default:** `false`. |
| `cssIncludes` | array | list of `{ order: number, include: CssInclude | sys_id }`. |
| `jsIncludes` | array | list of `{ order: number, include: JsInclude | sys_id }`. |
| `portalsForPageLoad` | array | list of `sp_portal` sys_ids; empty = all portals. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { SPWidgetDependency } from '@servicenow/sdk/core'

SPWidgetDependency({
  $id: 'samplejs',
  name: 'Sample',
  angularModuleName: 'samplejs',
  includeOnPageLoad: true,
  portalsForPageLoad: [
    'b4572a48262a16df3032b48cef75a853',
    'fe12dbbed14bd3f712f0787141c2f656'
  ],
  cssIncludes: [
    { order: 100, include: localCss },
    { order: 200, include: '94112ccb0fb3c2ed072b01d3cb401196' }
  ],
  jsIncludes: [
    { order: 100, include: localJs },
    { order: 200, include: 'f8af18a5e6c71a3702c4f2038b43cf62' }
  ],
})
## CssInclude (`sp_css_include`)

reference style sheets (external url or `sp_css`) for use in widget dependencies.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** css include name. |
| `url` | string | external css url (required if no `spCss`). |
| `spCss` | string | `sp_css` sys_id (required if no `url`). |
| `rtlCssUrl` | string | rtl css for rtl languages. |
| `lazyLoad` | boolean | async load when using `spCss`. **default:** `false`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { CssInclude } from '@servicenow/sdk/core'

const localCss = CssInclude({
  $id: '22bcf16da81e2bc0340c53d50d531adf',
  name: 'Sample Styles',
  spCss: '50e3e32aa321b1c7d1945c5f423228bd',
})
## JsInclude (`sp_js_include`)

reference ui scripts or external javascript files for use in widget dependencies.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `name` | string | **required.** js include name. |
| `url` | string | absolute url to an external js file (required if no `sysUiScript`). |
| `sysUiScript` | string | `sys_ui_script` sys_id (required if no `url`). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### example
```ts
import { JsInclude } from '@servicenow/sdk/core'

const localJs = JsInclude({
  $id: '98239e4eadfac88b01cce7daa23b6fc3',
  name: 'Sample Framework',
  sysUiScript: 'b67af05645f738df1f286bb3e9ecd55f',
})


## Table API (`sys_db_object`)

defines tables (`sys_db_object`) and columns (`sys_dictionary`).

### Table

create a table in a scoped app; add columns via `schema` with `<Type>Column` helpers.

### properties
| name | type | description |
|------|------|-------------|
| `name` | string | **required.** `<scope>_<name>` lowercase; should match exported var. |
| `schema` | object | **required.** map of column keys → column objects. |
| `extends` | string | parent table to extend. |
| `label` | string or array | ui label or label objects. default: name. |
| `licensingConfig` | object | subscription tracking (see **licensingConfig**). |
| `display` | string | default display column (must be in schema). |
| `extensible` | boolean | allow child tables. **default:** `false`. |
| `liveFeed` | boolean | enable live feed. **default:** `false`. |
| `accessibleFrom` | string | `public` (default) \| `package_private`. |
| `callerAccess` | string | `restricted` \| `tracking` \| `none` (default). |
| `actions` | array | cross-scope api perms: `read` (default) \| `create` \| `update` \| `delete`. |
| `allowWebServiceAccess` | boolean | web services allowed. **default:** `false`. |
| `allowNewFields` | boolean | allow design-time fields from other scopes. **default:** `false`. |
| `allowUiActions` | boolean | allow design-time ui actions from other scopes. **default:** `false`. |
| `allowClientScripts` | boolean | allow design-time client scripts from other scopes. **default:** `false`. |
| `audit` | boolean | track create/update/delete. **default:** `false`. |
| `readOnly` | boolean | make table read-only. **default:** `false`. |
| `textIndex` | boolean | text index. **default:** `false`. |
| `attributes` | object | dictionary attributes kv. |
| `index` | array | db indexes: `{ name, element, unique }`. |
| `autoNumber` | object | numbering config (see **autoNumber**). |
| `scriptableTable` | boolean | remote table flag. **default:** `false`. |

### example
```ts
import { Table, StringColumn } from "@servicenow/sdk/core";
import { myFunction } from "../server/myFunction.js"

export const x_snc_example_to_do = Table({
  name: 'x_snc_example_to_do',
  label: 'My To Do Table',
  extends: 'task',
  schema: {
    status: StringColumn({ label: 'Status' }),
    deadline: StringColumn({
      label: 'Deadline',
      active: true,
      mandatory: false,
      readOnly: false,
      maxLength: 40,
      dropdown: 'none',
      attributes: { updateSync: false },
      default: 'today',
      dynamicValueDefinitions: { type: 'calculated_value', calculatedValue: '' },
      choices: {
        choice1: { label: 'Choice1 Label', sequence: 0, inactiveOnUpdate: false, dependentValue: '5', hint: 'hint', inactive: false, language: 'en' },
        choice2: { label: 'Choice2 Label', sequence: 1 },
      },
    }),
    dynamic1: StringColumn({ dynamicValueDefinitions: { type: 'calculated_value', calculatedValue: myFunction } }),
    dynamic2: StringColumn({ dynamicValueDefinitions: { type: 'dynamic_default', dynamicDefault: `gs.info()` } }),
    dynamic3: StringColumn({ dynamicValueDefinitions: { type: 'dependent_field', columnName: 'status' } }),
    dynamic4: StringColumn({ dynamicValueDefinitions: { type: 'choices_from_other_table', table: 'sc_cat_item', field: 'display' } }),
  },
  actions: ['create', 'read'],
  display: 'deadline',
  accessibleFrom: 'package_private',
  allowClientScripts: true,
  allowNewFields: true,
  allowUiActions: true,
  allowWebServiceAccess: true,
  extensible: true,
  liveFeed: true,
  callerAccess: 'none',
  autoNumber: { number: 10, numberOfDigits: 2, prefix: 'abc' },
  audit: true,
  readOnly: true,
  textIndex: true,
  attributes: { updateSync: true },
  index: [{ name: 'idx', element: 'status', unique: true }],
})
## Column (generic) (`sys_dictionary`)

columns are added to tables through the `schema` property of a `Table` object.  
use `<Type>Column` helpers (e.g. `StringColumn`, `IntegerColumn`, `DateColumn`, `ChoiceColumn`) to define fields.

### properties
| name | type | description |
|------|------|-------------|
| `label` | string or array | ui label; can also be an array of label objects. default: column key. |
| `maxLength` | number | for strings; values <255 are single-line, ≥255 become multi-line. |
| `active` | boolean | show in lists/forms. **default:** `true`. |
| `mandatory` | boolean | require value. **default:** `false`. |
| `readOnly` | boolean | non-editable field. **default:** `false`. |
| `default` | any | default value (type must match column type). |
| `choices` | object or array | choice list (for choice columns). can be array of values or object with choice definitions. |
| `attributes` | object | dictionary attributes key/value pairs. |
| `functionDefinition` | string | `glidefunction:...` expression (e.g. concat, sum). |
| `dynamicValueDefinitions` | object | define dynamic defaults: `dynamic_default`, `dependent_field`, `calculated_value`, `choices_from_other_table`. |
| `dropdown` | string | for choice types: `none` \| `dropdown_without_none` \| `dropdown_with_none` \| `suggestion`. |

### schema example
```ts
schema: {
  deadline: DateColumn({ label: 'Deadline' }),
  state: StringColumn({
    label: 'State',
    choices: {
      ready: { label: 'Ready' },
      completed: { label: 'Completed' },
      inProgress: { label: 'In Progress' },
    }
  }),
  task: StringColumn({ label: 'Task', maxLength: 120 }),
}
#choices example
choices: {
  choice1: {
    label: 'Choice1 Label',
    sequence: 0,
    dependentValue: '5',
    hint: 'hint',
    inactive: false,
    language: 'en',
  },
  choice2: { label: 'Choice2 Label', sequence: 1 },
}
#label object example
choices: {
  choice1: {
    label: 'Choice1 Label',
    sequence: 0,
    dependentValue: '5',
    hint: 'hint',
    inactive: false,
    language: 'en',
  },
  choice2: { label: 'Choice2 Label', sequence: 1 },
}
#dynamic value examples
// dynamic default (server-side script)
dynamicValueDefinitions: {
  type: 'dynamic_default',
  dynamicDefault: `gs.info()`,
}

// dependent field
dynamicValueDefinitions: {
  type: 'dependent_field',
  columnName: 'status',
}

// calculated value
dynamicValueDefinitions: {
  type: 'calculated_value',
  calculatedValue: myFunction,
}

// choices from another table
dynamicValueDefinitions: {
  type: 'choices_from_other_table',
  table: 'sc_cat_item',
  field: 'display',
}

#licensingConfig (ua_table_licensing_config)
licensingConfig: {
  licenseModel: 'fulfiller', // none | fulfiller | producer
  opInsert: false,
  licenseRoles: ['admin'],
}
#autoNumber (sys_number)
autoNumber: {
  prefix: 'TODO',
  number: 2000,
  numberOfDigits: 9,
}
// to use, add a number column default:
number: IntegerColumn({ default: 'javascript:getNextObjNumberPadded();' })

## UI Action API (`sys_ui_action`)

defines custom user interface (ui) actions such as buttons, links, and context menu items on forms and lists.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `table` | string | **required.** table name, or `global` for all tables. |
| `name` | string | **required.** label text for the action (unique per table). |
| `actionName` | string | unique name for referencing the ui action in scripts. |
| `active` | boolean | enable/disable. **default:** `true`. |
| `form` | object | options for how ui actions appear on forms. |
| `list` | object | options for how ui actions appear in lists. |
| `client` | object | options to execute scripts in the browser. |
| `workspace` | object | options for ui actions in workspaces. |
| `overrides` | string or reference | ui action this action overrides. |
| `showInsert` | boolean | show button on new records. **default:** `false`. |
| `showUpdate` | boolean | show button on existing records. **default:** `true`. |
| `showQuery` | boolean | visible on list when filter query applied. **default:** `false`. |
| `showMultipleUpdate` | boolean | visible when multiple records selected. **default:** `false`. |
| `condition` | string | js condition to control visibility. |
| `script` | script | client/server js, inline or `Now.include`. |
| `comments` | string | internal notes. |
| `messages` | string | localized message keys. |
| `hint` | string | tooltip text. |
| `order` | number | ordering of buttons/links. **default:** `100`. |
| `isolateScript` | boolean | strict mode. **default:** `false`. |
| `roles` | array | roles required for access. |
| `includeInViews` | array | views to include. |
| `excludeFromViews` | array | views to exclude. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

---

### form object
| property | type | description |
|----------|------|-------------|
| `showButton` | boolean | show as button. |
| `showLink` | boolean | show in related links. |
| `showContextMenu` | boolean | show in context menu. |
| `style` | string | button style: `primary` \| `destructive` \| `unstyled`. |

---

### list object
| property | type | description |
|----------|------|-------------|
| `showButton` | boolean | show button at list bottom. |
| `showLink` | boolean | show in related links section. |
| `showContextMenu` | boolean | show in list context menu. |
| `style` | string | style: `primary` \| `destructive` \| `unstyled`. |
| `showListChoice` | boolean | show in actions menu. |
| `showBannerButton` | boolean | show in list banner. |
| `showSaveWithFormButton` | boolean | require form save before executing. |

---

### client object
| property | type | description |
|----------|------|-------------|
| `isClient` | boolean | run on client (browser). |
| `isUi11Compatible` | boolean | supported in legacy ui 11. |
| `isUi16Compatible` | boolean | supported in core ui. |
| `onClick` | string | js function name to call when executed. |

---

### workspace object
| property | type | description |
|----------|------|-------------|
| `isConfigurableWorkspace` | boolean | whether action applies in configurable workspaces. |
| `showFormButtonV2` | boolean | show button on forms in workspace. |
| `showFormMenuButtonV2` | boolean | show item in more actions menu in workspace. |
| `clientScriptV2` | string | inline or included script to run in workspace. |

---

### example
```ts
import { UiAction } from '@servicenow/sdk/core'

UiAction({
  $id: Now.ID['car_info'],
  table: 'x_snc_ts_custom_cars',
  actionName: 'Car Information',
  name: 'View car info',
  active: true,
  showInsert: true,
  showUpdate: true,
  hint: 'View car info',
  condition: "current.type == 'SUV'",
  form: {
    showButton: true,
    showLink: true,
    showContextMenu: false,
    style: 'destructive',
  },
  list: {
    showLink: true,
    style: 'primary',
    showButton: true,
    showContextMenu: false,
    showListChoice: false,
    showBannerButton: true,
    showSaveWithFormButton: true,
  },
  workspace: {
    isConfigurableWorkspace: true,
    showFormButtonV2: true,
    showFormMenuButtonV2: true,
    clientScriptV2: `function onClick(g_form) { }`,
  },
  script: `current.name = "updated by script"; current.update();`,
  roles: ['u_requestor'],
  client: {
    isClient: true,
    isUi11Compatible: true,
    isUi16Compatible: true,
  },
  order: 100,
  showQuery: false,
  showMultipleUpdate: false,
  isolateScript: false,
  includeInViews: ['specialView'],
  excludeFromViews: [],
})



## UI Page API (`sys_ui_page`)

custom pages that display forms, dialogs, lists, and other ui components — including full react apps.

### properties
| name | type | notes |
|------|------|------|
| `$id` | string or number | **required.** unique id → hashed into `sys_id`. |
| `endpoint` | string | **required.** page endpoint in the format `<scope>_<ui_page_name>.do` (no spaces). |
| `description` | string | description of the page’s purpose. |
| `direct` | boolean | omit standard sn html/css/js wrapper. set `true` for react. **default:** `false`. |
| `html` | string | page body html. supports: (1) alias import of `index.html` (react), (2) `Now.include('path/to/file')`, (3) inline string/template literal. **react note:** one-way sync from source; edits in instance ui do not sync back. |
| `category` | string | `general` \| `homepages` \| `htmleditor` \| `kb` \| `cms` \| `catalog`. |
| `clientScript` | script | browser script (inline or `Now.include`). |
| `processingScript` | script | server script executed on submit (inline, `Now.include`, or imported function). |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### react example
```ts
// incident-manager.now.ts
import '@servicenow/sdk/global'
import { UiPage } from '@servicenow/sdk/core'
import incidentPage from '../../client/index.html'

UiPage({
  $id: Now.ID['incident-manager-page'],
  endpoint: '<scope>_incident_manager.do',
  description: 'Incident Response Manager UI Page',
  category: 'general',
  html: incidentPage,  // alias import of built index.html
  direct: true,        // omit standard wrapper for react
})


<!-- ../../client/index.html -->
<html>
<head>
  <title>Incident Response Manager</title>

  <!-- initialize globals and include ServiceNow’s required scripts -->
  <sdk:now-ux-globals></sdk:now-ux-globals>

  <!-- react entry point -->
  <script src="./main.jsx" type="module"></script>
</head>
<body>
  <div id="root"></div>
</body>
</html>


## Property API (`sys_properties`)

defines system properties that control instance behavior.

### properties
| name | type | description |
|------|------|-------------|
| `$id` | string or number | **required.** unique id for the metadata object. hashed into `sys_id`. format: `Now.ID['string' or number]`. |
| `name` | string | **required.** property name, must begin with application scope: `<scope>.<name>`. |
| `value` | any | property value. all stored as strings. when using `gs.getProperty()`, treat results as strings (e.g. `'true'` not boolean). |
| `type` | string | data type of the property. values: `string`, `integer`, `boolean`, `choicelist`, `color`, `date_format`, `image`, `password`, `password2`, `short_string`, `time_format`, `timezone`, `uploaded_image`. |
| `description` | string | description of what the property does. |
| `choices` | array | applies only if `type = choicelist`. can be a list of values or `label=value` pairs (e.g. `['Blue=0000FF', 'Red=FF0000']`). |
| `roles` | object | role-based read/write access. format: `{ read: [roles], write: [roles] }`. roles can be objects or names. |
| `ignoreCache` | boolean | control cache flush when property changes. <br>**true:** only flushes `sys_properties` cache. <br>**false:** flush all caches. **default:** `false`. |
| `isPrivate` | boolean | exclude from update sets. <br>**true:** not included in update sets. <br>**false:** included. **default:** `false`. |
| `$meta` | object | metadata; `installMethod`: `demo` \| `first install`. |

### `$meta.installMethod` values
- `demo`: outputs metadata to `metadata/unload.demo`, installed when **Load demo data** is selected.  
- `first install`: outputs metadata to `metadata/unload`, installed only on first install.

---

### example
```ts
import { Property, Role } from '@servicenow/sdk/core'

const managerRole = Role({ 
  $id: Now.ID['manager_role'], 
  name: 'x_snc_example.manager' 
})

const adminRole = Role({ 
  $id: Now.ID['admin_role'], 
  name: 'x_snc_example.admin', 
  containsRoles: [managerRole] 
})

Property({
  $id: Now.ID['1234'],
  name: 'x_snc_app.some.new.prop',
  type: 'string',
  value: 'hello',
  description: 'A new property',
  roles: {
    read: ['admin'],
    write: [adminRole, managerRole],
  },
  ignoreCache: false,
  isPrivate: false,
})
