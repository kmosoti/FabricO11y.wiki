# Shared Cargo cache recovery pre-flight

Prospective C-049 execution plan. No control, dry run or deletion has run.
Independent Moss review corrected journal/root/hardlink findings; final delta adds a protected KEEP hardlink to the tiny control.

## shared-cargo-clear-plan-01.md

SHA256 `f53e2551618900f3247b509bc4a50f6389e679d4fbd9b9c511fb57061c3d165d`.

```markdown
# Shared Cargo cache recovery, prospective plan

Owner C-049 supersedes the unrun incremental/library/example proposals. Olo is
the only executor; no project/compiler/guest runs concurrently. Pip reviews
this exact plan before deletion. No cleanup has run under this plan.

Frozen read-only source checkout: service-reader-status
101d9dfb9099cd933db871130f7d72120d235575, clean. Ordinary driver
run-step-shared-cargo-clear.py performs a fresh strict subordinate-UID census,
requires observed DATA bytes plus the full 1,073,741,824-byte reservation <=
95,000,000,000, uses the unchanged resource_group launcher (16 GiB high,
20 GiB max, no swap, 1,800 seconds), records command/exit/log/actual stopped
resource receipts, and checks the storage ceiling while running. No compile.

Inventory: fenn-shared-cargo-cache-preinventory-01.manifest.json SHA256
7c72184a8addeae5266625f718739c82968d27f54a5387ae9dbd9d3dbab4122d;
classification review SHA256
2eafe95497bf1308b6262df726f46a667eba77b3d112f80a783758dcb6f47a2e.
106,119 lstat entries; regular logical path bytes 57,440,485,788;
distinct regular inode bytes 52,837,696,069. All 14,781 hardlink inode groups'
st_nlink equals the inventoried alias count, so no remaining outside alias.
DATA and named owner-checkout scans found no outside symlink into Cargo;
there is no claim of a whole-host symlink scan. No symlink/descendant mount
inside Cargo. 189 conservative name flags were classified from actual Cargo
fingerprint/dep-info/ELF layout; no unresolved flags remain. Pending #41–#46
inputs and frozen package/console/receipts are outside Cargo with no aliases.

Remove only six classified top entries after one same-filesystem atomic rename:

| Entry | Regular logical path bytes |
| --- | ---: |
| .rustc_info.json | 1,307 |
| CACHEDIR.TAG | 177 |
| debug | 51,106,176,064 |
| release | 2,942,812,759 |
| wasm32-unknown-unknown | 1,509,938,818 |
| x86_64-unknown-linux-gnu | 1,861,767,658 |

Preserve whole kani (15,487,513 bytes), wasm-bindgen (4,300,712), and tmp
(780 bytes, including three actual counterexample JSONs). Those 19,789,005
bytes remain in cargo.clearing-shared-cargo-clear-01, never swept by extension
or broad rm. Packages, sources, historical results, failures, toolchains,
dependency caches, VM inputs, credentials, and owner data remain outside the
selected entries. Keep full inventory/failure metadata, including 122.82 MB
of private scan records, through reconciliation; no implicit second cleanup.

The helper opens all 20 inventoried Cargo lock files read-only, acquires
LOCK_EX|LOCK_NB, and holds the descriptors throughout deletion. Its guards
require canonical paths, regular/directory ownership, no descendant mounts,
exact frozen metadata/entry sets, and no active other project/compiler/guest.
Root FD/path metadata binds the frozen original before rename. Remaining
directories and unaffected files keep exact metadata; only exact inodes
whose aliases were removed by this helper may lose that known nlink count
and change ctime. The renamed root may reflect its own sibling removals.
Advisory locks/idle checks require coordinated serial quiescence; they do
not prevent an unrelated uncoordinated writer recreating the namespace.

Receipts are atomically replaced with file/parent fsync. Each selected top
entry is journaled as pending before FD-relative no-follow deletion. Any
failure/interruption retains the quarantine and the last durable receipt;
there is no automatic retry or expansion of the eligible set. Unknown whole
directories are content-hashed before/after. Actual filesystem available/free
bytes are recorded before/after, together with actual removed logical path
bytes. Final strict namespace census and process/unit/RAM observations are
reported separately, distinguishing logical reduction from physical gain.

Run controls, then dry, then execute ONLY if the preceding exact command exits
0 with a confirmed stopped receipt and no drift/unexpected entry is observed.
Control fixtures are tiny, DATA-backed, removed on success, retained on failure.
They cover entry drift, symlink, same-device mount, busy read-only lock,
replacement immediately before rename, interruption after one removal with
hardlink metadata accounted, failed journal publication preserving the prior
record, and quarantine preservation of unclassified content.

For MODE=control,dry,execute in this order, the exact command is:

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-shared-cargo-clear.py shared-cargo-clear-01-MODE 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/clear-shared-cargo-cache.py MODE --manifest-sha256 7c72184a8addeae5266625f718739c82968d27f54a5387ae9dbd9d3dbab4122d --review-sha256 2eafe95497bf1308b6262df726f46a667eba77b3d112f80a783758dcb6f47a2e
```

Pip pre-flight pins include this plan, the final reviewed helper, ordinary
driver, inventory and classification review. Before and after each run read
#59 and answer any REQUEST. No execute follows a failing control/dry run.
Fresh #41 installation and #43 working-set admission are recalculated after
cleanup against the separate 81,041,356,288-byte target. The next local Cargo
compile is cold: its reservation must come from measured cold-build growth,
not the former warm 4 GiB allowance (observed partial growth exceeded 10.1 GB).
All result/run data goes to the wiki, not repository documentation.

```

## clear-shared-cargo-cache.py

SHA256 `c7f030d63d0508b1fc1471d7e1784ec67b950fd6b0c05d1f1eec5d1211150356`.

```python
"""C-049: quarantine classified Cargo output; preserve unclassified entries."""
import argparse
from contextlib import ExitStack
import datetime
import fcntl
import hashlib
import importlib.util
import json
import os
from pathlib import Path
import shutil
import signal
import stat
import subprocess
import tempfile

DATA = Path('/run/media/kmosoti/data/FabricO11y')
OUT = DATA / 'results/service-opening-candidate'
META = DATA / 'results/candidate-build-fresh-8fb6f413179b-01'
CACHE = DATA / 'cargo'
LABEL = 'shared-cargo-clear-01'
RENAMED = DATA / ('cargo.clearing-' + LABEL)
PREFIX = OUT / 'fenn-shared-cargo-cache-preinventory-01'
MANIFEST_SHA = '7c72184a8addeae5266625f718739c82968d27f54a5387ae9dbd9d3dbab4122d'
REVIEW_SHA = '2eafe95497bf1308b6262df726f46a667eba77b3d112f80a783758dcb6f47a2e'
REMOVE = {'.rustc_info.json', 'CACHEDIR.TAG', 'debug', 'release',
          'wasm32-unknown-unknown', 'x86_64-unknown-linux-gnu'}
KEEP = {'kani', 'wasm-bindgen', 'tmp'}
KEYS = ('st_dev', 'st_ino', 'st_mode', 'st_uid', 'st_gid', 'st_size',
        'st_mtime_ns', 'st_ctime_ns', 'st_nlink')
guard_path = META / 'cleanup-fresh-console-targets.py'
if hashlib.sha256(guard_path.read_bytes()).hexdigest() != '7fbdf2db556bc4cd7179983914f4ff52bece9074a4f31442768657ab10c7c383':
    raise ValueError('CACHE-GUARD-BINDING')
spec = importlib.util.spec_from_file_location('cache_guard', guard_path)
guard = importlib.util.module_from_spec(spec)
spec.loader.exec_module(guard)


def need(condition, reason):
    if not condition:
        raise ValueError(reason)


def sha(path):
    with Path(path).open('rb') as stream:
        return hashlib.file_digest(stream, 'sha256').hexdigest()


def bound_json(path, expected):
    guard.canonical(path)
    with os.fdopen(os.open(path, os.O_RDONLY | os.O_NOFOLLOW), 'rb') as stream:
        before = os.fstat(stream.fileno())
        need(stat.S_ISREG(before.st_mode) and before.st_uid == os.getuid()
             and before.st_nlink == 1, 'CACHE-RECORD-IDENTITY')
        raw = stream.read()
        need(hashlib.sha256(raw).hexdigest() == expected
             and guard.identity(os.fstat(stream.fileno())) == guard.identity(before), 'CACHE-RECORD-BINDING')
    return json.loads(raw)


def snapshot(root):
    guard.canonical(root)
    guard.reject_mounts(root)
    rows = {}
    def visit(path):
        value = path.lstat()
        need(value.st_uid == os.getuid() and value.st_dev == root.stat().st_dev
             and (stat.S_ISREG(value.st_mode) or stat.S_ISDIR(value.st_mode)), 'CACHE-TYPE-OWNER-DEVICE')
        rows[path.relative_to(root).as_posix()] = {key: getattr(value, key) for key in KEYS}
        if stat.S_ISDIR(value.st_mode):
            for child in sorted(path.iterdir()):
                visit(child)
    visit(root)
    return rows


def unchanged(root, rows, remaining=None, renamed=False, removed=()):
    actual = snapshot(root)
    expected = {name: row for name, row in rows.items()
                if name == '.' or remaining is None or name.split('/')[0] in remaining}
    need(set(actual) == set(expected), 'CACHE-ENTRY-SET-CHANGED')
    affected = {}
    for rel, row in rows.items():
        if rel.split('/')[0] in removed and stat.S_ISREG(row['st_mode']):
            inode = (row['st_dev'], row['st_ino'])
            affected[inode] = affected.get(inode, 0) + 1
    for name, row in expected.items():
        keys = KEYS
        if renamed and name == '.':
            keys = tuple(key for key in KEYS if key != 'st_ctime_ns')
            if removed:
                keys = tuple(key for key in keys if key not in ('st_size', 'st_mtime_ns', 'st_nlink'))
                deleted_dirs = sum(stat.S_ISDIR(rows[top]['st_mode']) for top in removed)
                need(actual[name]['st_nlink'] == row['st_nlink'] - deleted_dirs, 'CACHE-ROOT-LINK-CHANGED')
        elif removed and stat.S_ISREG(row['st_mode']):
            deleted_aliases = affected.get((row['st_dev'], row['st_ino']), 0)
            # Only recorded own unlink of this exact inode may change its links/ctime.
            if deleted_aliases:
                need(actual[name]['st_nlink'] == row['st_nlink'] - deleted_aliases, 'CACHE-HARDLINK-COUNT-CHANGED')
                keys = tuple(key for key in KEYS if key not in ('st_ctime_ns', 'st_nlink'))
        need(all(actual[name][key] == row[key] for key in keys), 'CACHE-IDENTITY-CHANGED')
    return actual


def protected_hashes(root, keep=KEEP):
    return {str(path.relative_to(root)): sha(path)
            for name in sorted(keep) for path in (root / name).rglob('*') if path.is_file()}


def locks(root, names, stack):
    records = []
    for name in names:
        path = root / name
        guard.canonical(path)
        fd = os.open(path, os.O_RDONLY | os.O_NOFOLLOW)
        stack.callback(os.close, fd)
        before = os.fstat(fd)
        need(stat.S_ISREG(before.st_mode) and before.st_uid == os.getuid()
             and before.st_nlink == 1, 'CACHE-LOCK-IDENTITY')
        fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
        need(guard.identity(path.lstat()) == guard.identity(before), 'CACHE-LOCK-CHANGED')
        records.append({'path': str(path), 'identity': guard.identity(before), 'read_only_exclusive': True})
    return records


def journal(path, record):
    fd, temporary = tempfile.mkstemp(dir=path.parent, prefix=path.name + '.pending-')
    try:
        with os.fdopen(fd, 'w') as stream:
            stream.write(json.dumps(record, indent=2) + '\n')
            stream.flush()
            os.fsync(stream.fileno())
        os.replace(temporary, path)
        parent = os.open(path.parent, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW)
        try:
            os.fsync(parent)
        finally:
            os.close(parent)
    finally:
        if os.path.exists(temporary):
            os.unlink(temporary)


def apply(root, destination, rows, remove, keep, record, save, idle):
    need(root != destination and root.parent == destination.parent and not destination.exists(), 'CACHE-QUARANTINE-PATH')
    need(remove.isdisjoint(keep) and remove | keep == {name for name in rows if '/' not in name and name != '.'}, 'CACHE-CLASSIFICATION')
    unchanged(root, rows)
    protected = protected_hashes(root, keep)
    parent_fd = os.open(root.parent, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW)
    root_fd = os.open(root, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW)
    try:
        idle()
        frozen_root = rows['.']
        need(not destination.exists()
             and all(getattr(os.fstat(root_fd), key) == frozen_root[key] for key in KEYS)
             and all(getattr(root.lstat(), key) == frozen_root[key] for key in KEYS), 'CACHE-ROOT-CHANGED')
        record.update(state='quarantine_pending', original=str(root), quarantine=str(destination))
        save(record)
        os.rename(root.name, destination.name, src_dir_fd=parent_fd, dst_dir_fd=parent_fd)
        need(os.fstat(root_fd).st_ino == destination.lstat().st_ino and not root.exists(), 'CACHE-RENAME-BINDING')
        record['state'] = 'quarantined'
        save(record)
        remaining = remove | keep
        for name in sorted(remove):
            idle()
            need(not root.exists() and destination.lstat().st_ino == os.fstat(root_fd).st_ino, 'CACHE-NAMESPACE-CHANGED')
            unchanged(destination, rows, remaining, renamed=True, removed=record['removed_entries'])
            guard.reject_mounts(destination)
            record['pending_entry'] = name
            save(record)
            item = os.stat(name, dir_fd=root_fd, follow_symlinks=False)
            if stat.S_ISDIR(item.st_mode):
                need(shutil.rmtree.avoids_symlink_attacks, 'CACHE-SAFE-RMTREE-UNAVAILABLE')
                shutil.rmtree(name, dir_fd=root_fd)
            else:
                need(stat.S_ISREG(item.st_mode), 'CACHE-TOP-TYPE')
                os.unlink(name, dir_fd=root_fd)
            need(not (destination / name).exists(), 'CACHE-ENTRY-REMOVAL-INCOMPLETE')
            record['removed_entries'].append(name)
            record['removed_regular_path_bytes'] += sum(row['st_size'] for rel, row in rows.items()
                if rel.split('/')[0] == name and stat.S_ISREG(row['st_mode']))
            remaining.remove(name)
            record['pending_entry'] = None
            save(record)
        unchanged(destination, rows, keep, renamed=True, removed=record['removed_entries'])
        need(protected_hashes(destination, keep) == protected, 'CACHE-PROTECTED-CONTENT-CHANGED')
        record.update(state='completed', exit=0, preserved_entries=sorted(keep), protected_sha256=protected,
                      quarantine_retained=True, original_cache_absent=not root.exists())
        save(record)
    finally:
        os.close(root_fd)
        os.close(parent_fd)


def controls():
    value = tempfile.mkdtemp(dir=os.environ['FABRIC_SCRATCH_ROOT'], prefix='cache-clear-control-')
    succeeded = False
    try:
        base = Path(value); root = base / 'cargo'; root.mkdir(); (root / 'debug').mkdir()
        (root / 'debug/lib.rlib').write_bytes(b'literal compiler output')
        (root / 'tmp').mkdir(); (root / 'tmp/cx.json').write_bytes(b'literal protected failure')
        rows = snapshot(root); tests = []
        (root / 'extra').write_bytes(b'unexpected')
        try:
            unchanged(root, rows)
        except ValueError as error:
            need(str(error) == 'CACHE-ENTRY-SET-CHANGED', 'CACHE-CONTROL-WRONG-REFUSAL'); tests.append('added-entry')
        else:
            raise ValueError('CACHE-CONTROL-ACCEPTED-DRIFT')
        (root / 'extra').unlink(); rows = snapshot(root)
        (root / 'debug/link').symlink_to(base)
        try:
            snapshot(root)
        except ValueError as error:
            need(str(error) == 'CACHE-TYPE-OWNER-DEVICE', 'CACHE-CONTROL-WRONG-REFUSAL'); tests.append('symlink')
        else:
            raise ValueError('CACHE-CONTROL-ACCEPTED-LINK')
        (root / 'debug/link').unlink(); rows = snapshot(root)
        mount = '1 0 0:1 / ' + str(root / 'debug') + ' rw - ext4 none rw\n'
        try:
            guard.reject_mounts(root, mount)
        except ValueError:
            tests.append('same-device-bind-mount')
        else:
            raise ValueError('CACHE-CONTROL-ACCEPTED-MOUNT')
        lock = root / 'debug/.cargo-lock'; lock.touch()
        with lock.open('rb') as held:
            fcntl.flock(held.fileno(), fcntl.LOCK_EX | fcntl.LOCK_NB)
            with ExitStack() as stack:
                try:
                    locks(root, ['debug/.cargo-lock'], stack)
                except BlockingIOError:
                    tests.append('busy-read-only-lock')
                else:
                    raise ValueError('CACHE-CONTROL-ACCEPTED-BUSY-LOCK')
        rows = snapshot(root)
        def replace_root():
            root.rename(base / 'original')
            root.mkdir()
        record = dict(removed_entries=[], removed_regular_path_bytes=0)
        try:
            apply(root, base / 'clearing', rows, {'debug'}, {'tmp'}, record, lambda unused: None, replace_root)
        except ValueError as error:
            need(str(error) == 'CACHE-ROOT-CHANGED' and not (base / 'clearing').exists()
                 and (base / 'original/tmp/cx.json').read_bytes() == b'literal protected failure', 'CACHE-CONTROL-ROOT-REFUSAL')
            tests.append('root-replacement-before-rename')
        else:
            raise ValueError('CACHE-CONTROL-RENAMED-REPLACEMENT')
        root.rmdir(); (base / 'original').rename(root)
        (root / 'release').mkdir(); (root / 'release/item').write_bytes(b'second output')
        os.link(root / 'debug/lib.rlib', root / 'release/alias.rlib')
        os.link(root / 'debug/lib.rlib', root / 'tmp/protected-alias.rlib')
        rows = snapshot(root)
        receipt = base / 'interrupted.json'
        calls = 0
        def stop_after_first():
            nonlocal calls
            calls += 1
            if calls == 3:
                raise KeyboardInterrupt('literal interruption after first entry')
        record = dict(removed_entries=[], removed_regular_path_bytes=0)
        try:
            apply(root, base / 'interrupted', rows, {'debug', 'release'}, {'tmp'}, record,
                  lambda current: journal(receipt, current), stop_after_first)
        except KeyboardInterrupt:
            preserved = json.loads(receipt.read_text())
            need(preserved['removed_entries'] == ['debug'] and not root.exists()
                 and (base / 'interrupted/release/item').exists()
                 and (base / 'interrupted/tmp/protected-alias.rlib').read_bytes() == b'literal compiler output'
                 and (base / 'interrupted/tmp/cx.json').read_bytes() == b'literal protected failure', 'CACHE-CONTROL-INTERRUPTION')
            unchanged(base / 'interrupted', rows, {'release', 'tmp'}, renamed=True, removed=['debug'])
            tests.append('partial-interruption-with-durable-journal-and-hardlink')
        else:
            raise ValueError('CACHE-CONTROL-MISSED-INTERRUPTION')
        original_replace = os.replace
        def failed_replace(*unused, **ignored):
            raise OSError('literal receipt publication failure')
        try:
            os.replace = failed_replace
            try:
                journal(receipt, {'state': 'must_not_replace_previous_pending_record'})
            except OSError:
                need(json.loads(receipt.read_text()) == preserved
                     and not list(base.glob(receipt.name + '.pending-*')), 'CACHE-CONTROL-LOST-JOURNAL')
                tests.append('failed-journal-update-preserves-previous-record')
            else:
                raise ValueError('CACHE-CONTROL-MISSED-JOURNAL-FAILURE')
        finally:
            os.replace = original_replace
        (base / 'interrupted').rename(root)
        rows = snapshot(root)
        record = dict(removed_entries=[], removed_regular_path_bytes=0)
        apply(root, base / 'clearing', rows, {'release'}, {'tmp'}, record, lambda unused: None, lambda: None)
        need(record['state'] == 'completed' and (base / 'clearing/tmp/cx.json').read_bytes() == b'literal protected failure'
             and (base / 'clearing/tmp/protected-alias.rlib').read_bytes() == b'literal compiler output'
             and not (base / 'clearing/release').exists(), 'CACHE-CONTROL-PRESERVATION')
        tests.append('quarantine-preserves-unclassified')
        succeeded = True
        return tests
    finally:
        if succeeded:
            shutil.rmtree(value)


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('mode', choices=('control', 'dry', 'execute'))
    parser.add_argument('--manifest-sha256', required=True)
    parser.add_argument('--review-sha256', required=True)
    args = parser.parse_args()
    def interrupted(signum, frame):
        raise KeyboardInterrupt('SIGTERM during cache recovery')
    signal.signal(signal.SIGTERM, interrupted)
    need(args.manifest_sha256 == MANIFEST_SHA and args.review_sha256 == REVIEW_SHA, 'CACHE-PLAN-BINDING')
    group = guard.require_limits(); guard.require_storage(DATA); guard.idle(group)
    result = OUT / (LABEL + '-' + args.mode + '-inner.json')
    need(not result.exists(), 'CACHE-UNIQUE-RECEIPT')
    report = dict(mode=args.mode, state='not_run', exit=2, removed_entries=[], removed_regular_path_bytes=0,
                  manifest_sha256=MANIFEST_SHA, review_sha256=REVIEW_SHA,
                  serial_quiescence_assumption='No coordinated writer runs; advisory locks do not exclude uncoordinated namespace recreation.')
    def space():
        value = os.statvfs(DATA)
        return dict(available_bytes=value.f_bavail * value.f_frsize, free_bytes=value.f_bfree * value.f_frsize)
    report['space_before'] = space()
    try:
        if args.mode == 'control':
            report.update(state='synthetic_controls_completed', exit=0, controls=controls())
        else:
            manifest = bound_json(PREFIX.with_suffix('.manifest.json'), MANIFEST_SHA)
            review = bound_json(PREFIX.with_suffix('.classification-review.json'), REVIEW_SHA)
            rows = {str(Path(row['path']).relative_to(CACHE)): {key: row[key] for key in KEYS} for row in manifest['rows']}
            need(len(rows) == len(manifest['rows']) == 106119 and not review['unresolved_name_flags'], 'CACHE-INVENTORY-SCOPE')
            names = review['profile_cargo_lock_paths'] + review['other_cargo_lock_paths']
            names = [str(Path(name).relative_to(CACHE)) for name in names]
            with ExitStack() as stack:
                report['locks'] = locks(CACHE, names, stack)
                unchanged(CACHE, rows)
                need({name for name in rows if '/' not in name and name != '.'} == REMOVE | KEEP, 'CACHE-TOP-SCOPE')
                report['protected_sha256'] = protected_hashes(CACHE)
                if args.mode == 'dry':
                    report.update(state='dry_run', exit=0, remove_entries=sorted(REMOVE), preserved_entries=sorted(KEEP))
                else:
                    apply(CACHE, RENAMED, rows, REMOVE, KEEP, report, lambda record: journal(result, record), lambda: guard.idle(group))
    except BaseException as error:
        report.update(state='interrupted' if isinstance(error, (KeyboardInterrupt, SystemExit)) else 'failed',
                      exit=2, error=type(error).__name__ + ': ' + str(error))
    report['space_after'] = space()
    report['available_delta_bytes'] = report['space_after']['available_bytes'] - report['space_before']['available_bytes']
    report['free_delta_bytes'] = report['space_after']['free_bytes'] - report['space_before']['free_bytes']
    journal(result, report)
    print(json.dumps(report, indent=2))
    return report['exit']


if __name__ == '__main__':
    raise SystemExit(main())

```

## run-step-shared-cargo-clear.py

SHA256 `0d6faab19757e30cc03961a9b8d1ee4653ebc7863ace04ce05c12965b3a00057`.

```python
import datetime, hashlib, json, os, re, signal, subprocess, sys, time
from pathlib import Path
ROOT = Path('/run/media/kmosoti/data/FabricO11y')
REPO = ROOT / 'scratch/service-reader-status'
OUT = ROOT / 'results/service-opening-candidate'
STORE = ROOT / 'scratch/service-opening-census'
FROZEN = '101d9dfb9099cd933db871130f7d72120d235575'
def require(value, reason):
    if not value:
        raise ValueError(reason)
label, reserve_text, *command = sys.argv[1:]
reserve = int(reserve_text)
delegated = command[:1] == ['--delegate']
if delegated: command = command[1:]
require(re.fullmatch(r'[a-z0-9-]{1,80}', label) and reserve > 0 and command, 'ordinary workload admission guard')
record_path = OUT / (label + '.json')
require(not record_path.exists(), 'unique run label required')
def census():
    # Rootless container files can belong to subordinate UIDs. Inspect all of
    # them in the same user namespace; never skip unreadable directories.
    require(not STORE.is_symlink(), 'ordinary workload admission guard')
    require((STORE / '.owned-census-store').read_text() == 'service-opening-census-v1\n', 'ordinary workload admission guard')
    args = ['podman', '--root', str(STORE/'graph'), '--runroot', str(STORE/'run'),
            '--tmpdir', str(STORE/'tmp'), '--storage-driver', 'vfs',
            'unshare', 'python3', '-B', str(OUT/'census.py')]
    env = dict(os.environ, TMPDIR=str(STORE/'tmp'), TMP=str(STORE/'tmp'), TEMP=str(STORE/'tmp'))
    result = subprocess.run(args, env=env, text=True, capture_output=True, timeout=25)
    if result.returncode:
        raise RuntimeError(f'strict namespace census failed ({result.returncode}): {result.stderr}')
    observed = json.loads(result.stdout)
    require(observed['uid'] == 0 and observed['gid'] == 0, 'ordinary workload admission guard')
    require(type(observed['data_bytes']) is int and observed['data_bytes'] >= 0, 'ordinary workload admission guard')
    return observed
def git(*args):
    return subprocess.check_output(['git', *args], cwd=REPO, text=True).strip()
require(git('rev-parse', 'HEAD') == FROZEN and not git('status', '--porcelain'), 'clean frozen source required')
require(not subprocess.check_output(['systemctl', '--user', 'list-units', 'fabric-work-*', '--state=running', '--plain', '--no-legend'], text=True).strip(), 'another project workload is active')
initial = census()
used = initial['data_bytes']
record = {'label': label, 'command': command, 'delegated': delegated, 'frozen': None, 'scope': 'C-049 classified shared Cargo cache recovery; no candidate acceptance evidence', 'harness_revision': FROZEN, 'source_status_before': git('status', '--porcelain'), 'storage_root': str(ROOT), 'admission_bytes': used, 'admission_observation': initial, 'reserved_bytes': reserve, 'observations': [], 'started_utc': datetime.datetime.now(datetime.timezone.utc).isoformat()}
if used + reserve > 95_000_000_000:
    record.update(state='not_run', reason='95 GB storage admission threshold')
    record_path.write_text(json.dumps(record, indent=2)+'\n')
    raise SystemExit('storage admission denied; project command not launched')
receipts = REPO / 'target/resource-containment/runs'
before = set(receipts.glob('*.json'))
env = dict(os.environ, FABRIC_STORAGE_ROOT=str(ROOT), CARGO_HOME=str(ROOT/'toolchain-cache/cargo'), RUSTUP_HOME=str(ROOT/'toolchain-cache/rustup'), CARGO_BUILD_JOBS='2')
env['PATH'] = str(ROOT/'tools/candidate-dpkg/bin') + ':' + env['PATH']
log_path = OUT / (label + '.log')
record.update(state='running', log=str(log_path))
record_path.write_text(json.dumps(record, indent=2)+'\n')
def find_unit():
    with log_path.open() as stream:
        prefix = stream.read(65536)
    match = re.search(r'Running as unit: (fabric-work-[0-9a-f]+)\.service', prefix)
    return match.group(1) if match else None
def stop_owned(process):
    unit = find_unit()
    if unit:
        stopped = subprocess.run(['systemctl', '--user', 'stop', unit],
                                 text=True, capture_output=True, timeout=25)
        record['stop'] = {'unit': unit, 'exit': stopped.returncode, 'stderr': stopped.stderr}
        if stopped.returncode:
            # Interrupt the launcher too; its finally block independently
            # confirms that this exact service has no surviving descendants.
            process.send_signal(signal.SIGINT)
    else:
        process.send_signal(signal.SIGINT)
        record['stop'] = {'unit': None, 'launcher_interrupted': True}
with log_path.open('wb') as log:
    launcher = ['python3', '-B', 'tools/resource_group.py', *(['--delegate'] if delegated else []), '--', *command]
    process = subprocess.Popen(launcher, cwd=REPO, env=env, stdout=log, stderr=subprocess.STDOUT)
    next_census = time.monotonic() + 30
    try:
        while process.poll() is None:
            time.sleep(1)
            if time.monotonic() >= next_census:
                observed = census()
                record['observations'].append({'unix':time.time(), **observed})
                record_path.write_text(json.dumps(record, indent=2)+'\n')
                if observed['data_bytes'] >= 95_000_000_000:
                    record['interruption'] = '95 GB threshold reached'
                    break
                next_census = time.monotonic() + 30
    except BaseException as error:
        record['interruption'] = f'{type(error).__name__}: {error}'
    finally:
        if record.get('interruption') and process.poll() is None:
            try:
                stop_owned(process)
            except BaseException as error:
                record['stop_error'] = f'{type(error).__name__}: {error}'
                process.send_signal(signal.SIGINT)
        status = process.wait()
record['launcher_exit'] = status
if record.get('interruption'): status = 2
with log_path.open('rb') as stream:
    log_digest = hashlib.file_digest(stream, 'sha256').hexdigest()
record.update(state='interrupted' if record.get('interruption') else 'completed', exit=status, source_status_after=git('status', '--porcelain'), finished_utc=datetime.datetime.now(datetime.timezone.utc).isoformat(), log_sha256=log_digest, resource_receipts=[])
archive = OUT/'resource-containment'; archive.mkdir(exist_ok=True)
for p in sorted(set(receipts.glob('*.json')) - before):
    value=json.loads(p.read_text())
    if value['command'] != command: continue
    q=archive/p.name; q.write_bytes(p.read_bytes())
    record['resource_receipts'].append({'path':str(q),'sha256':hashlib.sha256(q.read_bytes()).hexdigest(),'exit':value['exit'],'stop_confirmed':value['stop_confirmed'],'retained_failure_evidence':value['retained_failure_evidence']})
if not record['resource_receipts'] or any(not r['stop_confirmed'] or r['exit'] != status for r in record['resource_receipts']):
    record['receipt_error'] = 'missing or inconsistent outer resource receipt'
    status = 2
    record['exit'] = status
record_path.write_text(json.dumps(record, indent=2)+'\n')
print(json.dumps(record, indent=2))
if status: print(log_path.read_text()[-8000:])
raise SystemExit(status)

```

## fenn-shared-cargo-cache-preinventory-01.md

SHA256 `349b31b5fe422fb07931cd9c3f1eedf3c9a8448e6f459f95655e994f93757913`.

```markdown
# Shared Cargo cache read-only pre-inventory

Observed 2026-10-13, solely for owner C-049's prospective recovery plan. No deletion authority or qualification result is established. Constructor source remains frozen at `98ef2c333b1cda592512e4fe281232cdda20cd6c`.

All plain `find -P` walks and the two explicitly authorized private stdlib-only metadata aggregations used `nice -n 19 ionice -c 3`. The Cargo walk captured every entry's device/inode/type/mode/UID/GID/nlink/size/allocated blocks/mtime/ctime/path/link target. Every captured Cargo identity was then rechecked with `lstat`; no drift or unreadability was found. The complete DATA alias walk used the existing subordinate-UID-capable Podman census namespace (`--root scratch/service-opening-census/graph --runroot .../run --tmpdir .../tmp --storage-driver vfs unshare`); the owner checkout alias walk covered `/home/kmosoti/Projects/moiric/FabricO11y`. All three walks and both parsers exited 0 with empty retained stderr. Raw NUL framing and exit files are retained beside this note. No project imports, tests, builds, compiler commands or deletion ran.

## Every top-level entry

Recursive logical bytes below are sums of actual regular-file `lstat.st_size` per pathname, matching the strict DATA census's hardlink-counting convention. Directory metadata bytes do not enter that census. Exact top-level identities are in the full manifest; all nine top entries are UID/GID1000. Directory entries each have own `lstat.st_size=4096`, mode0755; the two root files are mode0644.

| Entry | Recursive regular pathname bytes | Disposition/classification |
|---|---:|---|
| `.rustc_info.json` | 1,307 | Cargo last-invocation marker; small-file hash recorded |
| `CACHEDIR.TAG` | 177 | Actual Cargo signature/comment; small-file hash recorded |
| `debug` | 51,106,176,064 | Cargo profile, fingerprint/deps/build/examples/incremental outputs |
| `release` | 2,942,812,759 | Cargo profile outputs |
| `wasm32-unknown-unknown` | 1,509,938,818 | Cargo target-triple debug/release outputs |
| `x86_64-unknown-linux-gnu` | 1,861,767,658 | Cargo target-triple release outputs |
| `kani` | 15,487,513 | **Unclassified: preserve pending root disposition.** Actual Cargo markers/locks and fabric-core IR/type maps/proof `.out` artifacts exist; this review does not assume all are disposable compiler output. |
| `wasm-bindgen` | 4,300,712 | **Unclassified: preserve pending root disposition.** Two files: `release/fabric-ui_bg.wasm` 4,262,355 and `release/fabric-ui.js` 38,357. `tools/ui/build.py:39–50` calls pinned Trunk, but no source-bound constructor receipt for these exact intermediate bytes was established. |
| `tmp` | 780 | **Unexpected records: preserve.** Three literal `CX-T` fixture JSONs, not an empty temporary directory. |

The three unexpected records are `cx-an_exhausted_strand_accepts_no_successor-c355a2c.json` (263bytes, SHA256 `6a98391e3a3e0bad57e56ec5ec3241c98313285f24e6671de7dc53997accdbce`), `cx-an_exhausted_strand_accepts_no_successor-0000000deadbeef.json` (271bytes, `1703b451b61e12f5bc5fa6131008d271ae64d32502c4611f7eaa1fc310a146e7`) and `cx-no_such_regression_test-c355a2c.json` (246bytes, `5c1e847530cb81f3e4dac602593a11a79529de61bfa138b023207fa7f92060b5`). Their JSON explicitly says `origin: fixture`; preserve them rather than deleting them on that inference.

The initial conservative filename heuristic additionally flagged 189 spool-named paths. The separate classification review resolves all189 through actual Cargo fingerprint JSON keys, unit fingerprint/diagnostic layout, incremental session containers, or `spool_dump.d`'s exact `examples/spool_dump.rs` source and executable ELF headers. This does not remove or change the original flags/manifest. It found138 fingerprint files,12 build-unit fingerprint/diagnostic files,35 incremental directories and4 example binary/dep-info paths. No package/image/key/special/symlink entry was found in the full Cargo inventory. Cargo build-output recognition is classification, not source-to-binary attestation or permission to delete failure evidence.

## Hardlinks, symlinks and mounts

106,119 Cargo entries were measured. There are14,781 multi-link regular inode groups. For every such group, actual `st_nlink` equals the number of its inventoried Cargo pathnames. Therefore all recorded links are internal; the complete DATA namespace and named owner checkout alias join also found zero outside regular aliases and zero unresolved aliases. All groups and every inside pathname are retained in `.hardlinks.json`.

No Cargo symlinks, special entries or mountpoints at/below Cargo were found. The host `/proc/self/mountinfo` was parsed with escaped path decoding. The complete DATA and named owner-checkout symlink walks found **zero outside symlinks resolving into Cargo**. This includes the actual current scratch/frozen/package/plan roots used by pending #41–#46, all under DATA, and the named owner checkout. It is not a claim about every path elsewhere on the host filesystem. No target of a symlink was traversed during inventory; resolving recorded outside links was read-only.

Seven profiles contain `.cargo-lock`: `debug`, `release`, `wasm32-unknown-unknown/{debug,release}`, `x86_64-unknown-linux-gnu/release`, `kani/debug`, and `kani/x86_64-unknown-linux-gnu/debug`. Exact paths and13 additional `.cargo-build-lock`/`.cargo-artifact-lock` files are in the review JSON. This inspection did not acquire locks or establish deletion-time quiescence; root must do both under the admitted plan.

## Logical and physical observations

- Regular pathname/logical census bytes: **57,440,485,788**. This is the gross whole-tree logical removal figure, before preserving unexpected/unclassified contents or adding new evidence.
- Distinct regular inode logical bytes: **52,837,696,069**.
- Nominal allocated regular-file blocks, for inodes whose every link is inside Cargo: **52,965,675,008bytes**. Additional directory allocated blocks: **52,723,712bytes**. Outside-link-retained allocated blocks:0.
- Actual read-only `statvfs(DATA)` observation at parser end: available401,435,762,688bytes, free406,452,367,360bytes, fragment4096bytes. These are filesystem-wide physical capacities, not the owner's95e9 logical admission census.

Allocated block totals are nominal, not a promised free-space gain. Root's admitted cleanup must record actual post-removal census and statvfs. The capture and aggregation are not an atomic snapshot; fresh identity validation, all Cargo locks and serial quiescence remain prerequisites. This inspection added122,815,383bytes of private raw/structured metadata before this note; future census must count it. Large cache payloads were not hashed.

## Frozen review artifacts

All files share the `NEW/fenn-shared-cargo-cache-preinventory-01` prefix, NEW=`DATA/results/service-opening-candidate`:

- `.manifest.json`: complete every-entry metadata, SHA256 `7c72184a8addeae5266625f718739c82968d27f54a5387ae9dbd9d3dbab4122d`.
- `.summary.json`: totals, original conservative flags, source walk hashes and small marker/record hashes, `6cf101a962b01e30db6d8a57d3ad670a77e396caf4b71546361047ca6622df49`.
- `.hardlinks.json`: all14,781 groups, `81c20d984c3d56610278a07e6ebb7520971926863222827d767848e9d9635f86`.
- `.classification-review.json`: explicit resolution of189 name flags, preserved unclassified rows and every profile lock, `2eafe95497bf1308b6262df726f46a667eba77b3d112f80a783758dcb6f47a2e`.
- `.py`: private stdlib-only aggregation source, `f570939a6a10cca6cd6058dc3a9db4ac851cbce140d519a77baec1aaec40c356`; `.review.py`: `581bf18bef74632a5204476083cdf9cedd9abc0a36a3b58051d9ddea7cb48ee2`.

Root owns classification disposition, immutable plan/pre-flight, preservation, locks/quiescence, atomic rename/removal and fresh #41/#43 capacity decisions. No mutation of Cargo or any project source was performed.

```

## fenn-shared-cargo-cache-preinventory-01.summary.json

SHA256 `6cf101a962b01e30db6d8a57d3ad670a77e396caf4b71546361047ca6622df49`.

```json
{
  "cargo_mount_records": [],
  "cargo_paths": 106119,
  "cargo_root": "/run/media/kmosoti/data/FabricO11y/cargo",
  "cargo_symlinks": [],
  "data_root": "/run/media/kmosoti/data/FabricO11y",
  "directory_allocated_bytes": 52723712,
  "distinct_regular_inode_bytes": 52837696069,
  "errors": [],
  "finished_unix_ns": 1791858038234646494,
  "hardlink_inode_count": 14781,
  "limitations": [
    "Not an atomic snapshot; deletion requires fresh guard and quiescence.",
    "Namespace UID/GID mappings differ between raw scans; device/inode joins are unaffected.",
    "Outside hardlink search covers all DATA plus the named owner checkout, not all filesystem paths.",
    "Allocated stat blocks are nominal; actual reclaimed space requires post-delete statvfs.",
    "Outside symlinks are all reported; live pending/frozen usage needs separate source/receipt review.",
    "Kani, wasm-bindgen and tmp stay unclassified pending source/evidence review.",
    "Large cache files were not hashed. No project imports or workloads ran."
  ],
  "logical_census_gain_bytes": 57440485788,
  "nominal_regular_allocated_gain_bytes_all_links_inside": 52965675008,
  "outside_linked_inode_count": 0,
  "outside_symlinks_into_cargo": [],
  "purpose": "read-only pre-inventory; no deletion authority",
  "regular_allocated_bytes_retained_by_outside_links": 0,
  "regular_path_bytes": 57440485788,
  "scans": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/fenn-shared-cargo-cache-preinventory-01.cargo.find.nul",
      "rows": 106119,
      "sha256": "6a061f6ae28c40c7662e971d0f0ffc44731e4279df092a26e0832240781b0b72"
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/fenn-shared-cargo-cache-preinventory-01.data-aliases.find.nul",
      "rows": 143597,
      "sha256": "890e4967541a3d163052b3c8928a21de5eb8328700c74b38459310ee2f5dba0b"
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/fenn-shared-cargo-cache-preinventory-01.owner-aliases.find.nul",
      "rows": 20489,
      "sha256": "6fa3400350f806569b3b531925e92fd5689b17a1be26aa38dfad3c86e48240ce"
    }
  ],
  "small_marker_record_hashes": [
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-artifact-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 177,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/CACHEDIR.TAG",
      "sha256": "6d9d1d216e0f83abc5e5662ca62c92b4f23009466b54fa27321a69acdb778bb2"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-artifact-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 177,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/CACHEDIR.TAG",
      "sha256": "6d9d1d216e0f83abc5e5662ca62c92b4f23009466b54fa27321a69acdb778bb2"
    },
    {
      "bytes": 3260,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/.rustc_info.json",
      "sha256": "5fc31c1147bf4c220e486efb442fc4401cb1fcb956a8412b4c9eda213c6e1a66"
    },
    {
      "bytes": 177,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/CACHEDIR.TAG",
      "sha256": "6d9d1d216e0f83abc5e5662ca62c92b4f23009466b54fa27321a69acdb778bb2"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/release/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/release/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/release/.cargo-artifact-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/debug/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/debug/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 177,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/CACHEDIR.TAG",
      "sha256": "6d9d1d216e0f83abc5e5662ca62c92b4f23009466b54fa27321a69acdb778bb2"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/release/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/release/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/release/.cargo-artifact-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-76e31556ea3a8a9f/example-spool_dump",
      "sha256": "db00fd85d34501c8d43b11260ab0e73a013f669e47fb12f0279f038da01af83d"
    },
    {
      "bytes": 144,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-76e31556ea3a8a9f/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1334,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-76e31556ea3a8a9f/example-spool_dump.json",
      "sha256": "980ae42659b5c39406d85e052ab15ff387ad1ee7106d00ab1a12680ced1881cd"
    },
    {
      "bytes": 143,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5091ffd68562b7ae/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5091ffd68562b7ae/test-integration-test-spool_enospc",
      "sha256": "f45b39d74fa9fa93d490e048062f14d117f015b53c3cd50373a0fccc9001ebf5"
    },
    {
      "bytes": 1345,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5091ffd68562b7ae/test-integration-test-spool_enospc.json",
      "sha256": "d328860082777e8f01f6010d17110d98fa941919a645f080e5706dbb62cd8b06"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cd87ee83f7e4c2f4/test-integration-test-spool",
      "sha256": "45ed133e9fdf36d790afc188c476bf5e5ecb394abe2a05b60289978d8fb5f481"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cd87ee83f7e4c2f4/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1343,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cd87ee83f7e4c2f4/test-integration-test-spool.json",
      "sha256": "e48b2ef9228f69b02001132c63a92d77caa79075968df6fc043bd7b0531cfded"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cf14c301df601fe2/example-spool_dump",
      "sha256": "22f34fc6a85ee8c7239c0d9f266197fe2530234c1a1be445cd9444f818488d8d"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cf14c301df601fe2/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1271,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cf14c301df601fe2/example-spool_dump.json",
      "sha256": "4919d4812041b610d5a1ee239ead35034dd2dfbeb11d85e0bb46c2b90cdc26c1"
    },
    {
      "bytes": 143,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-bda21b1d09951838/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-bda21b1d09951838/test-integration-test-spool_enospc",
      "sha256": "cf5367164fe6543258fc7e41eb04e34a62fe1b05556ed4d00913cde4fb642bc2"
    },
    {
      "bytes": 1348,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-bda21b1d09951838/test-integration-test-spool_enospc.json",
      "sha256": "c931e8d57c4ccc05c4db974b2c4b57b664ba1f9cd4ccb21012195fadde5c3e7a"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-ad7df22f9d6f5c2a/test-integration-test-spool",
      "sha256": "c2b219463fcf2ffba79dc19ae252805640f98baec66dff80458081ed10ffff61"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-ad7df22f9d6f5c2a/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1101,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-ad7df22f9d6f5c2a/test-integration-test-spool.json",
      "sha256": "802686adfdc71af9550266358a7e87f9077220e74ed80b4b4fb5de9b6532d166"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4b4ceaf1b655030b/example-spool_dump",
      "sha256": "3ab28cfb38744d8d481c3e38196d7706eefdfd02a494f79976e5f9b6faed12c7"
    },
    {
      "bytes": 144,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4b4ceaf1b655030b/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1333,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4b4ceaf1b655030b/example-spool_dump.json",
      "sha256": "e0c59ceb9da2228c01ccca098773ae9b0ae118c22a63b3bf3fd62fb73c5c0760"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-448d3c2a6e9384eb/example-spool_dump",
      "sha256": "cd1e7e15754a09b980be279eba55e3ad9d7816b0beddb9b1b5b3b91ddf72104e"
    },
    {
      "bytes": 144,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-448d3c2a6e9384eb/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1269,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-448d3c2a6e9384eb/example-spool_dump.json",
      "sha256": "310fe92a39be05b0b0959568a4a0a867b789bca1b057c340b594476bac9e2ad8"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1488d69b2e00421c/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1488d69b2e00421c/test-integration-test-spool_enospc",
      "sha256": "ab5f8dc00dfcc1bdc6bc399dbcb5378b7252e6bd9bc49540b0951bc4c8f8255c"
    },
    {
      "bytes": 1283,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1488d69b2e00421c/test-integration-test-spool_enospc.json",
      "sha256": "cfa0afb8c1680e5f9f0af669c750deff5147b83b05d69d624d30e9e0110aa312"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-c6dcb9c7ab9913d6/test-integration-test-spool",
      "sha256": "eb66149afa0c55cd4c4f6f77f2847aed80805ac043ee919de97b76ec455f29a7"
    },
    {
      "bytes": 136,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-c6dcb9c7ab9913d6/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1340,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-c6dcb9c7ab9913d6/test-integration-test-spool.json",
      "sha256": "1eca56766eea9d388eaa5a92d275c87c6b857bea9b6bd98d5ad4c0641bd743b0"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a6a7524195fd620a/example-spool_dump",
      "sha256": "266c5f348905f2bf88b4808884ea820b514f017c6d6510f63e81f0a63bf569ea"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a6a7524195fd620a/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1093,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a6a7524195fd620a/example-spool_dump.json",
      "sha256": "5990a181e1aff73bc6dc84c04e03c20dda3d9b4636748be672ab066d692bf156"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-044c5d5e31ed1b81/example-spool_dump",
      "sha256": "aded1498e3fb14db219b84119b3c1677f7f859a7ccaf2a40d5684577a7ffd500"
    },
    {
      "bytes": 144,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-044c5d5e31ed1b81/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1336,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-044c5d5e31ed1b81/example-spool_dump.json",
      "sha256": "127d4c3e1ebe4eb7ad237543e9efd1c6ec9dd8379cd370a9b8bd13cc2eb63d35"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a8e1189c1b5c4964/example-spool_dump",
      "sha256": "2ba6effc320da842560f7928e209edfc1867f5e8a12c68804b2cb510d3c3aee6"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a8e1189c1b5c4964/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1090,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a8e1189c1b5c4964/example-spool_dump.json",
      "sha256": "3e541d298c5e0ddf260f7ae915074db156f354890cf48bc876f66781c377b675"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1fe7499d4ec7dd6c/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1fe7499d4ec7dd6c/test-integration-test-spool_enospc",
      "sha256": "d0573078adccb13430225349bc99dd820bee38162a4e18b2d54985875307d0fa"
    },
    {
      "bytes": 1281,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1fe7499d4ec7dd6c/test-integration-test-spool_enospc.json",
      "sha256": "2395ac43835e39ccbdabd89eadd21ccab65b95866b2cba4fc1a05c626f0b0e1e"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e1201cc296efb24e/test-integration-test-spool",
      "sha256": "e1d207e19ba471444e0b4bc6df19998a4e219336bf40bb33f38c34ad7ed0f4fc"
    },
    {
      "bytes": 136,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e1201cc296efb24e/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1276,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e1201cc296efb24e/test-integration-test-spool.json",
      "sha256": "18091b0b8144df3a8f0d44c77cdf6c033a657d813008ddb6f7357c210f8d2a73"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4bd62fa8e59e709/test-integration-test-spool",
      "sha256": "8709261f01d67aa69ea474dfa362b534f08cb7321f27c23a7c9295102a15f71f"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4bd62fa8e59e709/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1343,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4bd62fa8e59e709/test-integration-test-spool.json",
      "sha256": "211edac83868af33948ec131b726fe8678381da15a30a55e2d8500f2eb90ec27"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-affe873ec5dcdc4e/test-integration-test-spool",
      "sha256": "7508c32ba1eac71e8a261fb190b4c4138d0bddb8383ad4b87fd163f702762aee"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-affe873ec5dcdc4e/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1343,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-affe873ec5dcdc4e/test-integration-test-spool.json",
      "sha256": "a9600401cbb8158e49905b3256449528b01fb5205997117cd834c11b8faff830"
    },
    {
      "bytes": 143,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1340c8ae3ac7480a/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1340c8ae3ac7480a/test-integration-test-spool_enospc",
      "sha256": "41e796d3aa178b1608b37b1dbc5be0462fb5ee859700fd86d8d2c1e7424a8e97"
    },
    {
      "bytes": 1103,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1340c8ae3ac7480a/test-integration-test-spool_enospc.json",
      "sha256": "bb9939f0b67f3a6152ae5e4a5f5b7a5dea2cb7945c80033bdf443fd4666f4587"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-61ef09f357d53e2e/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-61ef09f357d53e2e/test-integration-test-spool_enospc",
      "sha256": "469387a00531f7802daf9433d11688a5faf27d3798dcd8a37fbba2c4a2cb43f3"
    },
    {
      "bytes": 1283,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-61ef09f357d53e2e/test-integration-test-spool_enospc.json",
      "sha256": "335f7215d82d243970815b1eb1227ac5aa367d09281cda92e7bfdf029e566fd0"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f91b25b2d59662ed/example-spool_dump",
      "sha256": "353d840de244d41aed72baa661c86f2d3b327168bf7e669b472549060e4144b9"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f91b25b2d59662ed/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1335,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f91b25b2d59662ed/example-spool_dump.json",
      "sha256": "7259ed26a801869ace97e95db08dd6711496252784f24b2b198e7a86299466ca"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-06191627661b95b7/test-integration-test-spool",
      "sha256": "26347f5d10a6dabff9a974772e1f7fc13c40eb49c99d5de4dd455920009428b5"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-06191627661b95b7/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1097,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-06191627661b95b7/test-integration-test-spool.json",
      "sha256": "03314cd5e5db3b541314ceff4fb35284baaf9ffb22477c5fcfd19055c057fd2c"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-6f0bdc1bc66f4714/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-6f0bdc1bc66f4714/test-integration-test-spool_enospc",
      "sha256": "e8663c926dd3ca2933b57957966e9490d4b16d1926958ea404d96dd6166532cd"
    },
    {
      "bytes": 1348,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-6f0bdc1bc66f4714/test-integration-test-spool_enospc.json",
      "sha256": "7e87587dddfbbcfdfd9e45006c6c77f19b3c3f376a775cde71be45556bbef4ba"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5318f0ff0ad5691f/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5318f0ff0ad5691f/test-integration-test-spool_enospc",
      "sha256": "2b5ca85a3c5a7085f0cbea2c1fff8351c6592bd550ffbc95326a6ea9f7ed0855"
    },
    {
      "bytes": 1348,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5318f0ff0ad5691f/test-integration-test-spool_enospc.json",
      "sha256": "d85026eeef5fcb70536ed6a2e406399b7d4e519c837763fdd56e981cef4a68e4"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-93b8e11ea050acd4/test-integration-test-spool",
      "sha256": "4a950b3e078b5a091e84fb563871cad8bc1d3fe47409c37c2d71424c19c3df49"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-93b8e11ea050acd4/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1278,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-93b8e11ea050acd4/test-integration-test-spool.json",
      "sha256": "134bc058ce8f3f1067049f79ff41124211de2253bee44a305a1164bc3d03457c"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3b90b74e37c31069/test-integration-test-spool",
      "sha256": "b516a6775e139e526b98c48f212a97d08fc673df968c7227a107775d0b1ea256"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3b90b74e37c31069/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1276,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3b90b74e37c31069/test-integration-test-spool.json",
      "sha256": "ea741666b3450f95d7981b6a1cc680633b69247efd5aa151143de61513ec645e"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-095c62ff50900811/example-spool_dump",
      "sha256": "c6de26bcb49e6b545f65445a394d9f286fbc76d29eda158c95af9ea457c824a0"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-095c62ff50900811/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1335,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-095c62ff50900811/example-spool_dump.json",
      "sha256": "3782bb6ed597a9e0667f97e1c62709ac18d154ea29256fd9788a221a8a0e2ec8"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-22bc1adeca38ec76/test-integration-test-spool",
      "sha256": "f5c2aa96d3c8b33808f666256fb3cfc0f5f2941c5124f048f4ec34e37d937b73"
    },
    {
      "bytes": 136,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-22bc1adeca38ec76/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1098,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-22bc1adeca38ec76/test-integration-test-spool.json",
      "sha256": "2be350de41ede9084b39276d0f591d59051e2cab55710955dcb073d411f3064d"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-90de657606450a7e/test-integration-test-spool",
      "sha256": "22ceb0a235efe55803981e46f23a19e94c2e0dfb961339d5a18340bc741716e1"
    },
    {
      "bytes": 136,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-90de657606450a7e/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1343,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-90de657606450a7e/test-integration-test-spool.json",
      "sha256": "ee795433e8d9be03a720dbf2b87f7b3f484b0dfa0a7e74ee54afa05bc5dfbc41"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-465f951613e9fe43/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-465f951613e9fe43/test-integration-test-spool_enospc",
      "sha256": "0b7e60128424c79fee9f5a36a96ce0a789e3bab21bfbc50cf2d9ffc0456d1759"
    },
    {
      "bytes": 1102,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-465f951613e9fe43/test-integration-test-spool_enospc.json",
      "sha256": "2a58f4432301da09beea92bad65e72eb36aabb1cb015bf32a5cf766e4a90cc06"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a2e2f6e0f23711a0/test-integration-test-spool",
      "sha256": "d12b899297dee38ca57239adca0cdacd68fe964f420120b0e30cce32f6f30141"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a2e2f6e0f23711a0/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1278,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a2e2f6e0f23711a0/test-integration-test-spool.json",
      "sha256": "7a3e72a7dd96400bb5283b5b07bf06db1eda32b71b4f74e9832cc617f66c1d0a"
    },
    {
      "bytes": 143,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d71f88fa0037414e/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d71f88fa0037414e/test-integration-test-spool_enospc",
      "sha256": "6cf217310a9f42ec7b29fd056e516fcd402e69c69648c0d5dc60631146bf5b9e"
    },
    {
      "bytes": 1345,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d71f88fa0037414e/test-integration-test-spool_enospc.json",
      "sha256": "ea90027d1ddc8751b3cda8b831589ed8707f55e99f52dfea875631254c944e6e"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f9bd2e010c931756/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f9bd2e010c931756/test-integration-test-spool_enospc",
      "sha256": "5936e6f981e4c055d5a870846526e8b564bd2b3c4b701c937de520d39326d539"
    },
    {
      "bytes": 1106,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f9bd2e010c931756/test-integration-test-spool_enospc.json",
      "sha256": "037dd91e7d3e0282f28fd9e6d552c30e1f1ed87b3543dddcf73649673b3dd982"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4bebc2ec296844a2/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4bebc2ec296844a2/test-integration-test-spool_enospc",
      "sha256": "3b8f9f90bb18b4386a3bfa5b149e0b506a992aa856f70837e28005cb86e08111"
    },
    {
      "bytes": 1285,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4bebc2ec296844a2/test-integration-test-spool_enospc.json",
      "sha256": "1bc5bb703fb2c4808873a77d2ee7dc3502dfb3d5fc008832b6802c2486bcacde"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3c7e8be6232ab258/example-spool_dump",
      "sha256": "5b3b58f819054f1fda7d963160d3eec6ae75eed34b868b6fdbf4f88ead8f9458"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3c7e8be6232ab258/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1270,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3c7e8be6232ab258/example-spool_dump.json",
      "sha256": "0c71ad2a8ec5b3ed18bf98d9976a7937747aebb5c9108fae75c10ddb263f52e5"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-18cbd20a9cf0a6a5/example-spool_dump",
      "sha256": "ebf0216ed3b3431940a4061d6708b382edd5f2a1e90d24f0d33eed7a96c90f22"
    },
    {
      "bytes": 144,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-18cbd20a9cf0a6a5/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1333,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-18cbd20a9cf0a6a5/example-spool_dump.json",
      "sha256": "d1b29aa7ee09687d87d1f160009bd7f13c2f97ff1d6857e99d0ff5a16c7d8e8a"
    },
    {
      "bytes": 143,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-19836b2f1cac7849/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-19836b2f1cac7849/test-integration-test-spool_enospc",
      "sha256": "1c4dc01d0a248e810e8e666ccc9f1a916bd819513ecd1e93e17542cc74b1c530"
    },
    {
      "bytes": 1281,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-19836b2f1cac7849/test-integration-test-spool_enospc.json",
      "sha256": "45fd82179676eb8ddf8e7af4bd1c1f561faa4321365c5cb94896257c6d127094"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b39cb24630ac9bfe/example-spool_dump",
      "sha256": "e17eade0f1a2abd9634b26baf335963f732a11717c1f3964bbe217b6fa226f43"
    },
    {
      "bytes": 144,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b39cb24630ac9bfe/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1091,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b39cb24630ac9bfe/example-spool_dump.json",
      "sha256": "da9c97133ea65562a5560cd6eb283d7d2b7acd7b545e72ce596642c27e1e3166"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1b878c80f08b643e/example-spool_dump",
      "sha256": "a7671dd1941f3a3f283131be1771768695f4eb3ded53a2e2e37e2d10be494895"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1b878c80f08b643e/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1269,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1b878c80f08b643e/example-spool_dump.json",
      "sha256": "74b720aef6820435ac04e83ef0aaefcb4f485461f95df63778d416ff5132fb73"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5695582f8f509011/example-spool_dump",
      "sha256": "e0d0dd589d52956de8d71bdf90abb8a2ff225393fc494d086986bf1be181e2fb"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5695582f8f509011/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1336,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5695582f8f509011/example-spool_dump.json",
      "sha256": "0d4db970a92296c9ed82bf6e258d1375767c1cfc311e955a99dd3c2b54d78df1"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-38df699dc92b758e/test-integration-test-spool",
      "sha256": "a014dad33ecee1917604ac6711ee0502bb70a6fb353b1bd267aeace2fb95824f"
    },
    {
      "bytes": 136,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-38df699dc92b758e/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1340,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-38df699dc92b758e/test-integration-test-spool.json",
      "sha256": "d218641ad757f38c86a6f6c8f178b2722619b14f2b7ed19f89c8df54ab694939"
    },
    {
      "bytes": 143,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d1ccc543b762fbce/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d1ccc543b762fbce/test-integration-test-spool_enospc",
      "sha256": "2349fce7dc0bf0802a689b67d95f484a30dfc3bd200db852cf6d63b96dcbbc11"
    },
    {
      "bytes": 1347,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d1ccc543b762fbce/test-integration-test-spool_enospc.json",
      "sha256": "8680e4204cf0f1036c266d96f36edf91cc7adae7e8aa5e25751bd26b099ef502"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e50b3b2da9e1cb10/test-integration-test-spool",
      "sha256": "896a49b47f158b5961c08f209aca3c3dc096b795ab21bd17ac4afcd725778457"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e50b3b2da9e1cb10/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1280,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e50b3b2da9e1cb10/test-integration-test-spool.json",
      "sha256": "6f8c76b0a1f941315e9f6439d6ceb0bb4a0d48ddbe2a4af52250a74c11f9e9bd"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-093e94a88a7626ce/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-093e94a88a7626ce/test-integration-test-spool_enospc",
      "sha256": "223f85a42de5e89ce3c4cff57db121318a2d3ee08ad16f93375f43e4d3b1656a"
    },
    {
      "bytes": 1348,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-093e94a88a7626ce/test-integration-test-spool_enospc.json",
      "sha256": "910569fdaea6cb65364545d63d939ba7ee3dd94bdd6af8917be66f0e70f59110"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4d049a105c9546b/test-integration-test-spool",
      "sha256": "9bcf3cc049397d9fe48cbf2b2a5087e79a9ebfac48683b7d094eba9c972a2a4f"
    },
    {
      "bytes": 136,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4d049a105c9546b/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1342,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4d049a105c9546b/test-integration-test-spool.json",
      "sha256": "3332f5d64d29d4e81b84f32377240ed1ff7e251251f2c82cec575f18d427478d"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 2608,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/examples/spool_dump.d",
      "sha256": "e55c9f58e9536d8c59e5f0aa0386cede55da94a52a1908e99cec924d8d167346"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/example-spool_dump",
      "sha256": "28c714be4308097670571ed95a1fa5b1da9eaa84620d3d0c55c8716810cdd5a9"
    },
    {
      "bytes": 209,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/output-example-spool_dump",
      "sha256": "64b0ddfb36ccf4dafa265aced469700d1b0e78d05f75588cbeb589bf9a472853"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1104,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/example-spool_dump.json",
      "sha256": "520c730d3cdc6ea846a13adfaec5fc5c5954467ef1b6a8b03199a5a59014c52d"
    },
    {
      "bytes": 41,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 174,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/output-test-integration-test-spool_enospc",
      "sha256": "b251f9760f143a50edf0e5ae06877af0ae2a1fa2e0338ef08e290b22d9bac01a"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/test-integration-test-spool_enospc",
      "sha256": "3df7b5a3500ae3bff3d51ee2a90196f83b27cdf89ac451007be70ae929a5f208"
    },
    {
      "bytes": 1116,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/test-integration-test-spool_enospc.json",
      "sha256": "386ac84bed5e2e18305a3c5d793ec39b3270d4d5241aae1edd8d53ac596e263b"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/test-integration-test-spool",
      "sha256": "d2ac25e8f5ef50c5686c16a5be97044316106816e2f8159e483aee44ac8da120"
    },
    {
      "bytes": 34,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1111,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/test-integration-test-spool.json",
      "sha256": "ca3ef2a5c3ea754819ce98116482a531be29b960f9febfa0d90afd54449457b6"
    },
    {
      "bytes": 194,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/output-test-integration-test-spool",
      "sha256": "b338aad779d1da72f258a5072ad2ae84a3d2a5112a792320b15e5ffe0fa5a208"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.cargo-artifact-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 263,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp/cx-an_exhausted_strand_accepts_no_successor-c355a2c.json",
      "sha256": "6a98391e3a3e0bad57e56ec5ec3241c98313285f24e6671de7dc53997accdbce"
    },
    {
      "bytes": 271,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp/cx-an_exhausted_strand_accepts_no_successor-0000000deadbeef.json",
      "sha256": "1703b451b61e12f5bc5fa6131008d271ae64d32502c4611f7eaa1fc310a146e7"
    },
    {
      "bytes": 246,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp/cx-no_such_regression_test-c355a2c.json",
      "sha256": "5c1e847530cb81f3e4dac602593a11a79529de61bfa138b023207fa7f92060b5"
    },
    {
      "bytes": 177,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/CACHEDIR.TAG",
      "sha256": "6d9d1d216e0f83abc5e5662ca62c92b4f23009466b54fa27321a69acdb778bb2"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-0477ff8fc6a4f3f5/example-spool_dump",
      "sha256": "fe18b72396996f94ca81a8b57f29718373f83ea0c20d5b2c0968ed7d8462786b"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-0477ff8fc6a4f3f5/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1274,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-0477ff8fc6a4f3f5/example-spool_dump.json",
      "sha256": "40c69ba3e038110c907481f02a3ebf97e3d19ab7389636fed4d5f5e4dc993910"
    },
    {
      "bytes": 16,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-e10d7f0d54d62898/example-spool_dump",
      "sha256": "a09814d0907e6011b939e4f3a3de6ad50ece3892bcf094734c94848b5f32d8a6"
    },
    {
      "bytes": 42,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-e10d7f0d54d62898/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1271,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-e10d7f0d54d62898/example-spool_dump.json",
      "sha256": "ed6e7bd63b731745f3d9adb0f57fe1d6e9e6488a1caca91a8ff9d35ff9ff0210"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.cargo-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 3253,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/examples/spool_dump.d",
      "sha256": "816ce71a262a4a9aadebccc1214f2db99abf4bcde93ce0377152845f3a526b3b"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.cargo-build-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 0,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.cargo-artifact-lock",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "bytes": 1307,
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/.rustc_info.json",
      "sha256": "fea733dcda46ed762dfb205300553a6cfa093ad7bd042eb44f89f699442facd4"
    }
  ],
  "started_unix_ns": 1791858026335248817,
  "statvfs": {
    "available_bytes": 401435762688,
    "block_size": 4096,
    "free_bytes": 406452367360
  },
  "strict_walks_complete": true,
  "top_entries": {
    ".": {
      "allocated_path_bytes": 4096,
      "classifications": {
        "cargo-root": 1
      },
      "logical_census_gain_bytes": 0,
      "path_count": 1,
      "regular_path_bytes": 0,
      "types": {
        "d": 1
      }
    },
    ".rustc_info.json": {
      "allocated_path_bytes": 4096,
      "classifications": {
        "cargo-marker-or-lock": 1
      },
      "logical_census_gain_bytes": 1307,
      "path_count": 1,
      "regular_path_bytes": 1307,
      "types": {
        "f": 1
      }
    },
    "CACHEDIR.TAG": {
      "allocated_path_bytes": 4096,
      "classifications": {
        "cargo-marker-or-lock": 1
      },
      "logical_census_gain_bytes": 177,
      "path_count": 1,
      "regular_path_bytes": 177,
      "types": {
        "f": 1
      }
    },
    "debug": {
      "allocated_path_bytes": 51259670528,
      "classifications": {
        "cargo-layout-.fingerprint": 16202,
        "cargo-layout-build": 7446,
        "cargo-layout-deps": 4256,
        "cargo-layout-examples": 741,
        "cargo-layout-incremental": 62329,
        "cargo-marker-or-lock": 3,
        "cargo-profile-artifact": 14,
        "cargo-profile-directory": 1,
        "unexpected-record-name": 181
      },
      "logical_census_gain_bytes": 51106176064,
      "path_count": 91173,
      "regular_path_bytes": 51106176064,
      "types": {
        "d": 8961,
        "f": 82212
      }
    },
    "kani": {
      "allocated_path_bytes": 15716352,
      "classifications": {
        "unclassified-kani-derived-output-candidate": 85
      },
      "logical_census_gain_bytes": 15487513,
      "path_count": 85,
      "regular_path_bytes": 15487513,
      "types": {
        "d": 16,
        "f": 69
      }
    },
    "release": {
      "allocated_path_bytes": 2961997824,
      "classifications": {
        "cargo-layout-.fingerprint": 3349,
        "cargo-layout-build": 1816,
        "cargo-layout-deps": 1391,
        "cargo-layout-examples": 161,
        "cargo-layout-incremental": 1,
        "cargo-marker-or-lock": 3,
        "cargo-profile-artifact": 12,
        "cargo-profile-directory": 1,
        "unexpected-record-name": 8
      },
      "logical_census_gain_bytes": 2942812759,
      "path_count": 6742,
      "regular_path_bytes": 2942812759,
      "types": {
        "d": 1259,
        "f": 5483
      }
    },
    "tmp": {
      "allocated_path_bytes": 16384,
      "classifications": {
        "unclassified-tmp": 1,
        "unexpected-counterexample-record": 3
      },
      "logical_census_gain_bytes": 780,
      "path_count": 4,
      "regular_path_bytes": 780,
      "types": {
        "d": 1,
        "f": 3
      }
    },
    "wasm-bindgen": {
      "allocated_path_bytes": 4313088,
      "classifications": {
        "unclassified-wasm-bindgen-derived-output-candidate": 4
      },
      "logical_census_gain_bytes": 4300712,
      "path_count": 4,
      "regular_path_bytes": 4300712,
      "types": {
        "d": 2,
        "f": 2
      }
    },
    "wasm32-unknown-unknown": {
      "allocated_path_bytes": 1528930304,
      "classifications": {
        "cargo-layout-.fingerprint": 3478,
        "cargo-layout-build": 554,
        "cargo-layout-deps": 1416,
        "cargo-layout-examples": 2,
        "cargo-layout-incremental": 187,
        "cargo-marker-or-lock": 6,
        "cargo-profile-artifact": 4,
        "cargo-profile-directory": 2,
        "cargo-triple-directory": 1
      },
      "logical_census_gain_bytes": 1509938818,
      "path_count": 5650,
      "regular_path_bytes": 1509938818,
      "types": {
        "d": 970,
        "f": 4680
      }
    },
    "x86_64-unknown-linux-gnu": {
      "allocated_path_bytes": 1870180352,
      "classifications": {
        "cargo-layout-build": 2442,
        "cargo-layout-examples": 1,
        "cargo-layout-incremental": 1,
        "cargo-marker-or-lock": 4,
        "cargo-profile-artifact": 8,
        "cargo-profile-directory": 1,
        "cargo-triple-directory": 1
      },
      "logical_census_gain_bytes": 1861767658,
      "path_count": 2458,
      "regular_path_bytes": 1861767658,
      "types": {
        "d": 802,
        "f": 1656
      }
    }
  },
  "unexpected_or_unclassified_count": 282,
  "unresolved_hardlink_groups": []
}

```

## fenn-shared-cargo-cache-preinventory-01.classification-review.json

SHA256 `2eafe95497bf1308b6262df726f46a667eba77b3d112f80a783758dcb6f47a2e`.

```json
{
  "conservative_name_flags_reviewed": [
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-76e31556ea3a8a9f/example-spool_dump",
      "sha256": "db00fd85d34501c8d43b11260ab0e73a013f669e47fb12f0279f038da01af83d"
    },
    {
      "bytes": 144,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-76e31556ea3a8a9f/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1334,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-76e31556ea3a8a9f/example-spool_dump.json",
      "sha256": "980ae42659b5c39406d85e052ab15ff387ad1ee7106d00ab1a12680ced1881cd"
    },
    {
      "bytes": 143,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5091ffd68562b7ae/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5091ffd68562b7ae/test-integration-test-spool_enospc",
      "sha256": "f45b39d74fa9fa93d490e048062f14d117f015b53c3cd50373a0fccc9001ebf5"
    },
    {
      "bytes": 1345,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5091ffd68562b7ae/test-integration-test-spool_enospc.json",
      "sha256": "d328860082777e8f01f6010d17110d98fa941919a645f080e5706dbb62cd8b06"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cd87ee83f7e4c2f4/test-integration-test-spool",
      "sha256": "45ed133e9fdf36d790afc188c476bf5e5ecb394abe2a05b60289978d8fb5f481"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cd87ee83f7e4c2f4/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1343,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cd87ee83f7e4c2f4/test-integration-test-spool.json",
      "sha256": "e48b2ef9228f69b02001132c63a92d77caa79075968df6fc043bd7b0531cfded"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cf14c301df601fe2/example-spool_dump",
      "sha256": "22f34fc6a85ee8c7239c0d9f266197fe2530234c1a1be445cd9444f818488d8d"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cf14c301df601fe2/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1271,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-cf14c301df601fe2/example-spool_dump.json",
      "sha256": "4919d4812041b610d5a1ee239ead35034dd2dfbeb11d85e0bb46c2b90cdc26c1"
    },
    {
      "bytes": 143,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-bda21b1d09951838/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-bda21b1d09951838/test-integration-test-spool_enospc",
      "sha256": "cf5367164fe6543258fc7e41eb04e34a62fe1b05556ed4d00913cde4fb642bc2"
    },
    {
      "bytes": 1348,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-bda21b1d09951838/test-integration-test-spool_enospc.json",
      "sha256": "c931e8d57c4ccc05c4db974b2c4b57b664ba1f9cd4ccb21012195fadde5c3e7a"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-ad7df22f9d6f5c2a/test-integration-test-spool",
      "sha256": "c2b219463fcf2ffba79dc19ae252805640f98baec66dff80458081ed10ffff61"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-ad7df22f9d6f5c2a/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1101,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-ad7df22f9d6f5c2a/test-integration-test-spool.json",
      "sha256": "802686adfdc71af9550266358a7e87f9077220e74ed80b4b4fb5de9b6532d166"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4b4ceaf1b655030b/example-spool_dump",
      "sha256": "3ab28cfb38744d8d481c3e38196d7706eefdfd02a494f79976e5f9b6faed12c7"
    },
    {
      "bytes": 144,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4b4ceaf1b655030b/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1333,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4b4ceaf1b655030b/example-spool_dump.json",
      "sha256": "e0c59ceb9da2228c01ccca098773ae9b0ae118c22a63b3bf3fd62fb73c5c0760"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-448d3c2a6e9384eb/example-spool_dump",
      "sha256": "cd1e7e15754a09b980be279eba55e3ad9d7816b0beddb9b1b5b3b91ddf72104e"
    },
    {
      "bytes": 144,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-448d3c2a6e9384eb/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1269,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-448d3c2a6e9384eb/example-spool_dump.json",
      "sha256": "310fe92a39be05b0b0959568a4a0a867b789bca1b057c340b594476bac9e2ad8"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1488d69b2e00421c/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1488d69b2e00421c/test-integration-test-spool_enospc",
      "sha256": "ab5f8dc00dfcc1bdc6bc399dbcb5378b7252e6bd9bc49540b0951bc4c8f8255c"
    },
    {
      "bytes": 1283,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1488d69b2e00421c/test-integration-test-spool_enospc.json",
      "sha256": "cfa0afb8c1680e5f9f0af669c750deff5147b83b05d69d624d30e9e0110aa312"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-c6dcb9c7ab9913d6/test-integration-test-spool",
      "sha256": "eb66149afa0c55cd4c4f6f77f2847aed80805ac043ee919de97b76ec455f29a7"
    },
    {
      "bytes": 136,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-c6dcb9c7ab9913d6/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1340,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-c6dcb9c7ab9913d6/test-integration-test-spool.json",
      "sha256": "1eca56766eea9d388eaa5a92d275c87c6b857bea9b6bd98d5ad4c0641bd743b0"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a6a7524195fd620a/example-spool_dump",
      "sha256": "266c5f348905f2bf88b4808884ea820b514f017c6d6510f63e81f0a63bf569ea"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a6a7524195fd620a/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1093,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a6a7524195fd620a/example-spool_dump.json",
      "sha256": "5990a181e1aff73bc6dc84c04e03c20dda3d9b4636748be672ab066d692bf156"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-044c5d5e31ed1b81/example-spool_dump",
      "sha256": "aded1498e3fb14db219b84119b3c1677f7f859a7ccaf2a40d5684577a7ffd500"
    },
    {
      "bytes": 144,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-044c5d5e31ed1b81/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1336,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-044c5d5e31ed1b81/example-spool_dump.json",
      "sha256": "127d4c3e1ebe4eb7ad237543e9efd1c6ec9dd8379cd370a9b8bd13cc2eb63d35"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a8e1189c1b5c4964/example-spool_dump",
      "sha256": "2ba6effc320da842560f7928e209edfc1867f5e8a12c68804b2cb510d3c3aee6"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a8e1189c1b5c4964/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1090,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a8e1189c1b5c4964/example-spool_dump.json",
      "sha256": "3e541d298c5e0ddf260f7ae915074db156f354890cf48bc876f66781c377b675"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1fe7499d4ec7dd6c/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1fe7499d4ec7dd6c/test-integration-test-spool_enospc",
      "sha256": "d0573078adccb13430225349bc99dd820bee38162a4e18b2d54985875307d0fa"
    },
    {
      "bytes": 1281,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1fe7499d4ec7dd6c/test-integration-test-spool_enospc.json",
      "sha256": "2395ac43835e39ccbdabd89eadd21ccab65b95866b2cba4fc1a05c626f0b0e1e"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e1201cc296efb24e/test-integration-test-spool",
      "sha256": "e1d207e19ba471444e0b4bc6df19998a4e219336bf40bb33f38c34ad7ed0f4fc"
    },
    {
      "bytes": 136,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e1201cc296efb24e/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1276,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e1201cc296efb24e/test-integration-test-spool.json",
      "sha256": "18091b0b8144df3a8f0d44c77cdf6c033a657d813008ddb6f7357c210f8d2a73"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4bd62fa8e59e709/test-integration-test-spool",
      "sha256": "8709261f01d67aa69ea474dfa362b534f08cb7321f27c23a7c9295102a15f71f"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4bd62fa8e59e709/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1343,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4bd62fa8e59e709/test-integration-test-spool.json",
      "sha256": "211edac83868af33948ec131b726fe8678381da15a30a55e2d8500f2eb90ec27"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-affe873ec5dcdc4e/test-integration-test-spool",
      "sha256": "7508c32ba1eac71e8a261fb190b4c4138d0bddb8383ad4b87fd163f702762aee"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-affe873ec5dcdc4e/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1343,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-affe873ec5dcdc4e/test-integration-test-spool.json",
      "sha256": "a9600401cbb8158e49905b3256449528b01fb5205997117cd834c11b8faff830"
    },
    {
      "bytes": 143,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1340c8ae3ac7480a/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1340c8ae3ac7480a/test-integration-test-spool_enospc",
      "sha256": "41e796d3aa178b1608b37b1dbc5be0462fb5ee859700fd86d8d2c1e7424a8e97"
    },
    {
      "bytes": 1103,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1340c8ae3ac7480a/test-integration-test-spool_enospc.json",
      "sha256": "bb9939f0b67f3a6152ae5e4a5f5b7a5dea2cb7945c80033bdf443fd4666f4587"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-61ef09f357d53e2e/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-61ef09f357d53e2e/test-integration-test-spool_enospc",
      "sha256": "469387a00531f7802daf9433d11688a5faf27d3798dcd8a37fbba2c4a2cb43f3"
    },
    {
      "bytes": 1283,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-61ef09f357d53e2e/test-integration-test-spool_enospc.json",
      "sha256": "335f7215d82d243970815b1eb1227ac5aa367d09281cda92e7bfdf029e566fd0"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f91b25b2d59662ed/example-spool_dump",
      "sha256": "353d840de244d41aed72baa661c86f2d3b327168bf7e669b472549060e4144b9"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f91b25b2d59662ed/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1335,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f91b25b2d59662ed/example-spool_dump.json",
      "sha256": "7259ed26a801869ace97e95db08dd6711496252784f24b2b198e7a86299466ca"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-06191627661b95b7/test-integration-test-spool",
      "sha256": "26347f5d10a6dabff9a974772e1f7fc13c40eb49c99d5de4dd455920009428b5"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-06191627661b95b7/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1097,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-06191627661b95b7/test-integration-test-spool.json",
      "sha256": "03314cd5e5db3b541314ceff4fb35284baaf9ffb22477c5fcfd19055c057fd2c"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-6f0bdc1bc66f4714/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-6f0bdc1bc66f4714/test-integration-test-spool_enospc",
      "sha256": "e8663c926dd3ca2933b57957966e9490d4b16d1926958ea404d96dd6166532cd"
    },
    {
      "bytes": 1348,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-6f0bdc1bc66f4714/test-integration-test-spool_enospc.json",
      "sha256": "7e87587dddfbbcfdfd9e45006c6c77f19b3c3f376a775cde71be45556bbef4ba"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5318f0ff0ad5691f/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5318f0ff0ad5691f/test-integration-test-spool_enospc",
      "sha256": "2b5ca85a3c5a7085f0cbea2c1fff8351c6592bd550ffbc95326a6ea9f7ed0855"
    },
    {
      "bytes": 1348,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5318f0ff0ad5691f/test-integration-test-spool_enospc.json",
      "sha256": "d85026eeef5fcb70536ed6a2e406399b7d4e519c837763fdd56e981cef4a68e4"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-93b8e11ea050acd4/test-integration-test-spool",
      "sha256": "4a950b3e078b5a091e84fb563871cad8bc1d3fe47409c37c2d71424c19c3df49"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-93b8e11ea050acd4/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1278,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-93b8e11ea050acd4/test-integration-test-spool.json",
      "sha256": "134bc058ce8f3f1067049f79ff41124211de2253bee44a305a1164bc3d03457c"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3b90b74e37c31069/test-integration-test-spool",
      "sha256": "b516a6775e139e526b98c48f212a97d08fc673df968c7227a107775d0b1ea256"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3b90b74e37c31069/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1276,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3b90b74e37c31069/test-integration-test-spool.json",
      "sha256": "ea741666b3450f95d7981b6a1cc680633b69247efd5aa151143de61513ec645e"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-095c62ff50900811/example-spool_dump",
      "sha256": "c6de26bcb49e6b545f65445a394d9f286fbc76d29eda158c95af9ea457c824a0"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-095c62ff50900811/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1335,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-095c62ff50900811/example-spool_dump.json",
      "sha256": "3782bb6ed597a9e0667f97e1c62709ac18d154ea29256fd9788a221a8a0e2ec8"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-22bc1adeca38ec76/test-integration-test-spool",
      "sha256": "f5c2aa96d3c8b33808f666256fb3cfc0f5f2941c5124f048f4ec34e37d937b73"
    },
    {
      "bytes": 136,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-22bc1adeca38ec76/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1098,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-22bc1adeca38ec76/test-integration-test-spool.json",
      "sha256": "2be350de41ede9084b39276d0f591d59051e2cab55710955dcb073d411f3064d"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-90de657606450a7e/test-integration-test-spool",
      "sha256": "22ceb0a235efe55803981e46f23a19e94c2e0dfb961339d5a18340bc741716e1"
    },
    {
      "bytes": 136,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-90de657606450a7e/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1343,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-90de657606450a7e/test-integration-test-spool.json",
      "sha256": "ee795433e8d9be03a720dbf2b87f7b3f484b0dfa0a7e74ee54afa05bc5dfbc41"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-465f951613e9fe43/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-465f951613e9fe43/test-integration-test-spool_enospc",
      "sha256": "0b7e60128424c79fee9f5a36a96ce0a789e3bab21bfbc50cf2d9ffc0456d1759"
    },
    {
      "bytes": 1102,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-465f951613e9fe43/test-integration-test-spool_enospc.json",
      "sha256": "2a58f4432301da09beea92bad65e72eb36aabb1cb015bf32a5cf766e4a90cc06"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a2e2f6e0f23711a0/test-integration-test-spool",
      "sha256": "d12b899297dee38ca57239adca0cdacd68fe964f420120b0e30cce32f6f30141"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a2e2f6e0f23711a0/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1278,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-a2e2f6e0f23711a0/test-integration-test-spool.json",
      "sha256": "7a3e72a7dd96400bb5283b5b07bf06db1eda32b71b4f74e9832cc617f66c1d0a"
    },
    {
      "bytes": 143,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d71f88fa0037414e/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d71f88fa0037414e/test-integration-test-spool_enospc",
      "sha256": "6cf217310a9f42ec7b29fd056e516fcd402e69c69648c0d5dc60631146bf5b9e"
    },
    {
      "bytes": 1345,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d71f88fa0037414e/test-integration-test-spool_enospc.json",
      "sha256": "ea90027d1ddc8751b3cda8b831589ed8707f55e99f52dfea875631254c944e6e"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f9bd2e010c931756/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f9bd2e010c931756/test-integration-test-spool_enospc",
      "sha256": "5936e6f981e4c055d5a870846526e8b564bd2b3c4b701c937de520d39326d539"
    },
    {
      "bytes": 1106,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-f9bd2e010c931756/test-integration-test-spool_enospc.json",
      "sha256": "037dd91e7d3e0282f28fd9e6d552c30e1f1ed87b3543dddcf73649673b3dd982"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4bebc2ec296844a2/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4bebc2ec296844a2/test-integration-test-spool_enospc",
      "sha256": "3b8f9f90bb18b4386a3bfa5b149e0b506a992aa856f70837e28005cb86e08111"
    },
    {
      "bytes": 1285,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-4bebc2ec296844a2/test-integration-test-spool_enospc.json",
      "sha256": "1bc5bb703fb2c4808873a77d2ee7dc3502dfb3d5fc008832b6802c2486bcacde"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3c7e8be6232ab258/example-spool_dump",
      "sha256": "5b3b58f819054f1fda7d963160d3eec6ae75eed34b868b6fdbf4f88ead8f9458"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3c7e8be6232ab258/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1270,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-3c7e8be6232ab258/example-spool_dump.json",
      "sha256": "0c71ad2a8ec5b3ed18bf98d9976a7937747aebb5c9108fae75c10ddb263f52e5"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-18cbd20a9cf0a6a5/example-spool_dump",
      "sha256": "ebf0216ed3b3431940a4061d6708b382edd5f2a1e90d24f0d33eed7a96c90f22"
    },
    {
      "bytes": 144,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-18cbd20a9cf0a6a5/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1333,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-18cbd20a9cf0a6a5/example-spool_dump.json",
      "sha256": "d1b29aa7ee09687d87d1f160009bd7f13c2f97ff1d6857e99d0ff5a16c7d8e8a"
    },
    {
      "bytes": 143,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-19836b2f1cac7849/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-19836b2f1cac7849/test-integration-test-spool_enospc",
      "sha256": "1c4dc01d0a248e810e8e666ccc9f1a916bd819513ecd1e93e17542cc74b1c530"
    },
    {
      "bytes": 1281,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-19836b2f1cac7849/test-integration-test-spool_enospc.json",
      "sha256": "45fd82179676eb8ddf8e7af4bd1c1f561faa4321365c5cb94896257c6d127094"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b39cb24630ac9bfe/example-spool_dump",
      "sha256": "e17eade0f1a2abd9634b26baf335963f732a11717c1f3964bbe217b6fa226f43"
    },
    {
      "bytes": 144,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b39cb24630ac9bfe/dep-example-spool_dump",
      "sha256": "5e8eb8fc8d0826510d94968caf5fd40c027090bc0bc48df06945e5161bc97f87"
    },
    {
      "bytes": 1091,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b39cb24630ac9bfe/example-spool_dump.json",
      "sha256": "da9c97133ea65562a5560cd6eb283d7d2b7acd7b545e72ce596642c27e1e3166"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1b878c80f08b643e/example-spool_dump",
      "sha256": "a7671dd1941f3a3f283131be1771768695f4eb3ded53a2e2e37e2d10be494895"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1b878c80f08b643e/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1269,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-1b878c80f08b643e/example-spool_dump.json",
      "sha256": "74b720aef6820435ac04e83ef0aaefcb4f485461f95df63778d416ff5132fb73"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5695582f8f509011/example-spool_dump",
      "sha256": "e0d0dd589d52956de8d71bdf90abb8a2ff225393fc494d086986bf1be181e2fb"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5695582f8f509011/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1336,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-5695582f8f509011/example-spool_dump.json",
      "sha256": "0d4db970a92296c9ed82bf6e258d1375767c1cfc311e955a99dd3c2b54d78df1"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-38df699dc92b758e/test-integration-test-spool",
      "sha256": "a014dad33ecee1917604ac6711ee0502bb70a6fb353b1bd267aeace2fb95824f"
    },
    {
      "bytes": 136,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-38df699dc92b758e/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1340,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-38df699dc92b758e/test-integration-test-spool.json",
      "sha256": "d218641ad757f38c86a6f6c8f178b2722619b14f2b7ed19f89c8df54ab694939"
    },
    {
      "bytes": 143,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d1ccc543b762fbce/dep-test-integration-test-spool_enospc",
      "sha256": "2aa785819eb9a4d3b57758a112b814e6b823101949c0494ca1bf08d3e7d07f20"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d1ccc543b762fbce/test-integration-test-spool_enospc",
      "sha256": "2349fce7dc0bf0802a689b67d95f484a30dfc3bd200db852cf6d63b96dcbbc11"
    },
    {
      "bytes": 1347,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-d1ccc543b762fbce/test-integration-test-spool_enospc.json",
      "sha256": "8680e4204cf0f1036c266d96f36edf91cc7adae7e8aa5e25751bd26b099ef502"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e50b3b2da9e1cb10/test-integration-test-spool",
      "sha256": "896a49b47f158b5961c08f209aca3c3dc096b795ab21bd17ac4afcd725778457"
    },
    {
      "bytes": 34,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e50b3b2da9e1cb10/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1280,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-e50b3b2da9e1cb10/test-integration-test-spool.json",
      "sha256": "6f8c76b0a1f941315e9f6439d6ceb0bb4a0d48ddbe2a4af52250a74c11f9e9bd"
    },
    {
      "bytes": 41,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-093e94a88a7626ce/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-093e94a88a7626ce/test-integration-test-spool_enospc",
      "sha256": "223f85a42de5e89ce3c4cff57db121318a2d3ee08ad16f93375f43e4d3b1656a"
    },
    {
      "bytes": 1348,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-093e94a88a7626ce/test-integration-test-spool_enospc.json",
      "sha256": "910569fdaea6cb65364545d63d939ba7ee3dd94bdd6af8917be66f0e70f59110"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4d049a105c9546b/test-integration-test-spool",
      "sha256": "9bcf3cc049397d9fe48cbf2b2a5087e79a9ebfac48683b7d094eba9c972a2a4f"
    },
    {
      "bytes": 136,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4d049a105c9546b/dep-test-integration-test-spool",
      "sha256": "f33733269e9262a03c0a8503a5f735b974d14852469d6879b99c69eae959e93a"
    },
    {
      "bytes": 1342,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/.fingerprint/fabric_o11y-b4d049a105c9546b/test-integration-test-spool.json",
      "sha256": "3332f5d64d29d4e81b84f32377240ed1ff7e251251f2c82cec575f18d427478d"
    },
    {
      "bytes": 2608,
      "classification": "cargo-example-dep-info",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/examples/spool_dump.d",
      "sha256": "e55c9f58e9536d8c59e5f0aa0386cede55da94a52a1908e99cec924d8d167346",
      "source_witness": "examples/spool_dump.rs"
    },
    {
      "bytes": 50140360,
      "classification": "cargo-compiled-example",
      "dep_info": "/run/media/kmosoti/data/FabricO11y/cargo/debug/examples/spool_dump.d",
      "elf_header_hex": "7f454c46020101000000000000000000",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/examples/spool_dump",
      "source_witness": "examples/spool_dump.rs"
    },
    {
      "bytes": 16,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/example-spool_dump",
      "sha256": "28c714be4308097670571ed95a1fa5b1da9eaa84620d3d0c55c8716810cdd5a9"
    },
    {
      "bytes": 209,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/output-example-spool_dump",
      "sha256": "64b0ddfb36ccf4dafa265aced469700d1b0e78d05f75588cbeb589bf9a472853"
    },
    {
      "bytes": 42,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1104,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "json_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/7a30313cc90822bc/fingerprint/example-spool_dump.json",
      "sha256": "520c730d3cdc6ea846a13adfaec5fc5c5954467ef1b6a8b03199a5a59014c52d"
    },
    {
      "bytes": 41,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/dep-test-integration-test-spool_enospc",
      "sha256": "9df21be81cac92439be2ba4a3baacc9826bdb931b453697e254c77bc8d0dc640"
    },
    {
      "bytes": 174,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/output-test-integration-test-spool_enospc",
      "sha256": "b251f9760f143a50edf0e5ae06877af0ae2a1fa2e0338ef08e290b22d9bac01a"
    },
    {
      "bytes": 16,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/test-integration-test-spool_enospc",
      "sha256": "3df7b5a3500ae3bff3d51ee2a90196f83b27cdf89ac451007be70ae929a5f208"
    },
    {
      "bytes": 1116,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "json_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/17efbbe147172392/fingerprint/test-integration-test-spool_enospc.json",
      "sha256": "386ac84bed5e2e18305a3c5d793ec39b3270d4d5241aae1edd8d53ac596e263b"
    },
    {
      "bytes": 16,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/test-integration-test-spool",
      "sha256": "d2ac25e8f5ef50c5686c16a5be97044316106816e2f8159e483aee44ac8da120"
    },
    {
      "bytes": 34,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/dep-test-integration-test-spool",
      "sha256": "0acc3cf69aad92f61aff82b071e019ed94416c3cdfb5a4f64c07bc1ef88b8f64"
    },
    {
      "bytes": 1111,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "json_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/test-integration-test-spool.json",
      "sha256": "ca3ef2a5c3ea754819ce98116482a531be29b960f9febfa0d90afd54449457b6"
    },
    {
      "bytes": 194,
      "classification": "cargo-build-unit-fingerprint-or-compiler-diagnostic",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/build/fabric_o11y/02db25bf4770420b/fingerprint/output-test-integration-test-spool",
      "sha256": "b338aad779d1da72f258a5072ad2ae84a3d2a5112a792320b15e5ffe0fa5a208"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1054615,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-1iyi24yt7g5ha"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1623052,
      "descendant_file_count": 36,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1,
        ".o": 32
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-25bn13uc25oyj"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1072430,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-19uk6eju5qvy5"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 3520335,
      "descendant_file_count": 74,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2,
        ".o": 66
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-31cqd5vj2t4j6"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 529878,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-08reasseuhh2z"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 788355,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-35i2jc31tpvk4"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1046701,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-3untdgcgaebvt"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1406253,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-16offvpqj8g45"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1070391,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-2iojowje5xgp6"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1880669,
      "descendant_file_count": 38,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1,
        ".o": 34
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-33urh4iegg15w"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 4730562,
      "descendant_file_count": 79,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1,
        ".o": 75
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-03cb455rdb6oq"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 814358,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-382brlr2q00bb"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 697876,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-29zip0nyv6cr0"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1162749,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-112g7dp7wnhvi"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 529402,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-0hsm4sngdojkt"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 5398073,
      "descendant_file_count": 158,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2,
        ".o": 150
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-28e7n8puqng37"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1586866,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-15x9dnvwkiuh0"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 2380762,
      "descendant_file_count": 45,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1,
        ".o": 41
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-1xq1xwcn509bi"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 682746,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-32gsyfhqj3i0c"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1590054,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-1v6mz6s06dawk"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1188096,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-3pczixy4211fy"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1542214,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-0qqs4k4zxv6jw"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 502011,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-0144jomuvmh56"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 517216,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-363xstyob8ikf"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 2404330,
      "descendant_file_count": 45,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1,
        ".o": 41
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-3g0hfvhu1b2ul"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 4712784,
      "descendant_file_count": 79,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1,
        ".o": 75
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-1x2zuhdiufaam"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1223332,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-2uidnx8jzoedk"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 3066008,
      "descendant_file_count": 90,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2,
        ".o": 82
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-0do7vejy80a37"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 462267,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-0j4vhdar6o9b1"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 2518431,
      "descendant_file_count": 76,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2,
        ".o": 68
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-0d4gysrnc3x5h"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 1026634,
      "descendant_file_count": 8,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_dump-1pog1m7ercdiv"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 9259367,
      "descendant_file_count": 156,
      "member_suffixes": {
        ".bin": 6,
        ".lock": 2,
        ".o": 148
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool_enospc-39pf2w1ogrxsp"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 512624,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-08flfga6yao86"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 608650,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-1h8k0c25dmk3r"
    },
    {
      "bytes": 4096,
      "classification": "cargo-incremental-session-container",
      "descendant_file_bytes": 580709,
      "descendant_file_count": 4,
      "member_suffixes": {
        ".bin": 3,
        ".lock": 1
      },
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/debug/incremental/spool-0ihlhg9uprfvm"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-0477ff8fc6a4f3f5/example-spool_dump",
      "sha256": "fe18b72396996f94ca81a8b57f29718373f83ea0c20d5b2c0968ed7d8462786b"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-0477ff8fc6a4f3f5/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1274,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-0477ff8fc6a4f3f5/example-spool_dump.json",
      "sha256": "40c69ba3e038110c907481f02a3ebf97e3d19ab7389636fed4d5f5e4dc993910"
    },
    {
      "bytes": 16,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-e10d7f0d54d62898/example-spool_dump",
      "sha256": "a09814d0907e6011b939e4f3a3de6ad50ece3892bcf094734c94848b5f32d8a6"
    },
    {
      "bytes": 42,
      "classification": "cargo-compiler-fingerprint",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-e10d7f0d54d62898/dep-example-spool_dump",
      "sha256": "4e202e830a8e9291e86361430722496977743f4e2749a3ec941bb490d9de0d75"
    },
    {
      "bytes": 1271,
      "classification": "cargo-compiler-fingerprint",
      "fingerprint_keys": [
        "compile_kind",
        "config",
        "declared_features",
        "deps",
        "features",
        "local",
        "path",
        "profile",
        "rustc",
        "rustflags",
        "target"
      ],
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/.fingerprint/fabric_o11y-e10d7f0d54d62898/example-spool_dump.json",
      "sha256": "ed6e7bd63b731745f3d9adb0f57fe1d6e9e6488a1caca91a8ff9d35ff9ff0210"
    },
    {
      "bytes": 3253,
      "classification": "cargo-example-dep-info",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/examples/spool_dump.d",
      "sha256": "816ce71a262a4a9aadebccc1214f2db99abf4bcde93ce0377152845f3a526b3b",
      "source_witness": "examples/spool_dump.rs"
    },
    {
      "bytes": 1035872,
      "classification": "cargo-compiled-example",
      "dep_info": "/run/media/kmosoti/data/FabricO11y/cargo/release/examples/spool_dump.d",
      "elf_header_hex": "7f454c46020101000000000000000000",
      "original_classification": "unexpected-record-name",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/release/examples/spool_dump",
      "source_witness": "examples/spool_dump.rs"
    }
  ],
  "limitations": [
    "Cargo-layout/source/header evidence is classification, not qualification.",
    "Original inventory and broad filename flags are preserved unchanged.",
    "Kani, wasm-bindgen and tmp need explicit root disposition; no deletion occurred."
  ],
  "other_cargo_lock_paths": [
    "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-artifact-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-artifact-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/release/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/release/.cargo-artifact-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/debug/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/release/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/release/.cargo-artifact-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/debug/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/debug/.cargo-artifact-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/release/.cargo-build-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/release/.cargo-artifact-lock"
  ],
  "profile_cargo_lock_paths": [
    "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/x86_64-unknown-linux-gnu/release/.cargo-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/debug/.cargo-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/wasm32-unknown-unknown/release/.cargo-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/debug/.cargo-lock",
    "/run/media/kmosoti/data/FabricO11y/cargo/release/.cargo-lock"
  ],
  "purpose": "read-only classification addendum; no deletion authority",
  "still_unclassified_preserve": [
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016699681061,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247955,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016699681061,
      "st_nlink": 4,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247961,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 3,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247963,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016698681067,
      "st_nlink": 5,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247965,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/libfabric_core.rlib",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248027,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016688681129,
      "st_nlink": 2,
      "st_size": 1476,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/examples",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247970,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-build-lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247964,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/libfabric_core.d",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248024,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016698681067,
      "st_nlink": 1,
      "st_size": 774,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247972,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 3,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247973,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 3,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247974,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 4,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/fingerprint",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247976,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016698681067,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/fingerprint/invoked.timestamp",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247977,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 1,
      "st_size": 48,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/fingerprint/dep-lib-fabric_core",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247984,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 1,
      "st_size": 195,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/fingerprint/lib-fabric_core",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247985,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016698681067,
      "st_nlink": 1,
      "st_size": 16,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/fingerprint/output-lib-fabric_core",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016689416837,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247983,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016689416837,
      "st_nlink": 1,
      "st_size": 2176,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/fingerprint/lib-fabric_core.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248023,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016698681067,
      "st_nlink": 1,
      "st_size": 1200,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out",
      "st_blocks": 24,
      "st_ctime_ns": 1791596017378676860,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247975,
      "st_mode": 16877,
      "st_mtime_ns": 1791596017378676860,
      "st_nlink": 2,
      "st_size": 12288,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22age_cutoff_never_wraps.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016564681896,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248010,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016564681896,
      "st_nlink": 1,
      "st_size": 188,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs48retention_deletes_the_shortest_sufficient_prefix.symtab.out",
      "st_blocks": 2992,
      "st_ctime_ns": 1791596016661681296,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247990,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016661681296,
      "st_nlink": 1,
      "st_size": 1529550,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs36limits_are_accepted_exactly_in_range.pretty_name_map.json",
      "st_blocks": 16,
      "st_ctime_ns": 1791596016566681884,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248014,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016566681884,
      "st_nlink": 1,
      "st_size": 6753,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs35delivery_decisions_follow_the_table.symtab.out",
      "st_blocks": 248,
      "st_ctime_ns": 1791596016558681933,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247992,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016558681933,
      "st_nlink": 1,
      "st_size": 123267,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22age_cutoff_never_wraps.pretty_name_map.json",
      "st_blocks": 24,
      "st_ctime_ns": 1791596016562681908,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248005,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016562681908,
      "st_nlink": 1,
      "st_size": 8430,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs48retention_deletes_the_shortest_sufficient_prefix.pretty_name_map.json",
      "st_blocks": 1192,
      "st_ctime_ns": 1791596016542682032,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247989,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016542682032,
      "st_nlink": 1,
      "st_size": 608552,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39cursors_never_skip_an_unidentified_file.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016563681902,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248007,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016563681902,
      "st_nlink": 1,
      "st_size": 466,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs44next_sequence_is_one_more_or_none_at_the_end.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016566681884,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248013,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016566681884,
      "st_nlink": 1,
      "st_size": 188,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39cursors_never_skip_an_unidentified_file.out",
      "st_blocks": 128,
      "st_ctime_ns": 1791596071612341299,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248029,
      "st_mode": 33188,
      "st_mtime_ns": 1791596071612341299,
      "st_nlink": 1,
      "st_size": 62915,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs44next_sequence_is_one_more_or_none_at_the_end.pretty_name_map.json",
      "st_blocks": 16,
      "st_ctime_ns": 1791596016564681896,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248008,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016564681896,
      "st_nlink": 1,
      "st_size": 7916,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22revocation_is_terminal.symtab.out",
      "st_blocks": 88,
      "st_ctime_ns": 1791596016561681915,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248000,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016561681915,
      "st_nlink": 1,
      "st_size": 43219,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs40bounded_text_is_the_longest_valid_prefix.out",
      "st_blocks": 3160,
      "st_ctime_ns": 1791596018119672275,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248035,
      "st_mode": 33188,
      "st_mtime_ns": 1791596018119672275,
      "st_nlink": 1,
      "st_size": 1617146,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39cursors_never_skip_an_unidentified_file.pretty_name_map.json",
      "st_blocks": 32,
      "st_ctime_ns": 1791596016559681927,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248002,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016559681927,
      "st_nlink": 1,
      "st_size": 14125,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs35delivery_decisions_follow_the_table.pretty_name_map.json",
      "st_blocks": 96,
      "st_ctime_ns": 1791596016547682001,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247991,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016547682001,
      "st_nlink": 1,
      "st_size": 47547,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa.kani-metadata.json",
      "st_blocks": 24,
      "st_ctime_ns": 1791596016567681877,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248017,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016567681877,
      "st_nlink": 1,
      "st_size": 8616,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs32counter_starts_follow_the_series.out",
      "st_blocks": 104,
      "st_ctime_ns": 1791596071524341844,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248033,
      "st_mode": 33188,
      "st_mtime_ns": 1791596071524341844,
      "st_nlink": 1,
      "st_size": 52701,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39revisions_advance_by_one_and_never_wrap.pretty_name_map.json",
      "st_blocks": 24,
      "st_ctime_ns": 1791596016565681890,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248011,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016565681890,
      "st_nlink": 1,
      "st_size": 8990,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39cursors_never_skip_an_unidentified_file.symtab.out",
      "st_blocks": 88,
      "st_ctime_ns": 1791596016563681902,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248003,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016563681902,
      "st_nlink": 1,
      "st_size": 42451,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22age_cutoff_never_wraps.out",
      "st_blocks": 80,
      "st_ctime_ns": 1791596070267349621,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248034,
      "st_mode": 33188,
      "st_mtime_ns": 1791596070267349621,
      "st_nlink": 1,
      "st_size": 40583,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs32counter_starts_follow_the_series.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016556681946,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247998,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016556681946,
      "st_nlink": 1,
      "st_size": 487,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs36limits_are_accepted_exactly_in_range.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016568681871,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248018,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016568681871,
      "st_nlink": 1,
      "st_size": 222,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs35delivery_decisions_follow_the_table.out",
      "st_blocks": 328,
      "st_ctime_ns": 1791596071782340248,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248037,
      "st_mode": 33188,
      "st_mtime_ns": 1791596071782340248,
      "st_nlink": 1,
      "st_size": 166421,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa.d",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016184684247,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247982,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016184684247,
      "st_nlink": 1,
      "st_size": 1697,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs36limits_are_accepted_exactly_in_range.symtab.out",
      "st_blocks": 40,
      "st_ctime_ns": 1791596016568681871,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248015,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016568681871,
      "st_nlink": 1,
      "st_size": 19284,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs40bounded_text_is_the_longest_valid_prefix.pretty_name_map.json",
      "st_blocks": 1584,
      "st_ctime_ns": 1791596016482682403,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247987,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016482682403,
      "st_nlink": 1,
      "st_size": 807014,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/libfabric_core-b7f6b3dc30dda6fa.rlib",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016698681067,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248027,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016688681129,
      "st_nlink": 2,
      "st_size": 1476,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs41rates_come_only_from_uninterrupted_series.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016553681964,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247995,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016553681964,
      "st_nlink": 1,
      "st_size": 189,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs48retention_deletes_the_shortest_sufficient_prefix.type_map.json",
      "st_blocks": 40,
      "st_ctime_ns": 1791596016661681296,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248020,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016661681296,
      "st_nlink": 1,
      "st_size": 18015,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs35delivery_decisions_follow_the_table.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016558681933,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248001,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016558681933,
      "st_nlink": 1,
      "st_size": 1953,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/libfabric_core-b7f6b3dc30dda6fa.rmeta",
      "st_blocks": 736,
      "st_ctime_ns": 1791596016688681129,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247986,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016350795035,
      "st_nlink": 2,
      "st_size": 373269,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs32counter_starts_follow_the_series.symtab.out",
      "st_blocks": 72,
      "st_ctime_ns": 1791596016556681946,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247997,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016556681946,
      "st_nlink": 1,
      "st_size": 34109,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22age_cutoff_never_wraps.symtab.out",
      "st_blocks": 48,
      "st_ctime_ns": 1791596016564681896,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248006,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016564681896,
      "st_nlink": 1,
      "st_size": 23307,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs36limits_are_accepted_exactly_in_range.out",
      "st_blocks": 72,
      "st_ctime_ns": 1791596021586650824,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248036,
      "st_mode": 33188,
      "st_mtime_ns": 1791596021586650824,
      "st_nlink": 1,
      "st_size": 36772,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22revocation_is_terminal.pretty_name_map.json",
      "st_blocks": 40,
      "st_ctime_ns": 1791596016558681933,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247999,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016558681933,
      "st_nlink": 1,
      "st_size": 18035,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39revisions_advance_by_one_and_never_wrap.symtab.out",
      "st_blocks": 56,
      "st_ctime_ns": 1791596016566681884,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248012,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016566681884,
      "st_nlink": 1,
      "st_size": 26007,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs40bounded_text_is_the_longest_valid_prefix.type_map.json",
      "st_blocks": 40,
      "st_ctime_ns": 1791596016656681327,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248019,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016656681327,
      "st_nlink": 1,
      "st_size": 20422,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs41rates_come_only_from_uninterrupted_series.out",
      "st_blocks": 120,
      "st_ctime_ns": 1791596070361349039,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248030,
      "st_mode": 33188,
      "st_mtime_ns": 1791596070361349039,
      "st_nlink": 1,
      "st_size": 58139,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs41rates_come_only_from_uninterrupted_series.symtab.out",
      "st_blocks": 80,
      "st_ctime_ns": 1791596016553681964,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247994,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016553681964,
      "st_nlink": 1,
      "st_size": 39085,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs48retention_deletes_the_shortest_sufficient_prefix.out",
      "st_blocks": 2328,
      "st_ctime_ns": 1791596022098647656,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248031,
      "st_mode": 33188,
      "st_mtime_ns": 1791596022098647656,
      "st_nlink": 1,
      "st_size": 1190556,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22revocation_is_terminal.out",
      "st_blocks": 144,
      "st_ctime_ns": 1791596072575335341,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248032,
      "st_mode": 33188,
      "st_mtime_ns": 1791596072575335341,
      "st_nlink": 1,
      "st_size": 72342,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs40bounded_text_is_the_longest_valid_prefix.symtab.out",
      "st_blocks": 4080,
      "st_ctime_ns": 1791596016656681327,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247988,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016656681327,
      "st_nlink": 1,
      "st_size": 2088746,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs41rates_come_only_from_uninterrupted_series.pretty_name_map.json",
      "st_blocks": 32,
      "st_ctime_ns": 1791596016549681989,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247993,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016549681989,
      "st_nlink": 1,
      "st_size": 13793,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs44next_sequence_is_one_more_or_none_at_the_end.symtab.out",
      "st_blocks": 48,
      "st_ctime_ns": 1791596016566681884,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248009,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016566681884,
      "st_nlink": 1,
      "st_size": 22518,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39revisions_advance_by_one_and_never_wrap.out",
      "st_blocks": 96,
      "st_ctime_ns": 1791596072658334827,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248028,
      "st_mode": 33188,
      "st_mtime_ns": 1791596072658334827,
      "st_nlink": 1,
      "st_size": 45104,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs44next_sequence_is_one_more_or_none_at_the_end.out",
      "st_blocks": 80,
      "st_ctime_ns": 1791596072733334363,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248026,
      "st_mode": 33188,
      "st_mtime_ns": 1791596072733334363,
      "st_nlink": 1,
      "st_size": 40787,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs39revisions_advance_by_one_and_never_wrap.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016566681884,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248016,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016566681884,
      "st_nlink": 1,
      "st_size": 364,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs22revocation_is_terminal.type_map.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016561681915,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248004,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016561681915,
      "st_nlink": 1,
      "st_size": 487,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/build/fabric-core/b7f6b3dc30dda6fa/out/fabric_core-b7f6b3dc30dda6fa__RNvNtCsgguVg4a02zY_11fabric_core6proofs32counter_starts_follow_the_series.pretty_name_map.json",
      "st_blocks": 24,
      "st_ctime_ns": 1791596016554681958,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247996,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016554681958,
      "st_nlink": 1,
      "st_size": 11840,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/.cargo-artifact-lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247966,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016106684730,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247971,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016106684730,
      "st_nlink": 3,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016688681129,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247978,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016688681129,
      "st_nlink": 3,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo/s-hn2fuico6k-1bi42gg-bn6fvy0dvte965xe1jdcn3ubk",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016688681129,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247980,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016688681129,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo/s-hn2fuico6k-1bi42gg-bn6fvy0dvte965xe1jdcn3ubk/work-products.bin",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016688681129,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248022,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016688681129,
      "st_nlink": 1,
      "st_size": 109,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo/s-hn2fuico6k-1bi42gg-bn6fvy0dvte965xe1jdcn3ubk/dep-graph.bin",
      "st_blocks": 8408,
      "st_ctime_ns": 1791596016681681172,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247981,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016681681172,
      "st_nlink": 1,
      "st_size": 4301740,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo/s-hn2fuico6k-1bi42gg-bn6fvy0dvte965xe1jdcn3ubk/query-cache.bin",
      "st_blocks": 2832,
      "st_ctime_ns": 1791596016681681172,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248021,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016681681172,
      "st_nlink": 1,
      "st_size": 1446853,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo/s-hn2fuico6k-1bi42gg-bn6fvy0dvte965xe1jdcn3ubk/metadata.rmeta",
      "st_blocks": 736,
      "st_ctime_ns": 1791596016688681129,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247986,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016350795035,
      "st_nlink": 2,
      "st_size": 373269,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/debug/incremental/fabric_core-2vq0dzoudx4yo/s-hn2fuico6k-1bi42gg.lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016106684730,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247979,
      "st_mode": 33152,
      "st_mtime_ns": 1791596016106684730,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/x86_64-unknown-linux-gnu/CACHEDIR.TAG",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247962,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 1,
      "st_size": 177,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247957,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 5,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016099684773,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247959,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016099684773,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/examples",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247967,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-build-lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016099684773,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247958,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016099684773,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/build",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247969,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/.cargo-artifact-lock",
      "st_blocks": 0,
      "st_ctime_ns": 1791596016099684773,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247960,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016099684773,
      "st_nlink": 1,
      "st_size": 0,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/debug/incremental",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016100839515,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247968,
      "st_mode": 16877,
      "st_mtime_ns": 1791596016100839515,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/CACHEDIR.TAG",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016099684773,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13247956,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016099684773,
      "st_nlink": 1,
      "st_size": 177,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-kani-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/kani/.rustc_info.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791596016699681061,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13248025,
      "st_mode": 33188,
      "st_mtime_ns": 1791596016699681061,
      "st_nlink": 1,
      "st_size": 3260,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-tmp",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp",
      "st_blocks": 8,
      "st_ctime_ns": 1791850653090491071,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 12714282,
      "st_mode": 16877,
      "st_mtime_ns": 1791850653090491071,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unexpected-counterexample-record",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp/cx-an_exhausted_strand_accepts_no_successor-c355a2c.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791850652961491711,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 12723410,
      "st_mode": 33188,
      "st_mtime_ns": 1791850652961491711,
      "st_nlink": 1,
      "st_size": 263,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unexpected-counterexample-record",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp/cx-an_exhausted_strand_accepts_no_successor-0000000deadbeef.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791850652961491711,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 12723409,
      "st_mode": 33188,
      "st_mtime_ns": 1791850652961491711,
      "st_nlink": 1,
      "st_size": 271,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unexpected-counterexample-record",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/tmp/cx-no_such_regression_test-c355a2c.json",
      "st_blocks": 8,
      "st_ctime_ns": 1791850652960491716,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 12723408,
      "st_mode": 33188,
      "st_mtime_ns": 1791850652960491716,
      "st_nlink": 1,
      "st_size": 246,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-wasm-bindgen-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm-bindgen",
      "st_blocks": 8,
      "st_ctime_ns": 1791634282338176768,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13255453,
      "st_mode": 16877,
      "st_mtime_ns": 1791634282338176768,
      "st_nlink": 3,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-wasm-bindgen-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm-bindgen/release",
      "st_blocks": 8,
      "st_ctime_ns": 1791634282458176050,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13255455,
      "st_mode": 16877,
      "st_mtime_ns": 1791634282458176050,
      "st_nlink": 2,
      "st_size": 4096,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "d"
    },
    {
      "classification": "unclassified-wasm-bindgen-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm-bindgen/release/fabric-ui_bg.wasm",
      "st_blocks": 8328,
      "st_ctime_ns": 1791818802774613398,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13255456,
      "st_mode": 33188,
      "st_mtime_ns": 1791818802774613398,
      "st_nlink": 1,
      "st_size": 4262355,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    },
    {
      "classification": "unclassified-wasm-bindgen-derived-output-candidate",
      "path": "/run/media/kmosoti/data/FabricO11y/cargo/wasm-bindgen/release/fabric-ui.js",
      "st_blocks": 80,
      "st_ctime_ns": 1791818802775613392,
      "st_dev": 64513,
      "st_gid": 1000,
      "st_ino": 13255458,
      "st_mode": 33188,
      "st_mtime_ns": 1791818802775613392,
      "st_nlink": 1,
      "st_size": 38357,
      "st_uid": 1000,
      "symlink_target": "",
      "type": "f"
    }
  ],
  "unresolved_name_flags": []
}

```
