# The settings POST and the card write

Part of spottytube-ext. The decision rule (compare values, not key presence)
lives in SKILL.md under "A save must touch the card only for a changed device
value"; this file is the wire contract and the test recipe behind it. Read
bridge/spottytube_bridge.py and confirm the keys before changing any shape
below -- the panel reads them literally.

## The POST contract

- Route POST /settings. The body carries only the fields the panel is holding
  (partial, not the whole schema), so a key being present says nothing about
  that key having changed.
- The bridge runs validate() on the body: it merges the body over the stored
  file, then coerces every key (type, range, choices) and runs _cross_check()
  for the rules that span fields. Any error rejects the whole body -- ok:false
  plus an errors list -- and leaves the file untouched.
- save() does not touch it unless the coercion passed.
- save() replaces the file atomically (os.replace) with the whole merged dict,
  so keys the body omitted survive. Nothing needs a restart: the tool reads the
  file per build and the widget reads the schema per open.

## The reply the panel consumes

    200 {"ok": true, "settings": {<merged values>}, "card_config": {...},
         "restart_needed": false}

`card_config` is exactly one of three shapes:

- `{"written": "<path>"}` -- the card config was rewritten
- `{"written": null, "warning": "<why>"}` -- not written for a reason the user
  should see (no card mounted, and the like)
- `{"written": null, "error": "<what failed>"}` -- the write was attempted and
  failed

Call write_card_config() only when a card-key VALUE actually moved, decided by
comparing the coerced merged values against the stored ones. `any(k in body for
k in CARD_KEYS)` is true on every save and nags the user to insert a card for a
change they did not make.

## The card-write test recipe

A save test that reaches this path can overwrite SK/config.txt on the user's
real mounted card -- the SPOTTYTUBE_SETTINGS pin in tests/__init__.py does not
cover it. Steps:

1. Monkeypatch `bridge.visible_card = lambda: root`, where `root` is a
   tempfile.TemporaryDirectory in which you created `SK/`.
2. Drive one save whose body moves exactly one card key.
3. Assert on the reply's `card_config` block -- which of the three shapes, and
   its text -- never on a file left behind on disk.
4. Pick that value with _cross_check in mind: mid_ch_a == mid_ch_b is rejected
   ("must differ"), so a test that moves one channel onto the other's stored
   value fails for validation instead of for the rule under test.
5. Watch the RED first: run it with write_card_config() not called and confirm
   the named assertion -- not an incidental error -- is the one that fails.
