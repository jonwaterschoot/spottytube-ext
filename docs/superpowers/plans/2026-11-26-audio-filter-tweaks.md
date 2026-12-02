# Audio Filter Tweaks Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship the three audio-filter tweaks from `tmp_tweaks.txt`: a low-pass filter that pairs with the existing high-pass into a band, a usable rnnoise path (five bundled models plus a picker), and a save that stops nagging about the card when nothing device-side changed.

**Architecture:** `tools/settings.py` stays the single source of truth: new keys are declared there with a `help` string, and the panel, the README and the chain builder all follow. The chain builder (`tools/audio_chain.py`) gains one term per filter and keeps the fixed order. The browser panel (`extension/content.js`) gains two behaviours and no new persisted state. The bridge (`bridge/spottytube_bridge.py`) decides from its own stored values whether a save is worth writing to the card.

**Tech Stack:** Python 3 stdlib only (tools/, bridge/, tests/), vanilla JS in the extension widget, ffmpeg filter syntax as data, `unittest` + `node --test`.

**Spec:** `tmp_tweaks.txt` (repo root, untracked). It holds three changes and the design notes for them:
1. Settings save: a card warning only when a device value actually changed, and save returns to the deck.
2. Low-pass + high-pass combined into a band, plus a one-click "Isolate audio speech" shortcut that sets both filters.
3. rnnoise: bundle the models, choose one in the panel, add `anlmdn` as a second method.

## Global Constraints

- `tools/settings.py` is the source of truth for every setting: each field carries `key`, `label`, `help` (the user-facing documentation, kept accurate), `section`, `scope`, `control`, `default`. The panel and the README are rendered from it.
- Nothing here needs a restart: posted settings hot-apply (`_post_settings` → `validate` → `save` → `apply_runtime_settings`).
- The audio chain order is fixed: `highpass → lowpass → dcshift → <noise reduction> → silenceremove → fades → loudnorm → resample`.
- New chain terms live beside their family in `cut_filters`; the builder never opens or stats a path the user gave it.
- Python side imports the standard library only (`tests/test_stdlib_only.py`). No new third-party dependency, no new import root outside `tools/`.
- Every schema key needs exactly one README bullet, under its section's heading, in schema order, stating the shipped default as `` (`value`) ``.
- Scopes stay `tool` / `widget` / `card` / `bridge`. A new non-device key uses an existing scope; no key is added to `CARD_KEYS`.
- Commands: `python3 -m unittest discover -s tests -v` and `node --test tests/*.mjs`, both from the repo root.

## Review Focus

Inputs and conditions the three tweaks imply but no task's happy path covers, most likely to bite a user first. Each one has its test pinned in the owning task.

1. **An inverted band** (`lowpass_hz` below `highpass_hz`) removes everything and yields a silent clip. Expected: the builder writes both terms as told and does not second-guess the numbers (same rule as a model path). Pinned in Task 1.
2. **A model name chosen while `nr_method` is `afftdn` or `anlmdn`**: the picker is ignored, no `arnndn=` term appears. Expected: the selected method wins. Pinned in Task 2.
3. **A bundled model file deleted from the checkout** while `settings.json` still names it: expected a clear path in the chain and an ffmpeg failure at run time, not a build-time refusal or a silent fallback to a missing file's neighbours. Pinned in Task 2.
4. **A hand-edited `nr_model` that is not one of the bundled names** (a path to a `.rnnn` the user downloaded themselves): the select coercion now refuses it on the next save and names the field. This is a real capability change from today's free-text field. Expected at minimum: the refusal is loud and names the field, never a silent rewrite. Pinned in Task 3 and called out here on purpose.
5. **A save where a device value DID change and a card IS mounted**: expected `SK/config.txt` written, the reply naming the file, the panel closed and the status saying so. Pinned in Task 6.

## File Structure

- `tools/settings.py` — schema: two new filter keys (Task 1), `nr_method` choices (Task 3), `nr_model` control (Task 3).
- `tools/audio_chain.py` — `_lowpass` and its place in `cut_filters` (Task 1); `anlmdn` and bundled-name resolution in `_noise_reduction` (Task 2).
- `tools/rnnoise_models.py` (new) — the five bundled voices: name, label, file, and the one function that turns a settings value into a path (Task 2).
- `tools/rnnoise_models/*.rnnn` (new, five files) — the model bytes, shipped with the tool (Task 2).
- `extension/content.js` — grey the model picker unless `arnndn` is selected (Task 4); the "Isolate audio speech" row (Task 5); save closes the panel and reports the card note on the status line (Task 6).
- `bridge/spottytube_bridge.py` — write the card only when a device value changed (Task 6).
- `tests/test_rnnoise_models.py` (new), `tests/test_settings.py`, `tests/test_audio_chain.py`, `tests/test_bridge.py`, `tests/test_widget_wiring.mjs` — one test cycle per task.
- `README.md` — two filter bullets (Task 1), the model table and bullets (Tasks 2 and 3), the speech shortcut prose (Task 5).
- `install.sh` — a check that the bundled models are present, next to the existing `tools/sample_tool.py` guard (Task 2).

---

### Task 1: Low-pass filter, paired with the high-pass

**Files:**
- Modify: `tools/settings.py` (the two filter fields, right after `highpass_hz`)
- Modify: `tools/audio_chain.py` (`_lowpass` beside `_highpass`, and the `cut_filters` term list)
- Test: `tests/test_settings.py` (`NEW_KEYS`, `EXPECTED_DEFAULTS`, bad-value case)
- Test: `tests/test_audio_chain.py` (the chain class holding the `afftdn` tests)
- Modify: `README.md` (two bullets in the Advanced group)

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces: settings keys `lowpass` (checkbox, default `False`) and `lowpass_hz` (number, default `3000`, `100`–`20000`, step `100`); `audio_chain._lowpass(cfg) -> str | None` returning e.g. `"lowpass=f=3000"`; the panel input ids `spottytube-set-lowpass` and `spottytube-set-lowpass_hz` (used by Task 5).

- [ ] **Step 1: Write the failing schema tests**

In `tests/test_settings.py`, add `"lowpass", "lowpass_hz"` to `NEW_KEYS` next to the high-pass pair, add `"lowpass": False, "lowpass_hz": 3000` to `EXPECTED_DEFAULTS`, and add one line to `test_bad_values_name_the_field`:

```python
    def test_bad_values_name_the_field(self):
        with self.assertRaises(ValueError) as ctx:
            st.validate({"lowpass_hz": 25000})
        joined = str(ctx.exception)
        self.assertIn("lowpass_hz must be between 100 and 20000", joined)
```

- [ ] **Step 2: Run them to verify they fail**

Run: `python3 -m unittest tests.test_settings.TestAdvancedSection -v`
Expected: FAIL — the section does not hold `lowpass`/`lowpass_hz`, and `lowpass_hz` is not a key.

- [ ] **Step 3: Write the failing chain tests**

In `tests/test_audio_chain.py`, add to the class that holds `test_afftdn_is_the_default_method_and_ships_bare` (the tests that call `ac.cut_filters(cfg(...), 5.0)`):

```python
    def test_lowpass_pairs_with_the_highpass_into_a_band(self):
        out = ac.cut_filters(cfg(highpass=True, highpass_hz=200,
                                 lowpass=True, lowpass_hz=3000), 5.0)
        self.assertIn("highpass=f=200", out, msg=f"chain was {out!r}")
        self.assertIn("lowpass=f=3000", out, msg=f"chain was {out!r}")
        self.assertLess(out.index("highpass=f=200"), out.index("lowpass=f=3000"),
                        msg=f"low-pass must follow the high-pass: {out!r}")

    def test_lowpass_off_adds_no_term(self):
        out = ac.cut_filters(cfg(lowpass=False, lowpass_hz=3000), 5.0)
        self.assertNotIn("lowpass", out, msg=f"chain was {out!r}")

    def test_an_inverted_band_is_not_second_guessed(self):
        # 4 kHz under a 5 kHz high-pass removes everything. The builder writes
        # what it was told, exactly as it does for a model path.
        out = ac.cut_filters(cfg(highpass=True, highpass_hz=5000,
                                 lowpass=True, lowpass_hz=4000), 5.0)
        self.assertIn("highpass=f=5000", out, msg=f"chain was {out!r}")
        self.assertIn("lowpass=f=4000", out, msg=f"chain was {out!r}")
```

- [ ] **Step 4: Run them to verify they fail**

Run: `python3 -m unittest tests.test_audio_chain -v -k lowpass`
Expected: FAIL — `cfg(lowpass=...)` is passed through but no term is emitted (and `KeyError` if `cfg()` reads the key from the schema).

- [ ] **Step 5: Declare the two fields in `tools/settings.py`**

Insert into the audio section's `SCHEMA`, immediately after the `highpass_hz` field, matching the neighbouring fields' shape (`key`, `label`, `help`, `section`, `scope`, `control`, `default`, plus `min`/`max`/`step` for the number):

- `key="lowpass"`, `label="Low-pass filter"`, `control="checkbox"`, `default=False`, `scope` copied from `highpass`, help: `"Cut everything above the low-pass cutoff. With the high-pass this makes a band: 200 Hz and 3 kHz leaves the range a voice lives in."`
- `key="lowpass_hz"`, `label="Low-pass cutoff (Hz)"`, `control="number"`, `default=3000`, `min=100`, `max=20000`, `step=100`, same `scope`, help: `"Where the low-pass starts cutting, in Hz. 3000 keeps speech and drops the hiss above it. Ignored while the low-pass is off."`

- [ ] **Step 6: Add `_lowpass` and use it in `tools/audio_chain.py`**

Add, directly after `_highpass`:

```python
def _lowpass(cfg) -> str | None:
    """The low-pass term, or None when it is off (0 Hz counts as off)."""
```

Body mirrors `_highpass`: return `None` unless `cfg.get("lowpass")` is truthy, read the cutoff from `cfg.get("lowpass_hz")` as a float, return `None` if it is not `> 0`, else `f"lowpass=f={hz:g}"`.

Then in `cut_filters`, append `_lowpass(cfg)` to the same collection `_highpass(cfg)` feeds, immediately after it, so the terms land high-pass then low-pass before the `dcshift` term.

- [ ] **Step 7: Run the tests to verify they pass**

Run: `python3 -m unittest tests.test_audio_chain tests.test_settings -v`
Expected: PASS, including the untouched `highpass` tests.

- [ ] **Step 8: Document the two keys in `README.md`**

Add two bullets to the Advanced group, immediately after the `highpass_hz` bullet and in that order, matching the file's existing bullet shape (the settings-section test parses them):

```
- `lowpass` (`off`) — <same sentence as the schema help>
- `lowpass_hz` (`3000`) — <same sentence as the schema help>
```

Then update the paragraph that spells out the fixed chain order so it reads high-pass then low-pass (the line currently starting with the high-pass term). No test pins that sentence; it is docs kept in sync with `cut_filters`.

- [ ] **Step 9: Run the whole suite and commit**

Run: `python3 -m unittest discover -s tests -v && node --test tests/*.mjs`
Expected: PASS.

```bash
git add tools/settings.py tools/audio_chain.py tests/test_settings.py tests/test_audio_chain.py README.md
git commit -m "feat(audio): pair the high-pass with a low-pass filter"
```

---

### Task 2: The bundled rnnoise models, and `anlmdn` as a second method

**Files:**
- Create: `tools/rnnoise_models.py`
- Create: `tools/rnnoise_models/{mp,lq,cb,bd,sh}.rnnn`
- Modify: `tools/audio_chain.py` (`_noise_reduction`)
- Create: `tests/test_rnnoise_models.py`
- Test: `tests/test_audio_chain.py` (the same chain class)
- Modify: `install.sh`
- Modify: `README.md` (the noise-reduction prose next to the `nr_method` bullet)

**Interfaces:**
- Consumes: nothing from Task 1.
- Produces:
  - `rnnoise_models.DIR: Path` — the directory holding the `.rnnn` files.
  - `rnnoise_models.MODELS: tuple[dict, ...]` with `name`, `label`, `signal`, `noise`, `file`.
  - `rnnoise_models.choices() -> list[dict]` — `[{"value": "", "label": "built-in default"}, {"value": name, "label": ...}, ...]`, the empty value first.
  - `rnnoise_models.model_path(value) -> str` — `""` for a blank value, the bundled file's absolute path when `value` is a bundled name, otherwise `value` unchanged.
  - `audio_chain._noise_reduction(cfg) -> str | None` now emits `"anlmdn"` for `nr_method == "anlmdn"`, `"arnndn=model=<resolved path>"` for `arnndn`, and bare `"afftdn"` otherwise.

- [ ] **Step 1: Vendor the five models**

From the repo root (public-domain model files, `GregorR/rnnoise-models`, master branch):

```bash
cd tools && mkdir -p rnnoise_models && cd rnnoise_models
base=https://raw.githubusercontent.com/GregorR/rnnoise-models/master
curl -sSfL -o mp.rnnn "$base/marathon-prescription-2018-08-29/mp.rnnn"
curl -sSfL -o lq.rnnn "$base/leavened-quisling-2018-08-31/lq.rnnn"
curl -sSfL -o cb.rnnn "$base/conjoined-burgers-2018-08-28/cb.rnnn"
curl -sSfL -o bd.rnnn "$base/beguiling-drafter-2018-08-30/bd.rnnn"
curl -sSfL -o sh.rnnn "$base/somnolent-hogwash-2018-09-01/sh.rnnn"
sha256sum -c <<'EOF'
4e84a448a4baf937992aaf4d10c8258007ec5d24219b6647dfd5fb4b563ad231  mp.rnnn
1957528b752799fddf06270bc5469af7cf54c3badc358544ae2abed730943ff9  lq.rnnn
f1357c4e5be9dee8467bead486dfced2d75b640c26ad0b594fa7f102322371d9  cb.rnnn
ae3f7411e1e6a884f839a4a145c394408398f09854dbc1216ee02faafc98a17b  bd.rnnn
70bb6685eb0c2a1d18e2918dca3fbfbd39317010b1802eb1b6ea73a92f3fdec0  sh.rnnn
EOF
```

Expected: five `OK` lines. A hash mismatch means stop — the bytes are not the reviewed ones.

- [ ] **Step 2: Write the failing catalogue tests**

`tests/test_rnnoise_models.py`:

```python
def test_every_bundled_voice_ships_its_file(self):
    for model in rnnoise_models.MODELS:
        path = Path(rnnoise_models.model_path(model["name"]))
        self.assertTrue(path.is_file(), f"{model['name']} ships no file")
        self.assertGreater(path.stat().st_size, 100_000, f"{model['name']} is too small to be a model")

def test_the_choices_offer_nothing_first_then_every_voice(self):
    values = [choice["value"] for choice in rnnoise_models.choices()]
    self.assertEqual(values[0], "")
    self.assertEqual(values[1:], [model["name"] for model in rnnoise_models.MODELS])

def test_a_blank_value_is_blank_and_a_path_is_passed_through(self):
    self.assertEqual(rnnoise_models.model_path(""), "")
    self.assertEqual(rnnoise_models.model_path("   "), "")
    self.assertEqual(rnnoise_models.model_path("/tmp/mine.rnnn"), "/tmp/mine.rnnn")

def test_every_voice_carries_a_label_and_what_it_is_for(self):
    for model in rnnoise_models.MODELS:
        for key in ("label", "signal", "noise"):
            self.assertTrue(model[key].strip(), f"{model['name']} has no {key}")
```

- [ ] **Step 3: Run them to verify they fail**

Run: `python3 -m unittest tests.test_rnnoise_models -v`
Expected: FAIL — no module named `rnnoise_models`.

- [ ] **Step 4: Write `tools/rnnoise_models.py`**

Module docstring: why five files ship inside the tool (arnndn needs a model file, the models carry no licence beyond public domain, and a user should not have to download one to try noise reduction), and that the upstream names are not meaningful so the labels are.

Then: `DIR = Path(__file__).resolve().parent / "rnnoise_models"`, and `MODELS` in this order, with the signal/noise split from the upstream README as plain language in `label` (this order is what the picker shows):

| name | file | upstream name | signal / noise | label |
| --- | --- | --- | --- | --- |
| `mp` | `mp.rnnn` | marathon-prescription | general / general | `General noise in general audio` |
| `lq` | `lq.rnnn` | leavened-quisling | general / voice | `Voice in general audio` |
| `cb` | `cb.rnnn` | conjoined-burgers | recording / general | `General noise in a clean recording` |
| `bd` | `bd.rnnn` | beguiling-drafter | recording / voice | `Voice in a clean recording` |
| `sh` | `sh.rnnn` | somnolent-hogwash | recording / speech | `Speech in a clean recording` |

`choices()` returns the empty entry first (`{"value": "", "label": "Nothing — the method's own default"}`), then one entry per model with `value=name` and `label=label`. `model_path(value)` : `text = (value or "").strip()`; return `""` if not text; return `str(DIR / entry["file"])` if `text` equals a model's `name`; else return `text`.

- [ ] **Step 5: Run the catalogue tests to verify they pass**

Run: `python3 -m unittest tests.test_rnnoise_models -v`
Expected: PASS (five files exist, each over 100 kB).

- [ ] **Step 6: Write the failing chain tests**

In `tests/test_audio_chain.py`, in the same class:

```python
    def test_anlmdn_is_available_as_a_second_method(self):
        out = ac.cut_filters(cfg(noise_reduction=True, nr_method="anlmdn"), 5.0)
        self.assertIn("anlmdn", out, msg=f"chain was {out!r}")
        self.assertNotIn("afftdn", out, msg=f"chain was {out!r}")
        self.assertNotIn("arnndn", out, msg=f"chain was {out!r}")

    def test_a_bundled_voice_becomes_its_shipped_path(self):
        out = ac.cut_filters(cfg(noise_reduction=True, nr_method="arnndn", nr_model="lq"), 5.0)
        path = rnnoise_models.model_path("lq")
        self.assertTrue(path.endswith(".rnnn"), msg=path)
        self.assertIn(f"arnndn=model={path}", out, msg=f"chain was {out!r}")

    def test_the_selected_method_wins_when_a_voice_is_also_set(self):
        out = ac.cut_filters(cfg(noise_reduction=True, nr_method="afftdn", nr_model="lq"), 5.0)
        self.assertNotIn("arnndn", out, msg=f"chain was {out!r}")
        self.assertIn("afftdn", out, msg=f"chain was {out!r}")

    def test_a_deleted_bundled_voice_is_still_emitted(self):
        path = rnnoise_models.model_path("mp")
        out = ac.cut_filters(cfg(noise_reduction=True, nr_method="arnndn", nr_model="mp"), 5.0)
        self.assertIn(f"arnndn=model={path}", out, msg=f"chain was {out!r}")
```

(`test_a_deleted_bundled_voice_is_still_emitted` keeps the builder honest about not stat-ing: it asserts the path is written even though the builder never checks the file. `test_the_selected_method_wins_when_a_voice_is_also_set` pins Review Focus 2.)

- [ ] **Step 7: Run them to verify they fail**

Run: `python3 -m unittest tests.test_audio_chain -v -k voice` (if the filter skips any of the four, run the four by name)
Expected: FAIL — `anlmdn` is unknown so `_noise_reduction` falls through to `afftdn`, and `lq` is emitted verbatim as a path.

- [ ] **Step 8: Teach `_noise_reduction` the new method and the bundled names**

In `tools/audio_chain.py`, import the catalogue next to the other intra-tool imports (`import rnnoise_models`). Rewrite `_noise_reduction(cfg)` to branch: `method = cfg.get("nr_method", "afftdn")`; `arnndn` resolves `model = rnnoise_models.model_path(cfg.get("nr_model"))`, raises `NoiseModelMissing` when the result is blank (keep the existing message's `"rnnoise model"` wording and add that a voice can be picked in the panel), and returns `f"arnndn=model={model}"`; `anlmdn` returns `"anlmdn"`; anything else returns `"afftdn"`. The existing bare-`afftdn` and whitespace-model tests must still pass unchanged.

- [ ] **Step 9: Run the chain tests to verify they pass**

Run: `python3 -m unittest tests.test_audio_chain -v`
Expected: PASS, including the four earlier noise-reduction tests.

- [ ] **Step 10: Keep the files honest in `install.sh` and the README**

In `install.sh`, beside the existing `tools/sample_tool.py` guard (around line 76), fail with a clear message when a bundled model is missing:

```bash
for model in mp lq cb bd sh; do
    if [ ! -f "$ROOT/tools/rnnoise_models/$model.rnnn" ]; then
        echo "error: rnnoise model missing at $ROOT/tools/rnnoise_models/$model.rnnn" >&2
        exit 1
    fi
done
```

In `README.md`, extend the prose next to the `nr_method` bullet (the sentence listing what the noise-reduction stage can be) so it names `anlmdn` and states that `arnndn` runs one of five bundled voices. The `nr_model` bullet and its default are Task 3's business.

- [ ] **Step 11: Run the whole suite and commit**

Run: `python3 -m unittest discover -s tests -v`
Expected: PASS (the stdlib-only guard still passes: the new module imports nothing outside the stdlib and the `.rnnn` files are not Python).

```bash
git add tools/rnnoise_models.py tools/rnnoise_models tests/test_rnnoise_models.py tools/audio_chain.py tests/test_audio_chain.py install.sh README.md
git commit -m "feat(audio): bundle five rnnoise voices and add anlmdn"
```

---

### Task 3: Offer the voices in the panel

**Files:**
- Modify: `tools/settings.py` (`nr_method` choices, `nr_model` control and help)
- Test: `tests/test_settings.py` (the advanced-section tests)
- Test: `tests/test_audio_chain.py` (one line: a whitespace model is still refused after the control change)
- Modify: `README.md` (the `nr_method` and `nr_model` bullets)

**Interfaces:**
- Consumes: `rnnoise_models.choices()` from Task 2, and `rnnoise_models.model_path()` (already inside the builder).
- Produces: `nr_method` choices `("afftdn", "anlmdn", "arnndn")`; `nr_model` as a `select` whose choices are `rnnoise_models.choices()`; both keys keep their current `scope` and `section`. The panel renders both from the schema with no JS change (the existing renderer already handles `select`).

- [ ] **Step 1: Write the failing schema tests**

In `tests/test_settings.py`, in the advanced-section class:

```python
    def test_nr_method_offers_two_denoisers_and_one_model_method(self):
        choices = [choice["value"] for choice in st.FIELDS["nr_method"]["choices"]]
        self.assertEqual(choices, ["afftdn", "anlmdn", "arnndn"])

    def test_nr_model_offers_the_bundled_voices(self):
        field = st.FIELDS["nr_model"]
        self.assertEqual(field["control"], "select")
        self.assertEqual([choice["value"] for choice in field["choices"]],
                         [choice["value"] for choice in rnnoise_models.choices()])

    def test_an_unbundled_voice_is_refused_by_name(self):
        with self.assertRaises(ValueError) as ctx:
            st.validate({"nr_model": "nope"})
        self.assertIn("nr_model must be one of", str(ctx.exception))
```

Then in `test_values_are_coerced_to_the_control`, replace the `nr_model` whitespace assertion (a text field no longer strips it) with:

```python
        self.assertEqual(clean["nr_model"], "lq")          # a choice, kept as sent
        self.assertEqual(clean["cache_dir"], "/tmp/x")     # text still strips
```

- [ ] **Step 2: Run them to verify they fail**

Run: `python3 -m unittest tests.test_settings -v`
Expected: FAIL — no `anlmdn` choice, `nr_model` is still a `text` field.

- [ ] **Step 3: Change the two fields in `tools/settings.py`**

`nr_method`: add `"anlmdn"` to `choices` between `afftdn` and `arnndn`, and extend `help` so it says what each does in one clause (`afftdn` is the built-in spectral denoiser and needs nothing, `anlmdn` is the non-local-means denoiser, `arnndn` runs a bundled rnnoise voice).

`nr_model`: `control` becomes `"select"`, `choices` becomes `rnnoise_models.choices()`, keep `default=""` and the same `scope`, `label` becomes `"Noise-reduction voice"`, and `help` becomes: `"Which rnnoise voice arnndn runs. The bundled voices differ in what they were trained on; the picker labels each one. Ignored by afftdn and anlmdn."` Import the catalogue at the top of the module (`import rnnoise_models`) — a plain intra-`tools/` import, which the stdlib-only guard already allows for first-party modules.

- [ ] **Step 4: Run the schema tests to verify they pass**

Run: `python3 -m unittest tests.test_settings -v`
Expected: PASS. The README-section test will now fail if the `nr_model` bullet's shown default does not match; the empty select default prints as (``), and `test_each_group_holds_exactly_its_own_section` will catch an out-of-order bullet.

- [ ] **Step 5: Update the two README bullets**

`nr_method`: shown default stays `afftdn`; the text names `anlmdn` alongside `afftdn` and `arnndn`. `nr_model`: shown default becomes (``), text states it picks one of the five bundled voices and is ignored by the other two methods. Keep the bullets in schema order.

- [ ] **Step 6: Check the builder still refuses a blank voice**

Run: `python3 -m unittest tests.test_audio_chain -v -k "arnndn"`
Expected: PASS unchanged — `test_arnndn_without_a_model_refuses_clearly` and `test_arnndn_with_a_whitespace_only_model_refuses_too` still hold, since `_noise_reduction` is the guard and the schema is not.

- [ ] **Step 7: Run the whole suite and commit**

Run: `python3 -m unittest discover -s tests -v`
Expected: PASS.

```bash
git add tools/settings.py tests/test_settings.py README.md
git commit -m "feat(settings): offer the bundled rnnoise voices in a picker"
```

---

### Task 4: The picker is live only for `arnndn`

**Files:**
- Modify: `extension/content.js` (`syncModelPicker`, called at the end of `renderFields`)
- Test: `tests/test_widget_wiring.mjs`

**Interfaces:**
- Consumes: the `nr_method` select and `nr_model` select the panel rendered from Task 3's schema (`settingsState.inputs.get("nr_method")`, `.get("nr_model")`).
- Produces: `syncModelPicker()` — a no-argument function in the widget that greys the model row unless the method is `arnndn`, and that is re-run from the method's `change` event. It never writes a value and never posts anything.

- [ ] **Step 1: Write the failing wiring test**

In `tests/test_widget_wiring.mjs`:

```js
test("the voice picker is live only while arnndn is selected", () => {
  const src = extract("syncModelPicker");
  assert.match(src, /nr_method/);
  assert.match(src, /nr_model/);
  assert.match(src, /\.disabled\s*=/);
  assert.match(src, /"arnndn"/);
});
```

- [ ] **Step 2: Run it to verify it fails**

Run: `node --test tests/*.mjs`
Expected: FAIL — `syncModelPicker` is not a function in `content.js` (`extract` fails closed).

- [ ] **Step 3: Write `syncModelPicker()` in `extension/content.js`**

Add, next to the other two-space-indented widget functions (the extractor takes a top-level function whose body ends in `\n  }`):

```js
  // rnnoise needs a voice and the other two methods ignore one, so the row is
  // live only while arnndn is selected. The value is left alone: a greyed row
  // says why it does not matter right now without losing the choice.
  function syncModelPicker() {
    const method = settingsState.inputs.get("nr_method");
    const model = settingsState.inputs.get("nr_model");
    if (!method || !model) return;
    const pick = () => { model.disabled = method.value !== "arnndn"; };
    method.addEventListener("change", pick);
    pick();
  }
```

Call `syncModelPicker();` once at the end of `renderFields()`, after the section loop has built every input.

- [ ] **Step 4: Run the test to verify it passes**

Run: `node --test tests/*.mjs`
Expected: PASS, including the existing panels tests.

- [ ] **Step 5: Commit**

```bash
git add extension/content.js tests/test_widget_wiring.mjs
git commit -m "feat(widget): grey the rnnoise voice row unless arnndn is on"
```

---

### Task 5: "Isolate audio speech" — one click sets the band

**Files:**
- Modify: `extension/content.js` (`SPEECH_BAND`, `SPEECH_KEYS`, `matchesSpeechBand`, `setSpeechBandControl`, `installSpeechPreset`)
- Test: `tests/test_widget_wiring.mjs`
- Modify: `README.md` (a sentence in the Settings prose)

**Interfaces:**
- Consumes: the four panel inputs from Task 1 (`highpass`, `highpass_hz`, `lowpass`, `lowpass_hz`) via `settingsState.inputs`, and the advanced section's row host in `renderFields`.
- Produces: `installSpeechPreset(host)` — appends one checkbox row labeled `Isolate audio speech` with id `spottytube-set-isolate_speech`, and keeps its tick derived from the four controls. It is **not** a setting: it is never registered in `settingsState.inputs`, so `collectValues()` cannot post it and the bridge never sees an unknown key. It writes the four visible values only; it never hides state and never overrides anything else (no loudness, no fades, no noise reduction).

- [ ] **Step 1: Write the failing wiring test**

In `tests/test_widget_wiring.mjs`:

```js
test("the speech shortcut sets the band, never posts itself", () => {
  const src = extract("installSpeechPreset");
  assert.match(src, /highpass_hz/);
  assert.match(src, /lowpass_hz/);
  assert.match(src, /Isolate audio speech/);
  assert.doesNotMatch(src, /settingsState\.inputs\.set/);
  assert.doesNotMatch(src, /collectValues/);
});
```

- [ ] **Step 2: Run it to verify it fails**

Run: `node --test tests/*.mjs`
Expected: FAIL — no `installSpeechPreset` in `content.js`.

- [ ] **Step 3: Write the preset in `extension/content.js`**

Add the constants beside the widget's other module-level constants:

```js
  // The band a voice lives in: 200 Hz to drop the rumble under it, 3 kHz to
  // drop the hiss above it. A shortcut over four real settings, not a setting
  // of its own, so nothing is posted for it and nothing is hidden when it is
  // used: the four controls show exactly what Save will send.
  const SPEECH_BAND = { highpass_hz: 200, lowpass_hz: 3000 };
  const SPEECH_KEYS = ["highpass", "highpass_hz", "lowpass", "lowpass_hz"];
```

Add the three functions (two-space indent, same style as `syncModelPicker`):

```js
  function matchesSpeechBand(input, want) {
    return input.type === "checkbox" ? input.checked === want
      : String(input.value).trim() === String(want);
  }

  function setSpeechBandControl(input, want) {
    if (input.type === "checkbox") input.checked = want;
    else input.value = String(want);
  }

  function installSpeechPreset(host) {
    const boxes = {};
    SPEECH_KEYS.forEach((key) => { boxes[key] = settingsState.inputs.get(key); });
    // An older bridge without the low-pass sends no row for it: no shortcut.
    if (SPEECH_KEYS.some((key) => !boxes[key])) return;
    const row = document.createElement("div");
    row.className = "srow";
    const label = document.createElement("label");
    label.textContent = "Isolate audio speech";
    label.title = "Sets the high-pass to 200 Hz and the low-pass to 3 kHz: the "
      + "band a voice lives in, with the rumble and the hiss outside it. "
      + "Ticking it turns both filters on; unticking turns both off.";
    const box = document.createElement("input");
    box.type = "checkbox";
    box.id = "spottytube-set-isolate_speech";
    label.htmlFor = box.id;
    const sync = () => {
      box.checked = matchesSpeechBand(boxes.highpass, true)
        && matchesSpeechBand(boxes.highpass_hz, SPEECH_BAND.highpass_hz)
        && matchesSpeechBand(boxes.lowpass, true)
        && matchesSpeechBand(boxes.lowpass_hz, SPEECH_BAND.lowpass_hz);
    };
    box.addEventListener("change", () => {
      setSpeechBandControl(boxes.highpass, box.checked);
      setSpeechBandControl(boxes.lowpass, box.checked);
      if (box.checked) {
        setSpeechBandControl(boxes.highpass_hz, SPEECH_BAND.highpass_hz);
        setSpeechBandControl(boxes.lowpass_hz, SPEECH_BAND.lowpass_hz);
      }
      sync();
    });
    SPEECH_KEYS.forEach((key) => { boxes[key].addEventListener("change", sync); });
    row.appendChild(label);
    row.appendChild(box);
    row.title = label.title;
    host.appendChild(row);
    sync();
  }
```

The tick is derived, never remembered: editing any of the four by hand re-derives it, so the box can never claim a band that Save would not send. Unticking turns both filters off and leaves the two cutoffs where they are.

- [ ] **Step 4: Place it in `renderFields()`**

Inside `renderFields`'s section loop, immediately after the loop that appends the section's field rows (so `settingsState.inputs` already holds the four keys), add:

```js
        if (section.key === "advanced") installSpeechPreset(host);
```

`host` is the same element the section's rows were appended to. On a bridge too old to send `lowpass`/`lowpass_hz`, `installSpeechPreset` returns without a row (Review Focus: no half-shortcut, no broken panel).

- [ ] **Step 5: Run the test to verify it passes**

Run: `node --test tests/*.mjs`
Expected: PASS.

- [ ] **Step 6: Note the shortcut in `README.md`**

Add one sentence to the Settings prose (near the high-pass/low-pass bullets): the `Isolate audio speech` tick in the panel is a shortcut that sets the high-pass to 200 Hz and the low-pass to 3 kHz; it is not a setting of its own and is not saved as one.

- [ ] **Step 7: Confirm the panel still posts only schema keys**

Run: `node --test tests/*.mjs && grep -n "isolate_speech" extension/content.js`
Expected: the tests pass; the only hit is the input's id, and no `collectValues` reference to it (the shortcut never becomes a posted key — the bridge rejects unknown settings).

- [ ] **Step 8: Commit**

```bash
git add extension/content.js tests/test_widget_wiring.mjs README.md
git commit -m "feat(widget): add the one-click speech band shortcut"
```

---

### Task 6: A save that changed nothing device-side leaves the card alone

**Files:**
- Modify: `bridge/spottytube_bridge.py` (`_post_settings`)
- Modify: `extension/content.js` (`saveSettings`)
- Test: `tests/test_bridge.py` (`TestSettingsPayload`)
- Test: `tests/test_widget_wiring.mjs`

**Interfaces:**
- Consumes: `app_settings.CARD_KEYS`, `app_settings.load()`, `write_card_config(cfg)` (all existing), and the widget's `closeSettings()`, `setStatus(text, kind)`, `setSMsg(text)`, `cacheSettings`, `applySettings` (all existing).
- Produces: POST `/settings` returns `card_config` **only** when at least one `CARD_KEYS` value differs from what was stored before the save; `saveSettings()` in the panel closes the panel on success (same outcome as Cancel) and reports the card note on the main status line instead of inside the panel.

- [ ] **Step 1: Write the failing bridge tests**

In `tests/test_bridge.py`, in `TestSettingsPayload`, add a `setUp`/`tearDown` pair that pins "no card" whatever this machine has mounted, plus the two tests:

```python
    def setUp(self):
        super().setUp()
        self._visible_card = bridge.visible_card
        bridge.visible_card = lambda: None

    def tearDown(self):
        bridge.visible_card = self._visible_card
        super().tearDown()

    def test_a_save_that_changes_no_device_value_leaves_the_card_alone(self):
        # The panel posts every field, device keys included and unchanged: that
        # is not a reason to rewrite SK/config.txt, and not a reason to nag.
        _, body, _ = self.request("/settings")
        status, reply, _ = self.request("/settings", method="POST", body=body["settings"])
        self.assertEqual(status, 200)
        self.assertTrue(reply["ok"], msg=reply)
        self.assertNotIn("card_config", reply)

    def test_a_changed_device_value_raises_the_note_once(self):
        _, body, _ = self.request("/settings")
        values = dict(body["settings"], mid_ch_a=3)
        _, first, _ = self.request("/settings", method="POST", body=values)
        self.assertIn("card_config", first)
        self.assertIn("no card", first["card_config"]["warning"])
        _, second, _ = self.request("/settings", method="POST", body=values)
        self.assertNotIn("card_config", second)
```

(`mid_ch_a=3` keeps the cross-check happy: it must differ from the stored `mid_ch_b`.)

- [ ] **Step 2: Run them to verify they fail**

Run: `python3 -m unittest tests.test_bridge.TestSettingsPayload -v`
Expected: FAIL — the first test sees a `card_config` (every card key is in the posted body), and the second sees one on the second save too.

- [ ] **Step 3: Compare before and after in `_post_settings`**

In `bridge/spottytube_bridge.py`, in `_post_settings`, capture the stored values immediately before the save (`before = app_settings.load()`, next to where `merged` is computed and before `app_settings.save(merged)`), and replace the card-write guard:

```python
        # The panel posts every field it renders, so "posted" is not "changed".
        # Only a real change to a device value is worth rewriting SK/config.txt,
        # and only a real change should raise the no-card note.
        if any(merged[key] != before[key] for key in app_settings.CARD_KEYS):
            reply["card_config"] = write_card_config(merged)
```

`before` must be read before `save(merged)` overwrites the file, and `merged` (the coerced full config) is what gets compared, not the raw body.

- [ ] **Step 4: Run the bridge tests to verify they pass**

Run: `python3 -m unittest tests.test_bridge -v`
Expected: PASS, including the existing `/settings` GET test.

- [ ] **Step 5: Write the failing bridge tests for a mounted card**

```python
    def test_an_unchanged_save_leaves_the_card_file_alone(self):
        import tempfile
        with tempfile.TemporaryDirectory() as root:
            (Path(root) / "SK").mkdir()
            bridge.visible_card = lambda: root
            _, body, _ = self.request("/settings")
            self.request("/settings", method="POST", body=body["settings"])
            self.assertFalse((Path(root) / "SK" / "config.txt").exists(),
                             msg="an unchanged save rewrote the card")

    def test_a_changed_device_value_with_a_card_writes_it(self):
        import tempfile
        with tempfile.TemporaryDirectory() as root:
            (Path(root) / "SK").mkdir()
            bridge.visible_card = lambda: root
            _, body, _ = self.request("/settings")
            values = dict(body["settings"], mid_ch_a=3)
            _, reply, _ = self.request("/settings", method="POST", body=values)
        written = reply["card_config"]["written"]
        self.assertTrue(written, msg=reply)
        self.assertTrue(written.endswith("SK/config.txt"), msg=written)
```

Run: `python3 -m unittest tests.test_bridge.TestSettingsPayload -v`
Expected: the unchanged-save test FAILS (today every save writes the file) and the changed-save test PASSES already — it is the guard against the fix going too far and never writing at all (Review Focus 5). After Step 3 both pass.

- [ ] **Step 6: Write the failing widget test**

In `tests/test_widget_wiring.mjs`:

```js
test("a successful save leaves the panel like cancelling does", () => {
  const src = extract("saveSettings");
  assert.match(src, /closeSettings\(\)/);
  assert.match(src, /card_config/);
  assert.match(src, /setStatus\(/);
});
```

Run: `node --test tests/*.mjs`
Expected: FAIL — `saveSettings` keeps the panel open and writes the card note into the panel.

- [ ] **Step 7: Make save behave like cancel, and put the note on the status line**

In `extension/content.js`'s `saveSettings`, replace the tail (after the ok branch has stored the reply) so the panel closes on success and the card note lands on the main status line:

```js
      settingsState.values = reply.settings || settingsState.values;
      cacheSettings(reply.settings);
      applySettings(reply.settings);
      const card = reply.card_config || {};
      let message = "settings saved";
      let kind = "";
      if (card.error || card.warning) {
        message = card.error || card.warning;
        kind = "warn";
      } else if (card.written) {
        message = "settings saved \u2014 config.txt written";
      }
      el.ssave.disabled = false;
      el.scancel.disabled = false;
      closeSettings();
      if (!ui.busy) setStatus(message, kind);
```

The failure branch is untouched: a save that errored keeps the panel open with the errors in it. The panel's own `setSMsg` note is no longer used for the card, because the panel is gone by then.

- [ ] **Step 8: Run the tests to verify they pass**

Run: `node --test tests/*.mjs && python3 -m unittest tests.test_bridge -v`
Expected: PASS.

- [ ] **Step 9: Run the whole suite and commit**

Run: `python3 -m unittest discover -s tests -v && node --test tests/*.mjs`
Expected: PASS.

```bash
git add bridge/spottytube_bridge.py extension/content.js tests/test_bridge.py tests/test_widget_wiring.mjs
git commit -m "fix(settings): write the card only when a device value changed"
```
