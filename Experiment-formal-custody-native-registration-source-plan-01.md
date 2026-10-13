# Native custody input registration: prospective source preflight01

This is prospective; no command has run. Root is sole serial executor; source stays held until actual registration red is published. Review is not executed evidence.

```json
{
  "status": "NOT RUN; exact Pip/Wren pre-flight pending",
  "created_utc": "2026-10-13T06:18:37.728620+00:00",
  "source_head": "bf4320efcf0da09cea494cf0a09a23b74ba228f0",
  "source_tree": "20a4964343232ae44c4ecac86a2765fcb7064709",
  "source_status": "clean",
  "coordination_scope": "C-092",
  "outer_command": [
    "python3",
    "-B",
    "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-custody-native-registration-01.py",
    "custody-native-registration-red-01",
    "1073741824",
    "env",
    "PYTHONPATH=tools/qualification/install:tools/qualification:tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-v",
    "-s",
    "tools/qualification/install",
    "-p",
    "test_*.py"
  ],
  "inside_launcher_command": [
    "env",
    "PYTHONPATH=tools/qualification/install:tools/qualification:tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-v",
    "-s",
    "tools/qualification/install",
    "-p",
    "test_*.py"
  ],
  "resource_command": [
    "python3",
    "-B",
    "tools/resource_group.py",
    "--",
    "env",
    "PYTHONPATH=tools/qualification/install:tools/qualification:tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-v",
    "-s",
    "tools/qualification/install",
    "-p",
    "test_*.py"
  ],
  "expected_registration_result": "43 methods:32 positive,one named unsupported-native-root assertion failure,10 explicit dependent skips;exit1",
  "storage": {
    "root": "/run/media/kmosoti/data/FabricO11y",
    "fresh_census": "complete namespace census before invocation; fail closed",
    "reserve_bytes": 1073741824,
    "admission_threshold_bytes": 95000000000,
    "ceiling_bytes": 100000000000,
    "output_json": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/custody-native-registration-red-01.json",
    "output_log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/custody-native-registration-red-01.log",
    "raw_resource_receipts": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment"
  },
  "limits": {
    "outer_seconds": 1800,
    "memory_high_bytes": 17179869184,
    "memory_max_bytes": 21474836480,
    "swap_max_bytes": 0,
    "serial": "no other project workload/container/VM",
    "delegate": false
  },
  "cleanup": "confirmed complete outer cgroup stop; fixture independent pidfd/reaping for browser; inspect all owned process identities and actual preservation/temporary postconditions; retain failures and original files without reconstruction",
  "guards": "Reader/prod unchanged at77d32ec; original30 installation controls/oracles byte-identical. No guest/native/compile/caller cell. Production ceilings+120/+180/+220 are prospective only. Native stop/UID/source admission remains mandatory later.",
  "pins": {
    "results/candidate-build-fresh-8fb6f413179b-01/run-step-custody-native-registration-01.py": "337b54441b00c75cd68edde4b3f5ce0d52682fef3ff60289ec7a7eabf49b11bf",
    "scratch/installation-custody-native/tools/qualification/install/test_custody_native.py": "db66e174af0e22316ee70b7b8aa231c04152d9ba6cdbbb2456e5c571f3c117c4",
    "scratch/installation-custody-native/docs/experiments/formal/installation-native-custody-protocol.md": "e5897a60678ee3af0978fc8013d74e258218f8a157b7539dbb2c4b2fbb938e28"
  }
}
```

## results/candidate-build-fresh-8fb6f413179b-01/run-step-custody-native-registration-01.py

SHA256 `337b54441b00c75cd68edde4b3f5ce0d52682fef3ff60289ec7a7eabf49b11bf`, 7042 bytes.

```python
import datetime, hashlib, json, os, re, signal, subprocess, sys, time
from pathlib import Path
ROOT = Path('/run/media/kmosoti/data/FabricO11y')
REPO = ROOT / 'scratch/installation-custody-native'
OUT = ROOT / 'results/service-opening-candidate'
STORE = ROOT / 'scratch/service-opening-census'
FROZEN = 'bf4320efcf0da09cea494cf0a09a23b74ba228f0'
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
record = {'label': label, 'command': command, 'delegated': delegated, 'frozen': None, 'scope': 'harness controls only; no candidate acceptance evidence', 'harness_revision': FROZEN, 'source_status_before': git('status', '--porcelain'), 'storage_root': str(ROOT), 'admission_bytes': used, 'admission_observation': initial, 'reserved_bytes': reserve, 'observations': [], 'started_utc': datetime.datetime.now(datetime.timezone.utc).isoformat()}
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

## scratch/installation-custody-native/tools/qualification/install/test_custody_native.py

SHA256 `db66e174af0e22316ee70b7b8aa231c04152d9ba6cdbbb2456e5c571f3c117c4`, 18555 bytes.

```python
"""C-092 native-shaped inputs, hand-encoded independently of the product.

Temporary trees are synthetic controls, never native guest receipts or Spools.
"""
import copy
import hashlib
import inspect
import os
from pathlib import Path
import stat
import struct
import tempfile
import unittest
import zlib

from test_custody_witness import BINDING, NODE, PROCESS, SOURCE, adapter, frame, ld, vi

DIAG = '/var/lib/fabrico11y/node/spool/diagnostics/spindle.log'
OLD = (b'accept-line-before-start\n', b'accept-line-during-outage\n',
       b'accept-line-after-pressure\n')
PENDING = b'accept-upgrade-pending-literal\n'
UNREAD = b'accept-upgrade-unread-literal\n'
DIAG_OLD, DIAG_NEW = b'event starting\n', b'event sample\n'
STOP = b'event stopping\n'
CAP = 262144


def literal_row(sequence, index, path, device, inode, start, line):
    return dict(node='spindle-1', node_id=NODE.hex(), sequence=sequence, index=index,
        observed_ns=123, body=line[:-1].decode(), attributes={
            'log.file.path': path, 'log.file.device': str(device),
            'log.file.inode': str(inode), 'log.file.offset.start': str(start),
            'log.file.offset.end': str(start + len(line))})


def record(row):
    raw = b'\x59' + struct.pack('<Q', 123) + ld(5, ld(1, row['body'].encode()))
    return raw + b''.join(ld(6, ld(1, key.encode()) + ld(2, ld(1, value.encode())))
                         for key, value in row['attributes'].items())


def malformed_diagnostics():
    raw = record(literal_row(4, 1, DIAG, 7, 19, 0, DIAG_OLD))
    return (('wire', raw + vi(3, 0), 'wire'),
            ('UTF8', raw + ld(5, ld(1, b'\xff')), 'UTF|utf'))


def source_cursor(path, device, inode, raw, offset):
    prefix = raw[:min(offset, 64)]
    return (ld(1, path.encode()) + vi(2, device) + vi(3, inode) + vi(4, offset)
            + vi(6, len(prefix)) + vi(7, zlib.crc32(prefix)))


def payload(sequence, rows, cursors):
    logs = ld(1, ld(2, b''.join(ld(2, record(row)) for row in rows)))
    return (vi(1, 1) + ld(2, NODE) + vi(3, 1) + vi(4, sequence) + ld(6, logs)
            + b''.join(ld(7, current) for current in cursors))


class NativeFixture:
    def setUp(self):
        self.temp = tempfile.TemporaryDirectory(dir=os.environ['FABRIC_SCRATCH_ROOT'])
        self.addCleanup(self.temp.cleanup)
        self.root = Path(self.temp.name)
        self.spool = self.root / 'spool'; self.spool.mkdir(mode=0o700)
        self.diagnostics = self.spool / 'diagnostics'; self.diagnostics.mkdir(mode=0o700)
        self.active = self.diagnostics / 'spindle.log'
        self.active.write_bytes(DIAG_OLD); self.active.chmod(0o600)
        (self.spool / 'identity').write_bytes(b'FAI1' + NODE + struct.pack('<Q', 1))
        (self.spool / 'writer.lock').touch()

    def snapshot(self, phase, payloads, ack, allowed, *, fixture_paths=(SOURCE,), receipt_change=None):
        raw = b''
        for item in payloads: raw += frame(item, len(raw))
        (self.spool / 'batches.faj').write_bytes(raw)
        (self.spool / 'acked').write_bytes(b'FAK1' + struct.pack('<QQ', 1, ack))
        logs = {}
        for index, (path, content, device, inode) in enumerate((
                (SOURCE, allowed, 7, 9),
                (DIAG, self.active.read_bytes(), self.active.stat().st_dev, self.active.stat().st_ino))):
            archive = self.root / f'{phase}-{index}.log'; archive.write_bytes(content)
            logs[path] = dict(archive_path=str(archive), device=device, inode=inode,
                              btrfs_identity=None)
        receipt = dict(binding=dict(BINDING), spool_root=str(self.spool),
            spool_bytes=268435456, stop_confirmed=True, boot_id='literal-boot-a',
            extra_project_units=[], units={unit: dict(active_state='inactive', query_exit=3,
                main_pid=0, cgroup_empty=True, companions=[])
                for unit in ('fabrico11y-server.service', 'fabrico11y-node.service')},
            service_identity=dict(uid=os.geteuid(), gid=os.getegid()),
            candidate_process=copy.deepcopy(PROCESS) if phase == 'drain' else None)
        if receipt_change: receipt_change(receipt)
        def inventory():
            return {str(path.relative_to(self.root)): (path.lstat().st_mode,
                str(path.readlink()) if path.is_symlink() else
                path.read_bytes() if stat.S_ISREG(path.lstat().st_mode) else None)
                for path in self.root.rglob('*')}
        original = inventory()
        try:
            if 'fixture_paths' not in inspect.signature(self.module.stopped_snapshot).parameters:
                return self.module.stopped_snapshot(self.spool, receipt, logs)
            observed = self.module.stopped_snapshot(self.spool, receipt, logs, fixture_paths=fixture_paths)
            self.assertEqual([source['payload'] for source in observed['sources']], payloads,
                             'snapshot replaced or dropped an original payload')
            self.assertEqual([source['sha256'] for source in observed['sources']],
                             [hashlib.sha256(item).hexdigest() for item in payloads])
            return observed
        finally:
            self.assertEqual(inventory(), original, 'reader mutated the full raw input')

    def chain(self, *, rotate=False, rotation_full=True, rotated_old=None,
              rewritten=False, lost_prefix=False, diag_line=DIAG_NEW, diag_only_pending=False):
        lost = b'accept-line-lost-by-reader\n' if lost_prefix else b''
        allowed = lost + b''.join(OLD) + PENDING + UNREAD
        prefix = b''.join(OLD)
        initial = DIAG_OLD + (b'event prior-sample\n' if diag_only_pending else b'')
        if rotate:
            if rotation_full:
                padding = CAP - len(initial)
                initial = b'x\n' * (padding // 2) + (b'\n' if padding % 2 else b'') + initial
            previous = self.diagnostics / 'spindle.log.1'
            previous.write_bytes(b'event previous-generation\n'); previous.chmod(0o600)
        self.active.write_bytes(initial)
        device, inode = self.active.stat().st_dev, self.active.stat().st_ino
        cursor_a = lambda offset: source_cursor(SOURCE, 7, 9, allowed, offset)
        cursor_d = lambda offset: source_cursor(DIAG, device, inode, initial, offset)
        payloads, old_rows, offset = [], [], len(lost)
        for sequence, line in enumerate(OLD, 1):
            row = literal_row(sequence, 0, SOURCE, 7, 9, offset, line)
            old_rows.append(row); offset += len(line)
            payloads.append(payload(sequence, [row], [cursor_a(offset)]))
        pending_end = len(lost + prefix + PENDING)
        diag_start = len(initial) - len(DIAG_OLD) - (
            len(b'event prior-sample\n') if diag_only_pending else 0)
        pending_rows = [literal_row(4, 0, SOURCE, 7, 9, len(lost + prefix), PENDING),
                       literal_row(4, 1, DIAG, device, inode, diag_start, DIAG_OLD)]
        payloads.append(payload(4, pending_rows, [cursor_a(pending_end), cursor_d(diag_start + len(DIAG_OLD))]))
        if diag_only_pending:
            row = literal_row(5, 0, DIAG, device, inode, diag_start + len(DIAG_OLD), b'event prior-sample\n')
            pending_rows.append(row)
            payloads.append(payload(5, [row], [cursor_a(pending_end), cursor_d(len(initial))]))
        before = self.snapshot('before', payloads, 3, allowed)
        installed = self.snapshot('installed', payloads, 3, allowed)
        if rotate:
            self.active.replace(self.diagnostics / 'spindle.log.1')
            self.active.write_bytes(diag_line + STOP); self.active.chmod(0o600)
            if rotated_old is not None:
                (self.diagnostics / 'spindle.log.1').write_bytes(rotated_old)
        else:
            self.active.write_bytes((b'event rewritten\n' if rewritten else initial) + diag_line + STOP)
        after_diag = self.active.read_bytes()
        sequence = len(payloads) + 1
        unread_rows = [literal_row(sequence, 0, SOURCE, 7, 9, pending_end, UNREAD),
            literal_row(sequence, 1, DIAG, self.active.stat().st_dev, self.active.stat().st_ino,
                        len(after_diag) - len(diag_line + STOP), diag_line)]
        payloads.append(payload(sequence, unread_rows, [cursor_a(len(allowed)), source_cursor(
            DIAG, self.active.stat().st_dev, self.active.stat().st_ino, after_diag, len(after_diag) - len(STOP))]))
        drained = self.snapshot('drain', payloads, sequence, allowed)
        rows = old_rows + pending_rows + unread_rows
        self.assertEqual([row for source in drained['sources'] for row in source['rows']], rows)
        queries = dict(before=copy.deepcopy(old_rows), after_drain=copy.deepcopy(rows),
            after_reboot=copy.deepcopy(rows), boot_before='literal-boot-a', boot_after='literal-boot-b',
            pending_body=PENDING[:-1].decode(), unread_body=UNREAD[:-1].decode())
        events = [dict(unit=PROCESS['unit'], pid=55, boot_id=PROCESS['boot_id'], at_ns=150,
            message=f'delivery sequence={seq} sha256={hashlib.sha256(item).hexdigest()} '
                    f'status=ack committed_through={seq} elapsed_us=1')
            for seq, item in enumerate(payloads, 1) if seq > 3]
        return before, installed, drained, queries, events


class NativeShapeAvailability(NativeFixture, unittest.TestCase):
    def test_unfiltered_native_root_and_explicit_fixture_projection_are_supported(self):
        self.module = adapter()
        row = literal_row(4, 0, SOURCE, 7, 9, len(b''.join(OLD)), PENDING)
        raw = b''.join(OLD) + PENDING + UNREAD
        item = payload(4, [row], [source_cursor(SOURCE, 7, 9, raw, len(raw) - len(UNREAD))])
        try:
            observed = self.snapshot('availability', [item], 3, raw)
        except ValueError as error:
            self.fail(f'native reader shape unavailable (qualification harness, not product): {error}')
        self.assertEqual(observed.get('fixture_paths'), (SOURCE,), 'explicit fixture projection is absent')
        self.assertIn('diagnostics/spindle.log', observed['files'], 'full raw-root inventory is absent')


class LiteralNativeRecords(unittest.TestCase):
    def test_mixed_record_indices_and_original_payload_remain_literal(self):
        fixture = literal_row(4, 0, SOURCE, 7, 9, 0, PENDING)
        diagnostic = literal_row(4, 1, DIAG, 7, 19, 0, DIAG_OLD)
        original = payload(4, [fixture, diagnostic], [])
        self.assertEqual(adapter().envelope(original)[2], [fixture, diagnostic])
        self.assertEqual([row['index'] for row in (fixture, diagnostic)], [0, 1])
        self.assertIn(record(diagnostic), original)

    def test_malformed_diagnostic_row_cannot_hide_behind_fixture_selection(self):
        fixture = literal_row(4, 0, SOURCE, 7, 9, 0, PENDING)
        prefix = vi(1, 1) + ld(2, NODE) + vi(3, 1) + vi(4, 4)
        for name, malformed, reason in malformed_diagnostics():
            original = prefix + ld(6, ld(1, ld(2, ld(2, record(fixture)) + ld(2, malformed))))
            with self.subTest(diagnostic=name), self.assertRaisesRegex(ValueError, reason):
                adapter().envelope(original)


class NativeShapeControls(NativeFixture, unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.module = adapter()

    def setUp(self):
        if 'fixture_paths' not in inspect.signature(self.module.stopped_snapshot).parameters:
            raise unittest.SkipTest('NOT RUN: explicit native reader shape is not implemented')
        NativeFixture.setUp(self)

    def test_crc_valid_malformed_diagnostic_frame_is_rejected_before_projection(self):
        fixture = literal_row(4, 0, SOURCE, 7, 9, 0, PENDING)
        prefix = vi(1, 1) + ld(2, NODE) + vi(3, 1) + vi(4, 4)
        for name, bad, reason in malformed_diagnostics():
            original = prefix + ld(6, ld(1, ld(2, ld(2, record(fixture)) + ld(2, bad))))
            with self.subTest(diagnostic=name), self.assertRaisesRegex(ValueError, reason):
                self.snapshot('malformed', [original], 3, PENDING + UNREAD)

    def test_append_and_uncollected_stop_tail_preserve_full_authority(self):
        chain = self.chain()
        before, installed, drained, queries, _ = chain
        self.assertEqual(before['fixture_paths'], (SOURCE,))
        self.assertEqual(before['files'], installed['files'])
        self.assertEqual(before['diagnostics']['spindle.log']['bytes'], DIAG_OLD)
        self.assertEqual(drained['diagnostics']['spindle.log']['bytes'], DIAG_OLD + DIAG_NEW + STOP)
        self.assertEqual(drained['logs'][DIAG]['bytes'], DIAG_OLD + DIAG_NEW + STOP)
        self.assertEqual(drained['cursors'][DIAG]['offset'], len(DIAG_OLD + DIAG_NEW))
        self.assertEqual(len(queries['after_drain']), 7)
        self.assertEqual(sum(row['attributes']['log.file.path'] == SOURCE
                             for row in queries['after_drain']), 5)
        self.assertEqual(len(drained['sources'][-1]['rows']), 2)
        self.assertEqual(drained['sources'][3]['payload'], before['sources'][3]['payload'])
        self.assertEqual(drained['sources'][3]['sha256'], before['sources'][3]['sha256'])
        self.module.conserve(*chain)

    def test_source_path_not_body_selects_the_five_fixture_rows(self):
        chain = self.chain(diag_line=PENDING)
        self.assertEqual(sum(row['body'] == PENDING[:-1].decode()
                             for row in chain[3]['after_drain']), 2)
        self.module.conserve(*chain)

    def test_one_observed_rotation_preserves_prior_archived_inventory(self):
        chain = self.chain(rotate=True)
        before, _, drained, _, _ = chain
        self.assertEqual(len(before['diagnostics']['spindle.log']['bytes']), CAP)
        self.assertEqual(before['diagnostics']['spindle.log.1']['bytes'], b'event previous-generation\n')
        self.assertEqual(drained['diagnostics']['spindle.log.1']['bytes'],
                         before['diagnostics']['spindle.log']['bytes'])
        self.assertEqual(drained['diagnostics']['spindle.log.1']['inode'],
                         before['diagnostics']['spindle.log']['inode'])
        self.assertNotEqual(drained['diagnostics']['spindle.log']['inode'],
                            before['diagnostics']['spindle.log']['inode'])
        self.module.conserve(*chain)

    def test_rewritten_diagnostic_prefix_is_refused(self):
        with self.assertRaisesRegex(ValueError, 'diagnostic.*(prefix|rotation|preserv)'):
            self.module.conserve(*self.chain(rewritten=True))

    def test_unjustified_or_unobserved_rotation_cannot_replace_prior_prefix(self):
        for options in (dict(rotate=True, rotation_full=False),
                        dict(rotate=True, rotated_old=b'event different-generation\n')):
            with self.subTest(options=options), self.assertRaisesRegex(
                    ValueError, 'diagnostic.*(prefix|rotation|preserv)'):
                self.module.conserve(*self.chain(**options))
            self.temp.cleanup(); self.setUp()

    def test_diagnostic_only_pending_batch_still_needs_original_byte_ack(self):
        chain = self.chain(diag_only_pending=True)
        self.assertEqual(chain[0]['sources'][-1]['sequence'], 5)
        self.assertTrue(all(row['attributes']['log.file.path'] == DIAG
                            for row in chain[0]['sources'][-1]['rows']))
        self.module.conserve(*chain)
        events = [event for event in chain[-1] if not event['message'].startswith('delivery sequence=5 ')]
        with self.assertRaisesRegex(ValueError, 'missing candidate exact-byte ACK'):
            self.module.conserve(*chain[:-1], events)

    def test_fixture_prefix_gap_and_extra_fixture_query_row_are_refused(self):
        with self.assertRaisesRegex(ValueError, 'source prefix conservation'):
            self.module.conserve(*self.chain(lost_prefix=True))
        self.temp.cleanup(); self.setUp()
        chain = self.chain()
        extra = copy.deepcopy(chain[3]['after_drain'][0]); extra['body'] = 'unexpected-fixture-row'
        chain[3]['after_drain'].append(extra)
        with self.assertRaisesRegex(ValueError, 'exact row conservation'):
            self.module.conserve(*chain)

    def test_invalid_or_substituted_fixture_path_registration_is_refused(self):
        row = literal_row(4, 0, SOURCE, 7, 9, 0, PENDING)
        item = payload(4, [row], [source_cursor(SOURCE, 7, 9, PENDING + UNREAD, len(PENDING))])
        for paths in ((), [SOURCE], (SOURCE, SOURCE), ('relative.log',), ('/missing.log',)):
            with self.subTest(paths=paths), self.assertRaisesRegex(ValueError, 'fixture.*path'):
                self.snapshot('invalid', [item], 3, PENDING + UNREAD, fixture_paths=paths)
        chain = self.chain()
        chain[2]['fixture_paths'] = (DIAG,)
        with self.assertRaisesRegex(ValueError, 'fixture.*path'):
            self.module.conserve(*chain)

    def test_unexpected_aliased_or_nonprivate_diagnostic_input_is_refused(self):
        row = literal_row(4, 0, SOURCE, 7, 9, 0, PENDING)
        item = payload(4, [row], [source_cursor(SOURCE, 7, 9, PENDING + UNREAD, len(PENDING))])
        for variant in ('unexpected', 'symlink', 'hardlink', 'mode', 'size',
                        'uid', 'gid', 'uid-float', 'gid-float'):
            receipt_change = None
            with self.subTest(diagnostic=variant), self.assertRaisesRegex(ValueError, 'diagnostic'):
                if variant == 'unexpected':
                    (self.diagnostics / 'other.log').write_bytes(b'unregistered\n')
                elif variant == 'symlink':
                    outside = self.root / 'outside'; outside.write_bytes(DIAG_OLD)
                    self.active.unlink(); self.active.symlink_to(outside)
                elif variant == 'hardlink':
                    os.link(self.active, self.root / 'alias')
                elif variant == 'mode':
                    self.active.chmod(0o644)
                elif variant == 'size':
                    self.active.write_bytes(b'x' * (CAP + 1))
                else:
                    field = variant.removesuffix('-float')
                    value = os.geteuid() if field == 'uid' else os.getegid()
                    value = float(value) if variant.endswith('-float') else value + 1
                    receipt_change = lambda receipt: receipt['service_identity'].update(
                        {field: value})
                self.snapshot('unsafe', [item], 3, PENDING + UNREAD, receipt_change=receipt_change)
            self.temp.cleanup(); self.setUp()


if __name__ == '__main__':
    unittest.main()

```

## scratch/installation-custody-native/docs/experiments/formal/installation-native-custody-protocol.md

SHA256 `e5897a60678ee3af0978fc8013d74e258218f8a157b7539dbb2c4b2fbb938e28`, 17604 bytes.

```text
# Native installation custody input registration

Status: prospective qualification-only amendment, 2026-10-13; NOT RUN.
Coordination [C-092](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6139100360)
admits this separate registration from `77d32ece01646f39d97e98b942fa7c776463a19c`.
It extends the [stopped-custody witness](installation-release-protocol.md#prospective-stopped-custody-upgrade-witness)
for native shapes without changing its historical controls or results. No
production mechanism, guest result or package acceptance is recorded here.

## Source authority and the shape conflict

The [installation contract](../../PRODUCT-CONTRACT.md#linux-installation-contract),
[deployment view](../../architecture/deployment.md), [ADR-0013](../../decisions/ADR-0013-deliver-batches-in-order-with-bounded-dedup.md)
and [Spool invariants](../../formal/verification-matrix.md#spool) remain authoritative.
The frozen [node](../../../src/bin/fabric-node.rs) opens
`spool/diagnostics/spindle.log` and collects it as a local source before opening
the Spindle. The [installed config](../../../packaging/etc/node.conf.example)
fixes `/var/lib/fabrico11y/node/spool` and the 268435456-byte Spool allowance.
[OperationalLog](../../../crates/fabric-adapter-linux/src/operational_log.rs)
retains active `spindle.log` and optional `spindle.log.1`, each at most 262144
bytes, with single-link regular private files and a private owned directory.
Lines are at most 4096 bytes including their newline. Rotation renames the
active file over the previous old file when the next whole line would overflow
the active bound. A final stop line can remain uncollected before the next launch.

The existing [reader](../../../tools/qualification/install/custody_witness.py)
rejects the diagnostic directory. Its later all-archive equality, pending-row
restriction and all-cursor tiling also cannot admit ordinary diagnostic growth.
This is a qualification input-shape gap, not evidence of a product custody defect.
The retained three old rows plus pending/unread fixture witness remains required.
Diagnostics are best effort before Spool commit; this amendment does not infer
complete diagnostic delivery from a retained file or a frame CRC.

## Proposed follow-up cards and ceilings

These are prospective maximum net production deltas, excluding tests/docs,
for review before correction. Actual changes must be measured and minimized;
an estimate is not an observed implementation diff. No implementation is admitted
until the exact trust-source preflight and its actual registration red are published.

| Card / owned production paths | Maximum net addition | Reason for the ceiling |
| --- | ---: | --- |
| Reader shape: `tools/qualification/install/custody_witness.py` | +120, at most 537 total lines from current 417 | One bounded directory inventory (about 60), one explicit path selection shared by the existing conservation check (about 25), and append/rotation preservation (about 35). This supersedes the earlier 420-line ceiling only for this separately registered card. |
| Guest producer: new `tools/qualification/install/custody_native.py` | +180 | Fixed-path stopped capture and manifest, source archives/complete query pages, candidate process/journal joins; reuse the reader and existing guest commands. |
| Bridge/admission/caller: `tools/qualification/install/run-qemu.py`, `lifecycle.sh`, and the same `custody_native.py` | +220 combined, separately counted from the producer | Expected #40 tuple and transfer binding (about 60), bounded transfer/evidence custody (about 80), lifecycle entry/exit and unchanged-reader invocation (about 80). One reviewed PR may contain separate commits for these caller cards. |

The total follow-up ceiling is +520, not a target. The smaller approach is one
explicit reader argument; a separate filtered-root adapter would still need the
directory inventory and duplicate the path-selection/conservation logic.
No generic new caller API is registered by the source controls. Optional raw
server-storage rereading is dropped. It is neither a pass prerequisite nor a
claimed independent raw-server commitment witness.

## Full raw root and explicit finite projection

Extend `stopped_snapshot(root, stopped_receipt, archived_allowed_logs, *,
fixture_paths=None)` without changing the default legacy behavior. The native
mode is a one-element tuple containing an absolute archived source path; reject
empty, list, duplicate, relative or unarchived registrations. The native caller
must independently require exactly `('/var/log/fabric-accept/allowed.log',)`.
All three snapshots must carry the same `fixture_paths` value. An arbitrary
caller-supplied path is not authority to select a different native fixture.

In native mode the input is the actual configured, stopped, unfiltered guest
Spool root. Inventory the whole root, including the one diagnostic directory;
allow only its active/optional-old names, rejecting links, aliases, unexpected
entries, nonprivate modes, wrong guest ownership and oversized files. Retain
each diagnostic leaf in `files` and `file_observations` using its root-relative
name. Return `diagnostics[name]` with original `bytes`, SHA-256, size, device,
inode, mode, UID, GID and link count, plus the directory observation. Read with
the existing descriptor-relative no-follow and before/after drift guards.
Host synthetic controls check current UID/private modes; the guest caller must
separately establish the actual `fabricolly` UID/GID and private guest paths.
Native receipts carry strict integer `service_identity.uid` and `.gid`, and the
reader compares diagnostic ownership with those expected values. The producer
captures their actual getent/package/account authority; fabricated receipt values
in a unit fixture establish only that the reader checks the fields.
Host-copy metadata is never substituted for original guest ownership.

Strictly frame-check, decode and hash **every** committed Batch before selecting
any row: fixture rows, diagnostic rows, metric/trace containers and other retained
signals. Preserve original payload bytes/hash, all projected raw log rows with
their original `(node_id, sequence, index)`, all latest cursors and their source
archives. Earlier raw cursor bytes and before/install diagnostic inventories
remain available; this does not reconstruct already missing historical files.
Existing limited metric/trace leaf scope remains unchanged;
product ingest is its semantic authority. Reject incomplete/torn active tails,
failed-writer markers, CRC errors, malformed diagnostic log fields and drift.
Never reencode, replace or expose a filtered/copied Spool as the actual raw root.

Only after full admission, select fixture rows by the registered path and
their exact archived source intervals, never by body text or a substring.
Keep the existing five-row comparison and exact `[0, final_cursor)` tiling on
that fixture path, with newline bytes/device/inode, no missing leading line,
gap, overlap or duplicate. Apply the same path selection to the complete raw
query pages, while keeping the unfiltered pages available. A diagnostic row
whose body equals a fixture sentinel must not enter or duplicate that fixture.
Extra fixture-path query rows still fail exact projected row conservation.
Projection compares node label/ID, sequence/index, observed time, string body
and string attributes; it is not equality of every raw OTLP field. Query,
delivery and rate oracles remain byte-identical.

Stopped before/install inventories, raw sources, ACK, cursor and archives must
remain unchanged. Drain may append/rotate diagnostics, but every pending Batch,
including diagnostic-only Batches outside the five-row projection, still needs
the observed candidate sender's exact original-payload SHA-256 ACK. Retain the
before/install/drain diagnostic inventories and archives even after rotation
replaces an older `.1` entry. Do not impose diagnostic EOF tiling: an uncollected
stop tail is a registered legitimate shape.

For an unchanged active device/inode, after bytes must start with all before
bytes; an existing old file must remain identical. For one observed rotation,
after `.1` must have the previous active device/inode and preserve its entire
prefix; the new active identity must differ. The retained old file plus the
first new whole line must exceed 262144, the new line must fit 4096, and each
file must remain bounded/private/single-link. A short unjustified rename or a
different generation in `.1` cannot stand in for the prior prefix. Multiple
unobserved rotations are refused as insufficient preservation evidence unless
a separately registered observation history supplies every required prefix;
there is no general diagnostic-completeness claim.

## Registered source controls and expected first red

New [hand-encoded controls](../../../tools/qualification/install/test_custody_native.py)
reuse only the old fixture's wire primitives and adapter loader. Their temporary
trees and fabricated process/stop receipts are explicitly synthetic source
controls, not native evidence. Both the old reader and all 17 old control methods
stay byte-identical in this trust-only revision.

The named `NativeShapeAvailability.test_unfiltered_native_root_and_explicit_fixture_projection_are_supported`
must admit a full raw-root shape and expose its explicit projection and diagnostic
inventory. On the original reader, its observed root refusal is converted to a
named assertion failure, not an import/TypeError/setup error or product defect.
Two independent literal methods require original mixed-row indices and rejection
of invalid diagnostic wire/UTF-8 before projection. Shape-dependent methods
explicitly skip until the keyword exists; skips are missing evidence, not passes.

The dependent controls require CRC-valid malformed diagnostic frame rejection,
full append/stop-tail authority, body-collision isolation by path, one observed
rotation, prefix rewrite/unjustified or unobserved rotation refusal, diagnostic-only
pending exact-byte ACKs, fixture-prefix-gap/extra-query refusal, invalid or
substituted fixture registrations, and unexpected/link/alias/mode/size/UID/GID
or noninteger service-identity refusals.
The final unchanged green must run every method with zero skips. Adding the
keyword alone is not an implementation-availability success for these controls.

From this worktree, the exact inside-launcher source command is:

```sh
env PYTHONPATH=tools/qualification/install:tools/qualification:tools \
  python3 -B -m unittest discover -v -s tools/qualification/install -p 'test_*.py'
```

Root invokes it through `python3 -B tools/resource_group.py --`, with a fresh
serial full-1-GiB reservation and default 1800 seconds/16 GiB high/20 GiB max/no
swap. Expected initial registration result: 43 methods, 32 positive methods,
one named unsupported-native-shape assertion failure and 10 explicit skips,
exit 1. This prediction is NOT RUN and must be checked against the actual log.
The existing 30 installation methods are unchanged; the new file adds 13. A
focused reader-only command would instead name `test_custody_witness
test_custody_native` and predict 30/19/1/10; it is not the complete source cell.
Preserve that actual red before any separately committed production correction.
Root/Wren/Pip exact source-pin preflight comes first; review is not run evidence.

## Native producer, admission and caller obligations (later cards)

The guest producer reads `/var/lib/fabrico11y/node/spool` in place after stopping
both installed units and every server-owned companion. It retains raw systemctl
query exit/state/MainPID, actual ControlGroup membership and independent process
inventory, boot ID, service UID/GID and stable descriptor/stat inventories.
No literal `stop_confirmed`, `cgroup_empty` or successful exit bit is accepted
without its independently captured, expected-bound raw observation. Any live or
unreadable writer observation refuses capture before source/archive collection.

The producer's fixed guest read-only namespace is `/var/lib`: source archives
and receipts go under a newly exclusive, root-owned 0700
`/var/lib/fabric-custody-fixture/<run_id>/`, with 0600 files. Only that disposable
QEMU guest may set `FABRIC_SCRATCH_ROOT=/var/lib` for reading the two exact
registered roots; host commands always retain their DATA-owned scratch root.
The caller must establish the guest/run/boot/configured-root tuple and exact
allowlist before invoking the reader. This namespace variable authenticates
neither the guest nor any path. The actual Spool stays service-owned; the producer
does not chown, link or relocate it. Export complete raw trees as explicitly
labelled archives after reading the actual root, never as replacement roots.

Capture an unchanged stopped pre-install checkpoint and a separate stopped
post-install checkpoint; record all original guest paths, metadata, raw hashes,
source-prefix bytes/cursor CRCs and observer command/exits. During the bounded
server outage, actually collect the predecessor pending line, then stop the node
and append a distinct unread line. The former must occur in a committed raw
Batch after the durable ACK cursor; the latter must be an adjacent unread source
suffix. Candidate install must preserve that checkpoint. After candidate restart,
capture every query page without body filtering, full ACK journal JSON and an
independently observed node `/proc/PID/exe` hash, PID/start identity, service
UID/cgroup/boot and calibrated run window. ACKs must join that exact sender and
window, every required pending payload hash, Strand and durable ACK cursor.
Observe changed reboot identity and exact projected rows through the existing L2;
unchanged historical lifecycle/removal gates stay required.

On the host, use a new exclusive DATA scratch/output pair per cell. Before boot
and again before admission, freeze and validate the owner-admitted #40 tuple:
FROZEN `8fb6f413179b094288316e25845c137440ba23fa`, package/source/console,
canonical helper manifest and binaries, exact clean merged harness/source/helper
hashes, producer manifest, raw transfer hashes and actual stopped observations.
No guessed main revision or claimed boolean replaces the frozen owner record.
Canonical package source is `73ff77867d10ef521ca985b094e1d177f7786b77`.

| Immutable owner input under `/run/media/kmosoti/data/FabricO11y` | Expected SHA-256 |
| --- | --- |
| `results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json` | `b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af` |
| Canonical candidate DEB named by that receipt | `8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92` |
| `results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json` | `eadbbd217804efdeae217fe04d4800c9482cc23650942860df4d756e45ac8434` |
| Canonical candidate RPM named by that receipt | `a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840` |

Read the actual canonical #40 provenance and helper receipts to complete the
expected tuple before the native preflight; this table is not permission to
omit those joins. Output owns only
`DATA/results/installation-native-custody/<run_id>/` and exclusive scratch under
`DATA/scratch/installation-native-custody-<run_id>/`. Retain a manifest mapping
each guest source to its archive, original stat/ownership, digest and raw producer
receipt. Credential files retain only original path/stat/hash witnesses; never
export credential contents. Fixture/archive/source authority remains available.

Native cells: one positive Debian and one positive enforcing Fedora lifecycle;
two additional producer refusals on Debian only. Pending-not-produced deliberately
leaves the new line uncollected and must fail the named missing-committed-pending
check after successful raw decoding. Live-writer deliberately keeps the node
active and must fail the named stop observation before checkpointing. A boot,
credential, capture, timeout, import or package setup failure is not detection.
No candidate install starts after either intended producer refusal.

Host controls mutate explicitly labelled stopped-bundle **copies**: original
payload/CRC/ACK identity, source-prefix interval, transfer digest/path/ownership,
producer/package/helper/source mismatch and incomplete stopped observations.
Credential hash/metadata drift uses literal host records plus the positive native
credential join; no extra credential VM. Controls must fail their named admission
or conservation check with otherwise coherent inputs. Never mutate immutable
actual receipts, packages, raw archives or retained historical failures.

Keep the existing one-guest 2-vCPU/6144-MiB/8-GiB disk envelope, 7/8-GiB host
high/max and zero swap; default 1800-second outer deadline and 180-second lifecycle
phase ceiling. Charge every SSH/helper/copy/query against remaining phase/outer
time; the 20-second outage and bounded readiness/drain must fit those ceilings.
Setup/copy overhead is unmeasured and must be measured before native admission;
an overrun is a refusal, never an implicit deadline extension.
Full admission reserves 9663676416 bytes (9 GiB), stays at or below 95e9 including
reserve, and enforces the unchanged 100-GB DATA ceiling. Measure raw/checkpoint
overhead before native admission; do not silently exceed the reserved 1-GiB
overhead. Stop/reap all descendants before cleanup, retain failed raw observations
and archives, and require actual stopped/cleanup receipts. No native command,
image boot, Rust build or producer/caller completion is established here.

```
