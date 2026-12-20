# Incident Notes

Two incidents threatened the data during the project. In both, the first explanation was "the drive is failing." In both, the evidence said otherwise, and no data was lost.

## Incident 1: Filesystem corruption after a disconnect

**What happened.** The drive disconnected from the virtual machine in the middle of an operation. When it was remounted, routine file listings returned a cascade of input/output errors.

**Diagnosis.** The errors came from the filesystem's own index, not from the files. The NTFS Master File Table and its mirror copy no longer agreed, which is what an unclean disconnect produces.

**Fix.** Repaired the index with `ntfsfix`.

**Proof.** A repair that looks fine in one folder is not proof. I walked every file on the volume and sent errors to a log stored off the drive:

```
sudo find [mountpoint]/RAW/ -type f 2>~/io_errors.txt 1>/dev/null
```

| Check | Result |
|---|---|
| Files walked | 1,668,912 |
| Errors logged | 0 |

**Prevention.** Disabled USB selective suspend and sleep on the host during working sessions.

**Limit of the proof.** This shows every file can be located. It does not show every file's contents are intact. That is what hash verification during migration is for, and it is why recommendation R4 exists.

## Incident 2: USB resets that looked like drive failure

**What happened.** A search command entered a known damaged area. The system hung, then recovered.

**Evidence from the kernel log (`dmesg`).**

| Event | Count |
|---|---|
| USB device resets | 6 |
| Hung read command | 1, lasting 215 seconds before it aborted |
| Buffer I/O errors at the encryption layer | 8 |

**Diagnosis.** The pattern separated two possible faults:

- **The connection:** SMART showed zero cable and signal errors, so the USB link itself was sound.
- **The drive:** no new reallocated sectors appeared afterwards, so the damage had not spread.

The drive was retrying a read on an old damaged area, and the retries stalled the USB bus. That is a bounded, known problem, not a dying drive.

**Root cause.** My own command. The exclusion for damaged folders was placed after the other filters, so `find` entered the damaged folder before the exclusion applied. The corrected pattern puts the exclusion first:

```
find <root> \
    \( -path "*[damaged-area-1]*" -o -path "*[damaged-area-2]*" \) -prune -o \
    -type f -name "<target>" -print
```

**Recovery.** A targeted power cycle and remount, verified before telling the supervisor. This avoided a multi-day imaging effort and an unnecessary alarm.

**Working rule that came out of it.** Moving files that are already characterized is safe. Commands that read broadly (searches, size sweeps, opening files) are scoped narrowly and followed by a kernel log check.

## Drive health across the project

| SMART attribute | Value | What it meant |
|---|---|---|
| Reallocated sectors | 0 | Nothing permanently remapped |
| Pending sectors | 55 | Unstable sectors, count fixed across all sessions |
| Offline uncorrectable | 54 | Failed in self-test |
| CRC errors | 0 | Cable and connection sound |

The fixed pending-sector count, together with low power-on hours, pointed to past physical damage and not wear. The supervisor was advised to take a full read-only image of the drive.
