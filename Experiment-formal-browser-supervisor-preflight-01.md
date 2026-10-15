# Browser supervisor preflight

Prospective: all commands unrun. Existing source/native cleanup receipts remain bound to their old revisions. Source protocol commits708cff9/8445f36/fc168d3 precede implementationd6bb252. No product/package or authentication semantics change.

```json
{
  "source": "d6bb25252618d541a87b0db01c7bfad14abc5163",
  "driver_sha256": "30928f2c22442bd6150720ef658869cbd18c9537922b5ead8ed4872c578f09f0",
  "commands": [
    [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-browser-supervisor-01.py",
      "browser-supervisor-source-01",
      "1073741824",
      "env",
      "PYTHONPATH=tools/ui",
      "python3",
      "-B",
      "-m",
      "unittest",
      "-v",
      "test_role_matrix.BrowserFixtureCleanupTests",
      "test_role_matrix.DelegatedBrowserOwnershipTests"
    ],
    [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-browser-supervisor-01.py",
      "browser-supervisor-native-01",
      "1073741824",
      "--delegate",
      "env",
      "PYTHONPATH=tools/ui",
      "python3",
      "-B",
      "tools/ui/browser_supervisor_native.py",
      "--out",
      "/run/media/kmosoti/data/FabricO11y/results/browser-supervisor-native-01"
    ],
    [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-browser-supervisor-01.py",
      "browser-supervisor-docs-01",
      "1073741824",
      "bun",
      "tools/docs/check.mjs"
    ],
    [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-browser-supervisor-01.py",
      "browser-supervisor-doc-tests-01",
      "1073741824",
      "bun",
      "tools/docs/check.test.mjs"
    ],
    [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-browser-supervisor-01.py",
      "browser-supervisor-doc-hooks-01",
      "1073741824",
      "python3",
      "-B",
      "tools/docs/test_hooks.py"
    ]
  ],
  "scope": "13 unchanged source controls, seven native supervisor lifecycle/ancestor controls, three manual documentation checks; no browser session/package acceptance",
  "limits": "Serial; 1GiB full DATA reserve/census per cell; required default16/20GiB/noSwap/1800s launcher. Native child sets original6GiBmax/5GiBhigh/noSwap/CPU200%/tasks1536, 240s inner; actual isolated4GB controller inherits preserved1GiB/850MiB/512task/CPU200% browser budget for nested cells; failures retain fixtures.",
  "files": {
    "tools/ui/browser_supervisor.py": "634a28e8947e30399cf20a75b830e50a3bf417faf429c78957eb77a13687923b",
    "tools/ui/browser_supervisor_native.py": "3d7f0da6ecf1ca41f5916ca3899bdeffa8ca4640075888edd1c03df566463c88",
    "docs/experiments/formal/browser-supervisor-protocol.md": "ee91548a0273230e89d92e47a48cd145b2e5e7a58581213026e7c8b41ba44293"
  }
}
```

## docs/experiments/formal/browser-supervisor-protocol.md

```markdown
# Dedicated browser ownership within an R3 campaign

Prospective registration; no source/native result or acceptance is claimed.
This extends [the controlled session protocol](console-session-clock-protocol.md)
and retains its tested browser ownership functions and ECHILD admission.

The R3 controller has other live campaign children. It cannot itself use the
browser controller's initially empty wait domain. A dedicated Python supervisor
starts before its browser child, establishes the existing isolated subreaper
domain, and invokes the existing `browser_group_launch`,
`stop_browser_groups`, `browser_reap_domain` and `end_browser_domain` functions.
It never accepts arbitrary PID/PGID signal authority.

The parent derives its actual original `fabric-work-*.service` ancestor from
kernel cgroup placement and retains that ancestor's no-follow directory FD and
identity. Its actual aggregate memory limit must be at most 6 GiB with no swap;
high, CPU and task limits remain those of the registered R3 envelope. It creates
one new descendant exclusively and retains its descriptor. This descendant is
bounded to 4,000,000,000 maximum/3,500,000,000 high bytes (kernel page rounding),
CPU 200%, 512 tasks and no swap. Before controller delegation its only process
must be the fresh supervisor. Its `fabric-work-browser-controller-<random>` name
preserves existing helper syntax; authority comes from actual ancestor identity,
exclusive creation, retained descriptors and verified placement, not that name.
The existing `enter_group.py` exec wrapper performs placement; no threaded
parent uses `preexec_fn`. Nested delegation must use the same inherited
controllers and leave the original aggregate cap intact.

R3 additionally supplies its already registered, empty 1 GiB/850 MiB browser
budget with its retained no-follow descriptor, identity and actual exclusive
creation observation. CPU 200%, 512 tasks and no swap remain enforced there.
The new 4 GB controller domain is nested beneath that budget and inherits its
stronger 1 GiB effective aggregate bound; the inner 4 GB value is never described
as the effective limit. Both ancestors, actual limits and placement are retained.
Changing or substituting the supplied budget must refuse before launch. No
browser process may move to the old sibling budget outside its owned domain.

One private inherited SOCK_SEQPACKET pair carries bounded JSON ready/stop/closed
messages, each at most 8 KiB. Ready means the supervisor has actually acquired
and bound the driver subgroup/identity. It does not mean WebDriver is ready;
the bridge still probes its actual `/status`. Startup, EOF, malformed messages,
driver exit and the run's original absolute monotonic deadline enter the same
bounded cleanup. The supervisor's ready and cleanup receipts contain no tokens,
cookies or response bodies. The parent bounds startup at 10 seconds and normal
shutdown at 20 seconds and the caller's shutdown-phase deadline, whichever is
earlier, without extending the R3 deadline. The stop packet may only tighten the
original absolute deadline; both retained parent records use that tighter bound.
After expiry, owned-domain kill/reap attempts are failed cleanup, never credited
as completion of the expired phase.

Only a clean supervisor exit plus its separate populated-zero, exact child
absence and own-child ECHILD observations can establish browser cleanup.
The parent independently rechecks the retained domain identity and population.
If the supervisor dies or cannot publish complete cleanup, the parent kills
only its held owned descendant through cgroup.kill, reaps its exact supervisor,
retains scratch and fails the campaign. This fallback is not a browser-only
cleanup success. R3 must stop all other campaign children and close its root
owned wait domain before checkpoint/removal; populated zero alone cannot prove
that adopted zombies were reaped.

Register separate source and delegated native controls before execution. Native
controls cover normal driver/descendant cleanup in both the direct and preserved
1 GiB budget shapes, startup refusal, supervisor death before ready and death
during cleanup in the nested shape, plus wrong/changed ancestor refusals with
no launch or descriptor leak: seven controls total. An independent fixture guardian
owns the complete test wait domain and verifies exact descendant absence and
ECHILD even when the supervisor cannot complete. Retain failures and resource
receipts. Existing thirteen source controls and four native cleanup cases must
retain their exact outcomes at the resulting source revision; their historical
receipts remain bound to their original revisions.

Harness-only deterministic `before-ready` and `during-cleanup` fault points
publish a bounded PID/start marker and SIGSTOP the supervisor itself. The
independent fixture guardian authenticates that identity with its own pidfd and
kills it. The second point follows subgroup stop and precedes late-child
adoption draining, exercising the distinction between kernel population and
reaping. Ordinary bridge callers select no fault point.

This registration does not change product authentication, package bytes,
session expiry rules, polling continuity, R3 deadlines or acceptance gates.
```

## tools/ui/browser_supervisor.py

```python
"""Isolated browser wait domain; failed supervision fails the whole campaign."""
import argparse
import json
import os
from pathlib import Path
import select
import signal
import socket
import subprocess
import sys
import time
import uuid

HERE = Path(__file__).resolve().parent
sys.path.insert(0, str(HERE))
import live_browser_check as browser

MAX_MESSAGE = 8192


def require(value, reason):
    if not value:
        raise RuntimeError('browser-supervisor-' + reason)


def send(control, value):
    raw = json.dumps(value, sort_keys=True).encode()
    require(len(raw) <= MAX_MESSAGE and control.send(raw) == len(raw), 'message')


def receive(control, deadline):
    require(select.select([control], [], [], max(0, deadline - time.monotonic()))[0], 'deadline')
    raw = control.recv(MAX_MESSAGE + 1)
    require(0 < len(raw) <= MAX_MESSAGE, 'message')
    value = json.loads(raw)
    require(type(value) is dict, 'message')
    return value


def original_service():
    current = browser.cgroups.current()
    service = next((path for path in (current, *current.parents)
                    if path.name.startswith('fabric-work-') and path.name.endswith('.service')), None)
    require(service is not None and current.is_relative_to(service), 'ancestor')
    maximum = (service / 'memory.max').read_text().strip()
    require(maximum != 'max' and 0 < int(maximum) <= 6 * 2**30
            and (service / 'memory.swap.max').read_text().strip() == '0', 'aggregate')
    require({'memory', 'cpu', 'pids', 'io'} <= set((service / 'cgroup.subtree_control').read_text().split()), 'delegation')
    return browser.browser_hold_directory(service)


def budget_limits(record):
    browser.browser_directory(record)
    values = {key: (record['path'] / key).read_text().strip() for key in
              ('memory.max', 'memory.high', 'memory.swap.max', 'pids.max', 'cpu.max')}
    require(0 < int(values['memory.high']) <= 850 * 2**20
            and int(values['memory.high']) <= int(values['memory.max']) <= 2**30
            and values['memory.swap.max'] == '0' and values['pids.max'] == '512'
            and values['cpu.max'] == '200000 100000', 'budget')
    return values


class BrowserSupervisor:
    """Owns one exclusively created domain and its actual supervisor Popen."""
    def __init__(self, command, environment, log, deadline, out, *, fault=None, browser_parent=None):
        self.deadline, self.out = deadline, Path(out)
        self.process = self.control = self.domain = self.service = None
        self.budget = None
        self.closed = False
        self.cleanup_confirmed = False
        self.receipt = {'state': 'starting', 'cleanup_confirmed': False}
        require(deadline > time.monotonic(), 'deadline')
        require(fault in (None, 'before-ready', 'during-cleanup'), 'fault')
        require(self.out.is_absolute() and not self.out.exists()
                and self.out.parent.resolve().is_relative_to(browser.DATA / 'results'), 'output')
        self.out.mkdir(mode=0o700)
        try:
            self.service = original_service()
            domain_parent = self.service['path']
            if browser_parent is not None:
                browser.browser_directory(browser_parent)
                require(browser_parent.get('exclusive') is True
                        and browser_parent['path'] != self.service['path']
                        and browser_parent['path'].is_relative_to(self.service['path']), 'budget-ancestor')
                self.budget = dict(browser_parent, fd=os.dup(browser_parent['fd']))
                self.budget['limits'] = budget_limits(self.budget)
                require(not (self.budget['path'] / 'cgroup.procs').read_text().strip()
                        and 'populated 0' in (self.budget['path'] / 'cgroup.events').read_text().splitlines(), 'budget-empty')
                (self.budget['path'] / 'cgroup.subtree_control').write_text('+memory +cpu +pids +io')
                domain_parent = self.budget['path']
                self.receipt['inherited_browser_budget'] = dict(path=str(domain_parent),
                    dev=self.budget['dev'], ino=self.budget['ino'], limits=self.budget['limits'])
            path, _ = browser.cgroups.subgroup(domain_parent,
                'fabric-work-browser-controller-' + uuid.uuid4().hex, 4000000000, 3500000000, 512, 2)
            self.domain = browser.browser_hold_directory(path)
            self.domain['exclusive'] = True
            self.control, child = socket.socketpair(socket.AF_UNIX, socket.SOCK_SEQPACKET | socket.SOCK_CLOEXEC)
            invocation = [sys.executable, '-B', str(browser.ROOT / 'tools/bench/labs/completion/enter_group.py'),
                          str(path), sys.executable, '-B', str(Path(__file__).resolve()),
                          '--control-fd', str(child.fileno()), '--service-fd', str(self.service['fd']),
                          '--domain-fd', str(self.domain['fd']), '--deadline', repr(deadline),
                          *(['--budget-fd', str(self.budget['fd'])] if self.budget else []),
                          '--out', str(self.out), *(['--fault', fault] if fault else []), '--', *command]
            try:
                self.process = subprocess.Popen(invocation, env=environment, stdout=log, stderr=subprocess.STDOUT,
                    pass_fds=(child.fileno(), self.service['fd'], self.domain['fd'],
                              *([self.budget['fd']] if self.budget else [])))
            finally:
                child.close()
            self.pidfd = os.pidfd_open(self.process.pid)
            self.start_ticks = browser.browser_pid(self.process.pid)[0]
            self.receipt['supervisor'] = dict(pid=self.process.pid, start_ticks=self.start_ticks)
            ready = receive(self.control, min(deadline, time.monotonic() + 10))
            require(ready.get('kind') == 'ready' and ready.get('supervisor_pid') == self.process.pid
                    and ready.get('domain') == str(path) and ready.get('own_domain_acquired') is True, 'ready')
            browser.browser_directory(self.service)
            browser.browser_directory(self.domain)
            if self.budget is not None:
                require(budget_limits(self.budget) == self.budget['limits'] and path.parent == self.budget['path'], 'budget-changed')
            require(browser.browser_pidfd(self.pidfd) == self.process.pid
                    and browser.browser_pid(self.process.pid)[0] == self.start_ticks
                    and browser.cgroups.ROOT / next(row[3:] for row in
                        (Path('/proc') / str(self.process.pid) / 'cgroup').read_text().splitlines()
                        if row.startswith('0::')).lstrip('/') == path / 'supervisor', 'placement')
            self.receipt.update(state='ready', ready=ready)
        except BaseException:
            self._fallback()
            try: self._archive()
            finally: self._release()
            raise

    @property
    def pid(self):
        return self.process.pid

    def poll(self):
        return self.process.poll()

    def _archive(self):
        if self.out.exists():
            (self.out / 'parent-receipt.json').write_text(json.dumps(self.receipt, indent=2) + '\n')

    def _fallback(self, deadline=None):
        self.receipt['state'] = 'unconfirmed-whole-campaign-stop-required'
        try:
            if self.domain is not None:
                browser.browser_directory(self.service)
                browser.browser_directory(self.domain)
                descriptor = os.open('cgroup.kill', os.O_WRONLY | os.O_NOFOLLOW, dir_fd=self.domain['fd'])
                try: os.write(descriptor, b'1')
                finally: os.close(descriptor)
            if self.process is not None:
                self.process.wait(timeout=min(5, max(0, min(self.deadline, deadline if deadline is not None else self.deadline) - time.monotonic())))
        except BaseException as error:
            self.receipt['fallback_error'] = type(error).__name__ + ': ' + str(error)

    def _release(self):
        if self.control is not None:
            self.control.close()
            self.control = None
        for name in ('domain', 'budget', 'service'):
            record = getattr(self, name)
            if record is not None and record.get('fd') is not None:
                os.close(record['fd'])
                record['fd'] = None
        if getattr(self, 'pidfd', None) is not None:
            os.close(self.pidfd)
            self.pidfd = None

    def close(self, *, deadline=None):
        if self.closed:
            require(self.cleanup_confirmed, 'unconfirmed')
            return
        self.closed = True
        phase_end = min(self.deadline, time.monotonic() + 20, deadline if deadline is not None else self.deadline)
        try:
            require(time.monotonic() < phase_end, 'deadline')
            send(self.control, {'kind': 'stop', 'deadline_monotonic_ns': int(phase_end * 1e9)})
            answer = receive(self.control, phase_end)
            require(answer.get('kind') == 'closed' and answer.get('own_children_empty') is True
                    and answer.get('known_children_absent') is True, 'cleanup')
            require(self.process.wait(timeout=max(0, phase_end - time.monotonic())) == 0, 'exit')
            browser.browser_directory(self.service)
            browser.browser_directory(self.domain)
            if self.budget is not None:
                require(budget_limits(self.budget) == self.budget['limits'], 'budget-changed')
            require('populated 0' in (self.domain['path'] / 'cgroup.events').read_text().splitlines()
                    and not (self.domain['path'] / 'cgroup.procs').read_text().strip()
                    and time.monotonic() <= phase_end, 'population')
            self.cleanup_confirmed = True
            self.receipt.update(state='closed', cleanup_confirmed=True, cleanup=answer)
        except BaseException:
            self.receipt['phase_expired'] = time.monotonic() >= phase_end
            self._fallback(phase_end)
            raise
        finally:
            try: self._archive()
            finally: self._release()


def supervise(args):
    control = socket.socket(fileno=args.control_fd)
    require(control.getsockopt(socket.SOL_SOCKET, socket.SO_TYPE) == socket.SOCK_SEQPACKET, 'socket')
    current = browser.cgroups.current()
    domain = browser.browser_hold_directory(current)
    service = original_service()
    for actual, descriptor in ((domain, args.domain_fd), (service, args.service_fd)):
        held = os.fstat(descriptor)
        require((held.st_dev, held.st_ino) == (actual['dev'], actual['ino']), 'descriptor')
    budget = None
    if args.budget_fd is not None:
        budget = browser.browser_hold_directory(current.parent)
        held = os.fstat(args.budget_fd)
        require((held.st_dev, held.st_ino) == (budget['dev'], budget['ino']), 'budget-descriptor')
        budget_limits(budget)
    require(current.is_relative_to(service['path']) and current != service['path']
            and current.parent == (budget['path'] if budget is not None else service['path'])
            and current.name.startswith('fabric-work-browser-controller-')
            and (current / 'cgroup.procs').read_text().split() == [str(os.getpid())], 'exclusive-placement')
    # Descriptor identity and actual placement authorize this domain; its name is syntax only.
    parent, bindings = None, []
    log = None
    result = 1
    report = {'state': 'starting', 'own_children_empty': False, 'known_children_absent': False}
    def pause_fault(name):
        if args.fault == name:
            (args.out / ('fault-' + name + '.json')).write_text(json.dumps(
                dict(pid=os.getpid(), start_ticks=browser.browser_pid(os.getpid())[0], point=name)))
            os.kill(os.getpid(), signal.SIGSTOP)
    try:
        parent = browser.begin_browser_domain(current, args.deadline)
        log = (args.out / 'driver.log').open('xb')
        proc = browser.browser_group_launch(parent, bindings, 'webdriver', args.command, log, dict(os.environ))
        ready = dict(kind='ready', supervisor_pid=os.getpid(), domain=str(current),
                     own_domain_acquired=True, driver_pid=proc.pid,
                     driver_start_ticks=bindings[0]['group']['start_ticks'])
        pause_fault('before-ready')
        send(control, ready)
        report['ready'] = ready
        while True:
            require(time.monotonic() < args.deadline, 'deadline')
            require(proc.poll() is None, 'driver-exit')
            if select.select([control], [], [], min(.1, args.deadline - time.monotonic()))[0]:
                request = receive(control, args.deadline)
                stop_ns = request.get('deadline_monotonic_ns')
                require(set(request) == {'kind', 'deadline_monotonic_ns'} and request['kind'] == 'stop'
                        and type(stop_ns) is int and time.monotonic_ns() < stop_ns <= int(args.deadline * 1e9), 'control')
                parent['deadline_monotonic_ns'] = stop_ns
                for binding in bindings:
                    binding['parent']['deadline_monotonic_ns'] = stop_ns
                break
        result = 0
    except BaseException as error:
        report['error'] = type(error).__name__ + ': ' + str(error)
    finally:
        try:
            if parent is not None:
                browser.stop_browser_groups(parent, bindings)
                pause_fault('during-cleanup')
                browser.browser_reap_domain(parent, bindings)
                report['own_children_empty'] = parent.get('own_children_empty') is True
                report['known_children_absent'] = all(not (Path('/proc') / str(b['group']['pid'])).exists() for b in bindings)
                browser.end_browser_domain(parent, bindings)
            require(report['own_children_empty'] and report['known_children_absent'], 'cleanup')
            if result == 0:
                send(control, dict(kind='closed', own_children_empty=True, known_children_absent=True))
        except BaseException as error:
            report['cleanup_error'] = type(error).__name__ + ': ' + str(error)
            result = 1
        if log is not None:
            log.close()
        report.update(state='closed' if result == 0 else 'failed', exit=result)
        (args.out / 'supervisor-receipt.json').write_text(json.dumps(report, indent=2) + '\n')
        control.close()
        os.close(domain['fd'])
        os.close(service['fd'])
        if budget is not None: os.close(budget['fd'])
    return result


if __name__ == '__main__':
    parser = argparse.ArgumentParser(description=__doc__)
    for option in ('control-fd', 'service-fd', 'domain-fd'):
        parser.add_argument('--' + option, type=int, required=True)
    parser.add_argument('--deadline', type=float, required=True)
    parser.add_argument('--budget-fd', type=int)
    parser.add_argument('--out', type=Path, required=True)
    parser.add_argument('--fault', choices=('before-ready', 'during-cleanup'))
    parser.add_argument('command', nargs=argparse.REMAINDER)
    arguments = parser.parse_args()
    if arguments.command[:1] == ['--']:
        arguments.command.pop(0)
    raise SystemExit(supervise(arguments))
```

## tools/ui/browser_supervisor_native.py

```python
"""Delegated supervisor lifecycle controls with an independent child guardian."""
import argparse
import ctypes
import json
import os
from pathlib import Path
import shutil
import signal
import subprocess
import sys
import tempfile
import threading
import time

import browser_supervisor as supervisor
from browser_cleanup_native import observed, wait_for

DRIVER = r'''
import os, signal, sys, time
from pathlib import Path
root, mode = Path(sys.argv[1]), sys.argv[2]
end = time.monotonic() + 120
while not (root / 'go').exists():
    if time.monotonic() >= end: os._exit(2)
    time.sleep(.01)
child = os.fork()
if child == 0:
    os.setsid()
    signal.signal(signal.SIGTERM, signal.SIG_IGN)
    temporary = root / 'subject.tmp'
    temporary.write_text(str(os.getpid())); temporary.replace(root / 'subject')
    if mode == 'zombie': os._exit(17)
    while time.monotonic() < end: time.sleep(.02)
    os._exit(0)
while time.monotonic() < end: time.sleep(.02)
'''


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--out', type=Path, required=True)
    args = parser.parse_args()
    browser = supervisor.browser
    limits = browser.require_limits()
    subprocess.run(['systemctl', '--user', 'set-property', '--runtime', limits.name,
                    'MemoryHigh=5G', 'MemoryMax=6G', 'MemorySwapMax=0', 'CPUQuota=200%', 'TasksMax=1536'], check=True, timeout=15)
    require = supervisor.require
    require(not args.out.exists() and args.out.parent.resolve().is_relative_to(browser.DATA / 'results'), 'fixture-output')
    args.out.mkdir(mode=0o700)
    root = Path(tempfile.mkdtemp(prefix='browser-supervisor-native-', dir=os.environ['FABRIC_SCRATCH_ROOT']))
    try:
        os.waitid(os.P_ALL, 0, os.WEXITED | os.WNOHANG | os.WNOWAIT | 0x40000000)
    except ChildProcessError:
        pass
    else:
        raise RuntimeError('guardian starts with foreign children')
    libc, previous = ctypes.CDLL(None), ctypes.c_int()
    require(libc.prctl(37, ctypes.byref(previous), 0, 0, 0) == 0
            and libc.prctl(36, 1, 0, 0, 0) == 0, 'fixture-subreaper')
    browser.cgroups.delegate()
    browser.cgroups.set_limits(limits / 'supervisor', 6 * 2**30, 5 * 2**30, 1536, 2)
    parent = browser.browser_hold_directory(limits)
    parent.update(namespaces=browser.browser_namespaces(), deadline_monotonic_ns=time.monotonic_ns() + 240 * 10**9)
    report = dict(classification='native supervisor lifecycle only; no browser or package acceptance', exit=1, cases=[])
    all_empty = False
    try:
        for mode in ('direct', 'normal', 'refusal', 'before-ready', 'during-cleanup'):
            cell = root / mode
            cell.mkdir(mode=0o700)
            script = cell / 'driver.py'
            script.write_text(DRIVER)
            command = ['/nonexistent/fabric-owned-driver'] if mode == 'refusal' else [sys.executable, '-B', str(script), str(cell), 'normal' if mode in ('normal', 'direct') else 'zombie']
            instance = supervisor.BrowserSupervisor.__new__(supervisor.BrowserSupervisor)
            errors, guardians = [], []
            held = worker = None
            row = dict(case=mode, exit=1)
            report['cases'].append(row)
            log = (args.out / (mode + '.log')).open('xb')
            budget = None
            if mode != 'direct':
                budget_path, _ = browser.cgroups.subgroup(limits, 'native-browser-budget-' + mode,
                    2**30, 850 * 2**20, 512, 2)
                budget = browser.browser_hold_directory(budget_path)
                budget['exclusive'] = True
                row['budget_limits'] = supervisor.budget_limits(budget)
            def initialize():
                try:
                    instance.__init__(command, dict(os.environ), log, parent['deadline_monotonic_ns'] / 1e9,
                        args.out / (mode + '-supervisor'), fault=mode if mode in ('before-ready', 'during-cleanup') else None,
                        browser_parent=budget)
                except BaseException as error:
                    errors.append(type(error).__name__ + ': ' + str(error))
            def close():
                try: instance.close(deadline=time.monotonic() + 20)
                except BaseException as error: errors.append(type(error).__name__ + ': ' + str(error))
            def capture(pid):
                before = observed(pid)
                descriptor = os.pidfd_open(pid)
                require(observed(pid)['start_ticks'] == before['start_ticks'], 'guardian-identity')
                guardians.append((pid, before['start_ticks'], descriptor))
                row.setdefault('original_processes', []).append(before)
                return descriptor
            try:
                if mode == 'before-ready':
                    worker = threading.Thread(target=initialize)
                    worker.start()
                    marker = args.out / (mode + '-supervisor/fault-before-ready.json')
                    wait_for(marker.exists)
                    require(json.loads(marker.read_text())['pid'] == instance.process.pid, 'fixture-marker')
                else:
                    initialize()
                    if mode == 'refusal' and not errors:
                        wait_for(lambda: instance.poll() is not None)
                        close()
                require(instance.domain is not None, 'fixture-domain')
                held = browser.browser_hold_directory(instance.domain['path'])
                require((held['dev'], held['ino']) == (instance.domain['dev'], instance.domain['ino']), 'guardian-directory')
                if mode != 'refusal':
                    manager_fd = capture(instance.process.pid)
                    (cell / 'go').write_text('fork only after supervisor binding\n')
                    wait_for(lambda: (cell / 'subject').exists())
                    child = int((cell / 'subject').read_text())
                    capture(child)
                    if mode not in ('normal', 'direct'):
                        wait_for(lambda: observed(child)['state'] == 'Z')
                        require(str(child) not in (held['path'] / 'cgroup.procs').read_text().split(), 'fixture-zombie')
                    if mode == 'during-cleanup':
                        worker = threading.Thread(target=close)
                        worker.start()
                        marker = args.out / (mode + '-supervisor/fault-during-cleanup.json')
                        wait_for(marker.exists)
                        require(json.loads(marker.read_text())['pid'] == instance.process.pid, 'fixture-marker')
                    if mode in ('before-ready', 'during-cleanup'):
                        wait_for(lambda: observed(instance.process.pid)['state'] == 'T')
                        signal.pidfd_send_signal(manager_fd, signal.SIGKILL)
                        worker.join(timeout=5)
                        require(not worker.is_alive() and errors and not instance.cleanup_confirmed, 'fixture-refusal')
                    else:
                        close()
                        require(not errors and instance.cleanup_confirmed, 'fixture-positive')
                else:
                    require(errors and not instance.cleanup_confirmed, 'fixture-startup-refusal')
                row['observed_errors'] = list(errors)
                row['browser_cleanup_confirmed'] = instance.cleanup_confirmed
            finally:
                guardian_errors = []
                try:
                    if held is None and getattr(instance, 'domain', None) is not None:
                        held = browser.browser_hold_directory(instance.domain['path'])
                    if held is not None:
                        browser.browser_directory(held)
                        descriptor = os.open('cgroup.kill', os.O_WRONLY | os.O_NOFOLLOW, dir_fd=held['fd'])
                        try: os.write(descriptor, b'1')
                        finally: os.close(descriptor)
                    if worker is not None:
                        worker.join(timeout=5)
                        require(not worker.is_alive(), 'guardian-worker')
                    if getattr(instance, 'process', None) is not None:
                        instance.process.wait(timeout=5)
                    if held is not None:
                        browser.browser_reap_domain(parent, [{'group': held}])
                        row['population'] = (held['path'] / 'cgroup.events').read_text()
                        require('populated 0' in row['population'].splitlines(), 'guardian-population')
                        row['guardian_late_reaped'] = held.get('late_reaped', [])
                    require(parent.get('own_children_empty') is True, 'guardian-wait-domain')
                    require(all(not (Path('/proc') / str(pid)).exists() for pid, _, _ in guardians), 'guardian-absence')
                    row.update(guardian_own_children_empty=True, original_processes_absent=True)
                except BaseException as error:
                    guardian_errors.append(type(error).__name__ + ': ' + str(error))
                finally:
                    for _, _, descriptor in guardians: os.close(descriptor)
                    if held is not None: os.close(held['fd'])
                    if budget is not None: os.close(budget['fd'])
                    log.close()
                    row['guardian_errors'] = guardian_errors
                require(not guardian_errors, 'guardian-failed')
            row['exit'] = 0
        for defect in ('wrong-ancestor', 'changed-ancestor'):
            budget_path, _ = browser.cgroups.subgroup(limits, 'native-browser-budget-' + defect,
                2**30, 850 * 2**20, 512, 2)
            budget = browser.browser_hold_directory(budget_path)
            budget['exclusive'] = True
            supplied = dict(parent, exclusive=True) if defect == 'wrong-ancestor' else dict(budget, ino=budget['ino'] + 1)
            row = dict(case=defect, exit=1)
            report['cases'].append(row)
            before = set(os.listdir('/proc/self/fd'))
            instance = supervisor.BrowserSupervisor.__new__(supervisor.BrowserSupervisor)
            try:
                try:
                    instance.__init__([sys.executable, '-B', '-c', 'raise SystemExit(99)'], dict(os.environ), None,
                        parent['deadline_monotonic_ns'] / 1e9, args.out / defect, browser_parent=supplied)
                except RuntimeError as error:
                    require(str(error) == ('browser-supervisor-budget-ancestor' if defect == 'wrong-ancestor'
                                          else 'browser-group-identity'), 'fixture-refusal-diagnostic')
                    row['refusal'] = str(error)
                else:
                    raise RuntimeError('invalid browser ancestor admitted')
                require(instance.process is None and instance.domain is None, 'fixture-no-launch')
                require(set(os.listdir('/proc/self/fd')) == before, 'fixture-descriptor-leak')
                browser.browser_reap_domain(parent, [])
                require(parent['own_children_empty'], 'fixture-refusal-wait-domain')
                row.update(exit=0, no_launch=True, descriptor_set_unchanged=True, own_children_empty=True)
            finally:
                os.close(budget['fd'])
        all_empty = True
        report['exit'] = 0
    except BaseException as error:
        report['error'] = type(error).__name__ + ': ' + str(error)
    finally:
        if all_empty:
            if libc.prctl(36, previous.value, 0, 0, 0) != 0:
                report.update(exit=1, restore_error='fixture-subreaper-restore')
            else:
                shutil.rmtree(root)
        else:
            report['retained_failure_fixture'] = str(root)
        os.close(parent['fd'])
        (args.out / 'receipt.json').write_text(json.dumps(report, indent=2) + '\n')
    return report['exit']


if __name__ == '__main__':
    raise SystemExit(main())
```

