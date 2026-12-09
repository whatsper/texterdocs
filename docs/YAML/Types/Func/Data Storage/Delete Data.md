---
sidebar_position: 5
---

# Delete Data

### What does it do?
Removes a single record from the customer-scoped data store by `collection` + `key`.
___
## 1. Syntax
```yaml
  <node_name>:
    type: func
    func_type: dataStorage
    func_id: delete
    params:
      collection: "<collection_name>"
      key: "<record_key>"
    on_complete: <next_node>
    on_failure: <fallback_node>
```

### required params
- `type` type of the node
- `func_type` here it will be `dataStorage`
- `func_id` what function are we calling (`delete`)
- `params.collection` collection name. Must match `^[a-zA-Z0-9_-]+$` (letters, digits, `_`, `-`), max 100 chars
- `params.key` record key within the collection (non-empty, max 200 chars)
- `on_complete` next node after the delete succeeds

### optional params
- `params.ignoreNotFound` optional boolean (default `false`). Set it to `true` to continue to `on_complete` if the record is missing or expired.
- `on_failure` fallback node for errors. By default, a missing or expired record raises an error. If `on_failure` is omitted, the bot uses `on_complete` as the fallback.
- `department` assigns the chat to a department
- `agent` assigns the chat to a specific agent (email address or CRM ID as defined in the Texter agents manager)

___
## 2. Output

On success, the node stores a result at `%state:node.<node_name>%`.

- `{ "deleted": true }` if the node deleted the record.
- `{ "deleted": false }` if `ignoreNotFound` is `true` and the record is missing or expired.

___
## 3. Examples

### Clear SLA row when chat resolves
```yaml
  clear_sla_record:
    type: func
    func_type: dataStorage
    func_id: delete
    params:
      collection: "sla_chats"
      key: "%chat:channelInfo.id%"
    on_complete: resolved_message
    on_failure: resolved_message
```

### Delete using a key from user input
```yaml
  remove_draft:
    type: func
    func_type: dataStorage
    func_id: delete
    params:
      collection: "draft_orders"
      key: "%state:node.ask_draft_id.text%"
    on_complete: confirm_cancelled
    on_failure: draft_not_found
```

### Remove a follow-up record when the customer replies
Use `ignoreNotFound: true` to continue the bot flow even if the follow-up record is already missing or expired.

```yaml
  delete_record:
    type: func
    func_type: dataStorage
    func_id: delete
    params:
      collection: passive_marketing_chats
      key: "%chat:_id|toString%"
      ignoreNotFound: true
    on_complete: continue_normally
    on_failure: handle_cleanup_error
```

Other errors still route to `on_failure` when configured. Use `|toString` to convert the chat's Mongo ObjectId to a string key. See [Overview](./Overview).
