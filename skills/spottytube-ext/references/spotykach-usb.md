# Spotykach USB transfer protocol

How the tool lands a WAV on the deck, and how to find out what the firmware
will accept without touching the user's samples. The protocol lives in
tools/sk_usb.py, placement in tools/sk_install.py, headers in
tools/wav_builder.py. Read those dataclasses (DeviceInfo, SlotInfo) before
writing code against them -- their field names are the contract.

## Identify the unit

- `amidi -l` lists MIDI ports; the deck appears as `Spotykach MIDI 1`. MIDI is
  not the transfer channel, it is only a liveness signal.
- Transfers go over the USB serial port. `find_serial_port(wait=6.0)` waits
  for it to enumerate. `SkLink.open()` is a context manager and enters
  transfer mode itself -- do not hand-roll that step.
- Dump `DeviceInfo` first in any probe: protocol version, firmware string,
  tape count, slots per tape, tape names, max_frames, free_kib. It tells you
  what you are actually writing to before you write.

## Frame facts

- `DEVICE_FORMAT = {"sample_rate": 48000, "channels": 2, "bits": 32,
  "format": 3}` -- 48 kHz, stereo, 32-bit, tag 3 (plain IEEE float), never
  0xFFFE.
- `STATUS` maps the reply byte to a sentence; 12 is "device rejected the file
  format". Status 1 and 11 are retriable and the link retries them itself;
  anything else is a hard stop. Surface the sentence, not the raw number.
- Indexing: `upload(tape_index, slot_index, data)` takes BOTH zero-based.
  sk_install.write() passes `self._tape_index(tape), slot - 1`, which is why
  user-facing slots run 1..6 and tapes are the letters in `info.tape_names`
  (order B G P R T Y).
- `check_uploadable()` is a host-side courtesy check against DEVICE_FORMAT. It
  is not the firmware's opinion, and passing it proves nothing about the deck.
  Bypass it deliberately when probing.

## Probing firmware acceptance non-destructively

Use this whenever a change alters the file the deck receives -- channel count,
bit depth, format tag, sample rate -- and no documentation answers whether the
firmware takes it.

1. `list_slots()`, pick a slot the deck reports empty. If there is none, do not
   run: overwriting the user's samples to satisfy a test is not acceptable.
2. Build the variant WAVs (48 kHz f32le, wav_builder header rules).
3. Upload through the link's own frames, not through the install path, so no
   placement, bump/append or archive logic runs.
4. Upload a known-good file as the control, then the variant. Control passes /
   variant fails isolates the file shape as the cause, not the link.
5. Read back with `download(...)` / `inspect_wav(...)`, then `remove(...)` the
   probe slot in a `finally` block, and re-check that the slot reads empty.
   The instrument must be left exactly as found.

Known result: the firmware refuses a 1-channel WAV with status 12 while the
identical 2-channel file uploads fine. Mono output is therefore dual mono, and
the stored file is always 2 channels.

## Loading tools/*.py from a standalone probe

The probe runs outside the test harness, so it loads repo modules by path.
Register each module in sys.modules before exec_module:

    import importlib.util, sys

    spec = importlib.util.spec_from_file_location("sk_usb", path)
    module = importlib.util.module_from_spec(spec)
    sys.modules["sk_usb"] = module          # required, not optional
    spec.loader.exec_module(module)

Without the sys.modules line a module-level `@dataclass` raises
AttributeError: 'NoneType' object has no attribute '__dict__' -- dataclasses
resolves the class's `__module__` through sys.modules to evaluate its
annotations. Load wav_builder the same way.

## Is the deck idle, mid-transfer, or stuck?

Both modes can be told apart from outside the process, with no sudo:

    amidi -l              # IO  hw:X,0,0  Spotykach MIDI 1   -> idle, MIDI mode
    ls -l /dev/ttyACM*    # exists only while in transfer mode
    lsof /dev/ttyACM0     # the process holding the port, while transferring
    pgrep -af sample_tool # a running job, if any

The unit re-enumerates between the modes, so the two signals flip together and
the USB device number changes every cycle. `journalctl -k` shows
`USB disconnect, device number N`, then `new full-speed USB device number N+1`
plus, in transfer mode, `cdc_acm 3-9:1.0: ttyACM0: USB ACM device`. A different
device number in a later log is a mode switch, not a re-plug. While transferring,
`amidi -l` lists nothing at all.

Recovered reads as: no /dev/ttyACM*, `amidi -l` lists the deck, `lsof` empty, no
sample_tool in pgrep, `/status` usb.detail saying "connected, will switch to
transfer mode" (that sentence means idle and ready, it is not a warning), and
/health at `pending_jobs: 0`. The absence of a log line proves nothing; these do.

## Where a job's wall time goes

The USB write phase dominates, and the deck spends all of it in transfer mode --
which is what a four-minute "stuck in write mode" report is really describing.

Read the phase split without a profiler attached (py-spy wants root here):

    curl -s http://127.0.0.1:8765/jobs/<id>   # created, finished, result.shifted
    stat -c '%y  %n' <segment WAV>            # when the cut landed
    journalctl -k --since "<midnight>" | grep -iE 'cdc_acm|ttyACM|0483'

On two measured bump jobs: `created` to segment mtime was 1-7 s (the download
was already cached), the ttyACM0 window opened in that same second, the kernel
re-listed the deck as MIDI at the finish second, and the whole job ran 253-254 s
for `shifted: 10` and `shifted: 11` alike -- about 24 s per file moved.

So the cost is per file, and elapsed time scales with `shifted`, not with the
length of the cut: a bump rewrites its whole chain at ~24 s each (a full tape is
minutes of USB), while append touches one slot. Say this when explaining why the
deck looked wedged.
