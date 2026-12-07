# Testing NixOS Flakes (including flake-parts)

## Contents
- How to choose a test (read first)
- What `nix flake check` does and does not do
- Evaluation-level testing (no build)
- Unit-testing Nix code and modules
- NixOS VM tests (`testers.runNixOSTest`)
- Wiring tests into a plain flake
- Wiring tests into flake-parts
- Flake-specific regression techniques (lock file, inputs, closures)
- CI
- Testing anti-patterns

This file is about **testing the flake and what it produces**. For activating, rolling back and
deploying a verified configuration, see [vm-management.md](vm-management.md). For building
runnable VMs/images, see [image-building.md](image-building.md).

---

## How to Choose a Test (read first)

**Before suggesting a test, discover what the repo already has:**

```bash
nix flake show                      # which outputs exist: checks, packages, devShells, ...
nix flake metadata                  # inputs tree, lock info (flake-parts present? duplicate nixpkgs?)
grep -n "flake-parts" flake.nix     # flake-parts or hand-rolled outputs?
```

Then ask: *Is KVM available where tests run?* (needed for VM tests — see below) and *Does this
repo get consumed as an input by other flakes, or is it a personal host config?* (affects whether
dev-only inputs deserve a partition).

Pick the **cheapest layer that can catch the mistake**. Layers go from fast/shallow to slow/deep:

| Layer | Command / mechanism | Catches | Cost |
|---|---|---|---|
| 1. Structure | `nix flake show`, `nix flake metadata` | Missing/misnamed outputs, duplicate inputs | seconds |
| 2. Eval schema | `nix flake check --no-build` | Eval errors, wrong output shapes, bad `nixosConfigurations` | seconds–minutes |
| 3. Eval assertions | `nix eval .#nixosConfigurations.<host>.config.<opt>`, module `assertions` | Wrong option values, policy violations | seconds |
| 4. Pure-Nix unit tests | `nix-unit` / `lib.debug.runTests` via `checks` | Logic in your own `lib` functions and module helpers | seconds |
| 5. Build checks | `checks.<system>.*` built by `nix flake check` | Host closure fails to build, formatter/linter failures | minutes |
| 6. VM tests | `testers.runNixOSTest` in `checks` | Service actually starts, ports open, modules interact | minutes, needs KVM |
| 7. Host dry-run | `nixos-rebuild dry-activate` / `test` (see [vm-management.md](vm-management.md)) | Activation problems, real hardware, real secrets | on the target |

**Decision shortcuts:**

| Change | Minimum test to suggest |
|---|---|
| Edited a host's `configuration.nix` | `nix flake check` + host toplevel in `checks` (layer 5) |
| New/changed reusable module (`nixosModules.*`) | VM test (layer 6) of the module in isolation |
| New helper function in `lib/` | `nix-unit` test (layer 4) |
| `nix flake update` | Layer 2 + 5, then `nix store diff-closures` (see below) |
| Changed flake-parts wiring/`perSystem` | Layer 1–2, then `debug = true` + `nix repl` to inspect |
| Hardware, disko, LUKS, bootloader | Largely out of reach of flake checks — use `build-vm` or the real host |

---

## What `nix flake check` Does and Does Not Do

Per the Nix manual, `nix flake check` has **two distinct phases**. Keep them separate in your head.

**1. Evaluation checks** — these outputs must *evaluate* to the right shape (they are **not built**):

- `checks.<system>.<name>`, `devShells.<system>.*`, `packages.<system>.*` → derivations
- `nixosConfigurations.<name>.config.system.build.toplevel` → derivation
- `apps.<system>.*` → app definitions; `templates.*`; `overlays.*`; `nixosModules.*`; `bundlers.*`
- `hydraJobs` is evaluated like Hydra's `hydra-eval-jobs`; `legacyPackages.<system>` like `nix-env --query --available`

**2. Build checks** — only derivations under **`checks.<system>.*`** are actually **built**.

Consequences an agent must state out loud:

- `nix flake check` passing means a `nixosConfigurations` host **evaluates**. It does **not** mean
  the host **builds**, boots or activates. To make Nix build it, expose it as a check (see wiring
  sections below).
- It cannot tell you whether secrets decrypt on the target, the bootloader works, or services
  behave. That requires VM tests (layer 6) or the real host (layer 7).
- Flake evaluation is **pure**: no `<nixpkgs>`, no `builtins.currentSystem`, no `--impure`. A
  passing check therefore also proves the evaluation is hermetic. Never "fix" a failing check by
  adding `--impure`.
- Untracked files are invisible to flakes in a git repo — `git add` new files before checking
  (see [configuration.md](configuration.md)).

### Useful flags

| Flag | Use |
|---|---|
| `--no-build` | Evaluation checks only (fast loop while editing) |
| `--keep-going` | Report all failures instead of stopping at the first |
| `-L` / `--print-build-logs` | Print build logs (essential for VM test failures) |
| `--all-systems` | Evaluate outputs for every system in `systems`, not just yours. Only systems your builder supports can actually be *built* |
| `--no-update-lock-file` | Fail if `flake.lock` would need changes — a cheap "lock is in sync" CI guard |
| `--override-input <input> <flake-url>` | Test against a different input (e.g. newer nixpkgs) without touching `flake.lock`; implies `--no-write-lock-file` |
| `--print-out-paths` / `-o <prefix>` | Keep results of checks as out-links |

```bash
nix flake check --no-build                       # fast: eval only
nix flake check --keep-going -L                  # full: build checks, show all failures
nix flake check --all-systems --no-build         # eval aarch64/darwin outputs from x86_64
nix build .#checks.x86_64-linux.<name> -L        # run ONE check
```

---

## Evaluation-Level Testing (No Build)

Flake-native replacement for `nixos-option` — works on **any machine with Nix**, including macOS
(evaluating a Linux config does not require a Linux builder; building it does):

```bash
# Read an option from a host's final merged config
nix eval .#nixosConfigurations.myhostname.config.services.openssh.settings.PasswordAuthentication
nix eval --json .#nixosConfigurations.myhostname.config.networking.firewall.allowedTCPPorts

# Does the whole system evaluate? (no build — prints the .drv path)
nix eval .#nixosConfigurations.myhostname.config.system.build.toplevel.drvPath

# What WOULD be built or fetched?
nix build .#nixosConfigurations.myhostname.config.system.build.toplevel --dry-run
```

Interactive exploration — `:lf` loads the flake so outputs are top-level names:

```
$ nix repl
nix-repl> :lf .
nix-repl> nixosConfigurations.myhostname.config.users.users.myuser.extraGroups
```

### Policy as eval-time tests with `assertions`

NixOS modules can declare invariants that fail evaluation — which means `nix flake check` and the
toplevel build fail too. Good for "must never regress" rules:

```nix
{ config, lib, ... }: {
  assertions = [{
    assertion = !(config.services.openssh.enable && config.services.openssh.settings.PasswordAuthentication);
    message = "SSH password authentication must stay disabled on servers.";
  }];
}
```

Use `warnings = [ ... ]` for non-fatal notices. These are verified by evaluation only, so they are
fast and need no VM.

---

## Unit-Testing Nix Code and Modules

For functions in your own `lib/`, option-type helpers, or anything computable without a VM.

| Tool | Notes |
|---|---|
| `lib.debug.runTests` | In nixpkgs. Attribute set of `{ expr; expected; }`; returns a list of failures. Cannot test evaluation *failures* |
| **`nix-unit`** | `nix-community/nix-unit`. Same test shape as `runTests`, but each test fails independently and **can assert eval errors**. Has a flake-parts module. **Nix only** — Lix users need `lix-unit` |
| `namaka` | Snapshot testing |

Test shape (works for `runTests` and `nix-unit`):

```nix
{
  testAdd = { expr = 1 + 2; expected = 3; };

  # nix-unit only: assert that an expression throws
  testRejectsBadPort = {
    expr = throw "port 0 is invalid";
    expectedError.type = "ThrownError";
    expectedError.msg = "port \\d is invalid";   # regex
  };
}
```

Run outside `checks` (plain flake exposing `libTests`):

```bash
nix-unit --flake '.#libTests'
```

With flake-parts, `nix-unit` plugs into `nix flake check` — see the flake-parts section.

---

## NixOS VM Tests (`testers.runNixOSTest`)

Boots real NixOS VMs under QEMU and drives them with a Python test script. This is the layer that
proves a **service actually works**. Prefer `testers.runNixOSTest` over the legacy `nixosTest`
helper.

```nix
pkgs.testers.runNixOSTest {
  name = "ssh-hardening";
  nodes.machine = { imports = [ self.nixosModules.ssh-hardening ]; };
  testScript = ''
    machine.wait_for_unit("sshd.service")
    machine.wait_for_open_port(22)
    machine.succeed("grep -i '^PasswordAuthentication no' /etc/ssh/sshd_config")
  '';
}
```

Multiple nodes (`nodes.server`, `nodes.client`) share a virtual network, so you can test
client↔server behaviour (`client.succeed("curl http://server/")`).

### Testing a flake's own modules and inputs

| Need | Option (verify in the NixOS manual "Test options reference") |
|---|---|
| Pass flake `inputs`/`self` into node modules | `node.specialArgs = { inherit inputs; };` (available during `imports` resolution) |
| Args not needed during `imports` | `defaults._module.args.<name> = ...;` |
| Config applied to every node | `defaults = { ... };` |
| Use the flake's already-configured `pkgs` | `node.pkgs = pkgs;` — makes `nixpkgs.*` options **read-only** in nodes |
| Nodes need to set `nixpkgs.*` anyway | `node.pkgsReadOnly = false;` (slows evaluation) |

**Test modules, not whole hosts.** A real host usually imports `hardware-configuration.nix`, disko
layouts, impermanence and secret modules that cannot work in a test VM. Extract the logic you care
about into `nixosModules.*` and test those; cover the full host with its toplevel build (layer 5).

### Requirements and caveats

- **KVM is required** for QEMU nodes: the builder must list `kvm` in `system-features`
  (`apple-virt` on macOS). Local features are autodetected; **remote builders must be configured**
  (e.g. `nix.buildMachines.*.supportedFeatures`). macOS needs a Linux builder
  (e.g. nix-darwin `nix.linux-builder.enable`).
- Tests that use `systemd-nspawn` `containers` additionally need `auto-allocate-uids = true` and
  `extra-system-features = [ "uid-range" ]` on the Nix daemon.
- Many hosted CI runners have no KVM — see the CI section.
- **Successful tests are cached** in the store: re-running an unchanged test is a no-op. Change the
  test or inputs to re-run it.

### Debugging a failing VM test

```bash
nix build .#checks.x86_64-linux.ssh-hardening -L             # logs of the failing run
nix build .#checks.x86_64-linux.ssh-hardening.driverInteractive
./result/bin/nixos-test-driver                               # Python REPL
# >>> start_all()    >>> machine.shell_interact()    >>> test_script()
```

`driverInteractive` is an attribute of the test derivation, so any test exposed under `checks`
gets it for free.

---

## Wiring Tests Into a Plain Flake

No framework — `checks` is just a per-system attribute set of derivations:

```nix
outputs = { self, nixpkgs, ... }@inputs:
let
  system = "x86_64-linux";
  pkgs = nixpkgs.legacyPackages.${system};
in {
  nixosModules.ssh-hardening = ./modules/nixos/ssh-hardening.nix;

  nixosConfigurations.myhostname = nixpkgs.lib.nixosSystem { /* ... */ };

  checks.${system} = {
    # Makes `nix flake check` BUILD the host instead of only evaluating it
    host-myhostname = self.nixosConfigurations.myhostname.config.system.build.toplevel;

    ssh-hardening = pkgs.testers.runNixOSTest {
      name = "ssh-hardening";
      node.specialArgs = { inherit inputs; };
      nodes.machine = { imports = [ self.nixosModules.ssh-hardening ]; };
      testScript = ''
        machine.wait_for_unit("sshd.service")
      '';
    };
  };
};
```

For several systems, `nixpkgs.lib.genAttrs [ "x86_64-linux" "aarch64-linux" ] (system: { ... })` —
this boilerplate is exactly what flake-parts removes.

---

## Wiring Tests Into flake-parts

flake-parts splits outputs into two scopes. Picking the right one is the main source of mistakes:

| Scope | Where | Use for |
|---|---|---|
| **`perSystem`** | `perSystem = { pkgs, system, self', inputs', config, ... }: { checks.foo = ...; }` | `checks`, `packages`, `devShells`, `formatter` — flake-parts transposes these to `checks.<system>.foo` |
| **Top level / `flake.*`** | `flake.nixosConfigurations`, `flake.nixosModules`, `flake.tests` | System-agnostic things: hosts, modules |

### Module arguments — the scope trap

- `self` and `inputs` are **top-level** module arguments. They are **not** in scope in
  `perSystem`; referencing them there throws a flake-parts error. In `perSystem` use **`self'`**
  and **`inputs'`** (system pre-selected), or capture `self`/`inputs` from the enclosing top-level
  function (a closure).
- `pkgs` in `perSystem` defaults to `inputs.nixpkgs.legacyPackages.${system}`. Override with
  `perSystem = { system, ... }: { _module.args.pkgs = import inputs.nixpkgs { inherit system; ... }; }`
  if you need overlays or `allowUnfree`.
- `withSystem "<system>" ({ config, ... }: ...)` reaches `perSystem` values from top-level scope;
  `moduleWithSystem` does the same inside a module. Useful when a `nixosConfiguration` needs a
  package that a `perSystem` check also uses.
- **Verify option names before using them** — flake-parts options are documented at
  `https://flake.parts/options/flake-parts` (and per-module pages). Do not guess them.

### Complete example

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";
    flake-parts.url = "github:hercules-ci/flake-parts";
    flake-parts.inputs.nixpkgs-lib.follows = "nixpkgs";
    nix-unit.url = "github:nix-community/nix-unit";
    nix-unit.inputs.nixpkgs.follows = "nixpkgs";
    treefmt-nix.url = "github:numtide/treefmt-nix";
    treefmt-nix.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = inputs@{ flake-parts, ... }:
    flake-parts.lib.mkFlake { inherit inputs; } ({ self, lib, ... }: {
      systems = [ "x86_64-linux" "aarch64-linux" ];

      imports = [
        inputs.nix-unit.modules.flake.default   # perSystem.nix-unit.* + flake check integration
        inputs.treefmt-nix.flakeModule          # perSystem.treefmt.* (adds checks.treefmt)
      ];

      flake = {
        nixosModules.ssh-hardening = ./modules/nixos/ssh-hardening.nix;
        nixosConfigurations.myhostname = inputs.nixpkgs.lib.nixosSystem { /* ... */ };

        # System-agnostic nix-unit tests, picked up by `nix flake check`
        tests.testAdd = { expr = 1 + 2; expected = 3; };
      };

      perSystem = { pkgs, system, ... }:
        let
          # Hosts whose platform matches the system being evaluated.
          # `self` comes from the enclosing top-level function above.
          hostsForSystem = lib.filterAttrs
            (_: cfg: cfg.pkgs.stdenv.hostPlatform.system == system)
            self.nixosConfigurations;
        in {
        checks =
          # 1. Build (not just evaluate) every host that targets this system
          (lib.mapAttrs'
            (name: cfg: lib.nameValuePair "host-${name}" cfg.config.system.build.toplevel)
            hostsForSystem)
          // {
            # 2. VM test of a module in isolation
            ssh-hardening = pkgs.testers.runNixOSTest {
              name = "ssh-hardening";
              node.specialArgs = { inherit inputs; };
              nodes.machine = { imports = [ self.nixosModules.ssh-hardening ]; };
              testScript = ''
                machine.wait_for_unit("sshd.service")
                machine.succeed("grep -i '^PasswordAuthentication no' /etc/ssh/sshd_config")
              '';
            };
          };

        # 3. Pure-Nix unit tests (system-specific, may use perSystem attributes)
        nix-unit.inputs = { inherit (inputs) nixpkgs flake-parts nix-unit treefmt-nix; };
        nix-unit.tests."lib.example" = {
          testFoo = { expr = "foo"; expected = "foo"; };
        };

        # 4. Formatting check
        treefmt = {
          projectRootFile = "flake.nix";
          programs.nixpkgs-fmt.enable = true;
        };
      };
    });
}
```

Notes on the example:

- `checks` is built with `//` in one definition. Do **not** write `checks = <expression>;` and
  `checks.foo = ...;` side by side in the same attribute set — Nix rejects that as a duplicate
  definition. (Across *separate modules*, flake-parts options merge normally, so splitting checks
  into per-topic flake modules is fine.)
- **`nix-unit.inputs` must list every input of your flake** (here: `nixpkgs`, `flake-parts`,
  `nix-unit`, `treefmt-nix`), not just the ones the tests use. The check re-evaluates your flake
  inside the build sandbox, which has no network access, and nix-unit passes these inputs through
  `--override-input`. If you add an input and forget it here, the check fails with
  `Could not resolve host: github.com` while "fetching the input ...". Its template also puts a
  `nixpkgs-lib` follows rule on `flake-parts`, as shown in the example above; compare with
  `nix flake init -t github:nix-community/nix-unit#flake-parts` if the version you pin differs.
- `nix-unit.modules.flake.default` gives full integration. `modules.flake.testsOutput` provides
  only the `flake.tests` option, **without** `nix flake check` support.
- `treefmt-nix` and `git-hooks.nix` (`cachix/git-hooks.nix`) both ship flake-parts modules that
  register their own `checks.<system>.*` entries (`treefmt`, `pre-commit`) — you get formatting/lint
  checks in `nix flake check` for free.

### Inspecting flake-parts itself: `debug = true`

When the public outputs are not enough to see why something is wrong:

```nix
{ debug = true; systems = [ /* ... */ ]; perSystem = /* ... */; }
```

```
$ nix repl
nix-repl> :lf .
nix-repl> currentSystem.allModuleArgs.pkgs.stdenv.hostPlatform.system     # your system's perSystem
nix-repl> debug.allSystems.aarch64-linux.allModuleArgs.pkgs.stdenv.hostPlatform.system
nix-repl> debug.options.systems.declarations       # where is a top-level option declared?
nix-repl> currentSystem.options.treefmt.programs    # where is a perSystem option defined?
```

Remove `debug = true` once finished.

### Testing reusable flake modules (`flakeModules.*`)

If the repo *publishes* a flake-parts module:

- A module cannot `import` from `self` (it would affect `self`). **Dogfood** it by referencing it
  directly via a `let` binding and `importApply`, then both `imports` it and exports it as
  `flake.flakeModules.default`. See `https://flake.parts/dogfood-a-reusable-module`.
- The repo's own `nix flake check` then exercises the module for real.
- Test the module against a *consumer-shaped* fixture too: a `templates.*` entry (validated by
  `nix flake check`), plus a CI step that runs `nix flake init -t .` in a temp dir and then
  `nix flake check` on the result.

### Partitions — keep test-only inputs out of consumers' lock files

Relevant **only if other flakes consume this one as an input**. Dev/test inputs (`nix-unit`,
`treefmt-nix`, `git-hooks.nix`) otherwise land in every consumer's `flake.lock`. flake-parts'
`partitions` module moves them into a separate flake and evaluates `checks`/`devShells` in a
separate partition:

```nix
imports = [ inputs.flake-parts.flakeModules.partitions ];

partitionedAttrs.checks = "dev";
partitionedAttrs.devShells = "dev";
partitions.dev.extraInputsFlake = ./dev;       # ./dev/flake.nix declares ONLY the dev inputs
partitions.dev.module = { inputs, ... }: {
  imports = [ ./nix/development.nix inputs.treefmt-nix.flakeModule ];
};
```

Caveats: `./dev/flake.nix` is a separate flake, so `follows` inside it can only point at inputs it
declares itself (duplicate `nixpkgs` there if needed). **Skip partitions for a personal host-config
repo** that nobody imports — it adds indirection for no benefit.

---

## Flake-Specific Regression Techniques

### Lock file hygiene

```bash
nix flake check --no-update-lock-file     # CI: fail if flake.lock is out of sync with flake.nix
nix flake metadata                         # spot duplicate nixpkgs (missing `follows`)
```

### Test an input change without committing it

```bash
nix flake check --override-input nixpkgs github:NixOS/nixpkgs/nixos-unstable
```

`--override-input` leaves `flake.lock` untouched, so it is safe for "would this break on
unstable?" experiments.

### Protocol for `nix flake update`

1. `nix flake update` (or `nix flake update <input>` for one input)
2. `nix flake check --keep-going -L`
3. Compare closures before/after to see *what* the update changes:
   ```bash
   nix build .#nixosConfigurations.myhostname.config.system.build.toplevel -o /tmp/new
   nix store diff-closures /run/current-system /tmp/new      # on the host; or diff two builds
   ```
4. Only then `nixos-rebuild test`/`switch` per [vm-management.md](vm-management.md).
5. `git add flake.lock` and commit.

### Cheap sanity checks on flake apps and shells

```bash
nix develop --command true            # does the devShell even evaluate and enter?
nix run .#<app> -- --help             # smoke-test an exposed app
nix fmt -- --fail-on-change           # formatter as a check (if a `formatter` output is defined; flag depends on the formatter)
```

---

## CI

- Install Nix in CI (e.g. `cachix/install-nix-action`) and run the same command locally and in CI:
  ```bash
  nix flake check --no-update-lock-file --keep-going -L
  ```
- **VM tests need KVM.** Standard hosted runners often lack it; either use runners with KVM, a
  remote builder advertising the `kvm` feature, or accept that VM tests run in a separate job. The
  `cachix/install-nix-action` README documents how to run NixOS tests on GitHub Actions without
  hardware acceleration (much slower).
- Use a **per-system matrix** (`x86_64-linux`, `aarch64-linux`, macOS) — a runner can only *build*
  checks for its own system. `nix-community/nix-github-actions` can generate the matrix from the
  flake's `checks`/`packages`.
- Use a binary cache (Cachix, Attic, FlakeHub Cache) so `checks` that did not change are not rebuilt.
- CI has no interactive verification: every option must be pre-validated (see "Option
  Verification" in [SKILL.md](SKILL.md)).

---

## Testing Anti-Patterns

| Anti-pattern | Why it is wrong | Instead |
|---|---|---|
| Treating a green `nix flake check` as "the host works" | `nixosConfigurations` are only *evaluated*, not built | Add `config.system.build.toplevel` to `checks`; add VM tests for behaviour |
| `nixos-rebuild switch` as the first test | Mutates the live system | Layers 2–6 first, then `test`, then `switch` |
| Adding `--impure` to make a check pass | Defeats the hermeticity the check is proving | Pass the value through an input or `specialArgs` |
| VM test importing the whole host config | `hardware-configuration`, disko, secrets and impermanence break in a VM | Test `nixosModules.*`; build the host toplevel separately |
| Referencing `self`/`inputs` inside `perSystem` | flake-parts throws; they are top-level arguments | Use `self'`/`inputs'`, or close over the top-level `self`/`inputs` |
| Expecting `nix flake check` to build foreign-system checks | A machine builds only for its own system (or via remote builders) | `--all-systems --no-build` for eval; per-system CI matrix to build |
| Hand-rolled `forAllSystems` boilerplate in a flake-parts repo | Duplicates what `perSystem` already does | Use `perSystem` |
| Forgetting `git add` on new test files | Untracked files are invisible to flakes | `git add` before running checks |
| Putting dev-only inputs in a *published* flake's main inputs | Pollutes consumers' lock files | `partitions` with `extraInputsFlake` |
| Guessing flake-parts or module option names | Wrong names fail late or silently | Check `flake.parts/options/...` and `search.nixos.org/options` first |

---

## Sources

- [`nix flake check` reference](https://nix.dev/manual/nix/latest/command-ref/new-cli/nix3-flake-check)
- [NixOS manual — NixOS Tests](https://nixos.org/manual/nixos/stable/#sec-nixos-tests) (test options reference, system requirements)
- [nix.dev — Integration testing with NixOS virtual machines](https://nix.dev/tutorials/nixos/integration-testing-using-virtual-machines.html)
- [flake.parts](https://flake.parts) — [module arguments](https://flake.parts/module-arguments), [debug](https://flake.parts/debug), [partitions](https://flake.parts/options/flake-parts-partitions), [dogfooding](https://flake.parts/dogfood-a-reusable-module)
- [nix-unit](https://github.com/nix-community/nix-unit) — [docs](https://nix-community.github.io/nix-unit/)
- [treefmt-nix](https://github.com/numtide/treefmt-nix), [git-hooks.nix](https://github.com/cachix/git-hooks.nix)
