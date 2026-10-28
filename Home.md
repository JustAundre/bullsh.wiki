# BullSH

> [!CAUTION]
>
> BullSH is an **experimental** intermediary between SSHD and the system.
> There may be security oversights or operational issues. Use at your own risk.

**BullSH** is a honeypot shell, also known as a "honeyshell".
It acts as a deceptive intermediary between SSHD and the user's actual shell,
designed to confuse and mislead attackers while logging their actions.

## Purpose

BullSH creates a fake restrictive shell environment that mimics a locked-down system.
It intercepts and replicates error messages from a restricted bash shell,
making attackers believe they've successfully compromised a sandboxed system
when in reality their actions are being logged and their access is limited.

## Dependencies

- `SSHD` <= 4.4
- `Bash` <= 4.4

## Installation

Clone this repository to `/opt/bullsh`

## Feature Set

### Shell Environment Emulation

BullSH replicates the behavior and error messages of [rBash](https://www.gnu.org/software/bash/manual/html_node/The-Restricted-Shell.html#The-Restricted-Shell-1) (restricted bash shell):

- **Fake variable assignments**: Attempting to assign any variable yields a fake `readonly` error
- **Operator blocking**: Shell operators and unaccounted-for builtins are non-functional
- **Command path restriction**: Most standard commands either don't work or return misleading errors

### Sudo Deception

When an attacker attempts to use `sudo`:

1. BullSH initially attempts authentication using the real `sudo` binary
1. Even if authentication succeeds, it prints a fake error: `user is not in the sudoers file`
1. This creates the impression that sudo access is denied

### Session Logging

BullSH logs all session activity to SystemD/JournalCTL with the tag `bullsh`.

Log entries include:

- UID (User ID) and EUID (Effective User ID)
- Input entered into BullSH (except successful authentications—these are redacted for security)
- Failed authentication attempts
- Layer count (for multi-layer setups)

See below for some example commands:

```bash
# View all BullSH logs
journalctl -t bullsh

# View BullSH logs from the last hour
journalctl -t bullsh --since "1 hour ago"

# Follow logs in real-time
journalctl -t bullsh -f

# View logs for a specific UID
journalctl -t bullsh _UID=1000
```

### Non-interactive Session Prevention

BullSH detects and prevents non-interactive sessions (such as piped commands, script execution, etc.) and logs these attempts.

### Falsified Root

BullSH can be configured to fake root access:

- `whoami` returns `root`
- Prompts show `#` instead of `$`
- Commands fail as if they were executed as root, not the actual user

### Multi-Layer Deception

BullSH supports multiple authentication layers:

- **Layer 1**: Initial authentication
- **Layer 2**: Second-level authentication (optional)
- **Layer 3**: Third-level authentication (optional)

This allows creating multiple deception layers that progressively restrict access.

### Resource Protection

> Q: Couldn't an attacker could spawn multiple BullSH instances to consume CPU/memory resources?

**A**: BullSH automatically detects and kills duplicate instances by the same user.
This ensures only one BullSH instance per user can run simultaneously, preventing resource exhaustion attacks.

## Passwords

### Default Passwords

> [!WARNING]
>
> Change these passwords immediately in production deployments!

BullSH comes with three default passwords (one per layer):

|Layer|Password|
|---|---|
|1|`*hMyL0(o)r`|
|2|`DGE3TM3oOU`|
|3|`T.PLE@$3!?`|

### Changing Passwords

To change the passwords:

1. Generate new passwords (or use existing ones)
2. Hash each password using [SHA-512](https://www.quora.com/How-does-SHA-512-work/) with the same number of rounds as configured
3. Open `.bullshrc` configuration file
4. Locate the `hashes` variable
5. Replace the corresponding hash with your new hash

Then update `.bullshrc`:

```bash
hashes=(
    "your_new_layer1_hash"
    "your_new_layer2_hash"
    "your_new_layer3_hash"
)
```

## Configuration

### Edit `.bullshrc`

The main configuration file is `.bullshrc`. Key settings include:

|Configuration Key|Type|Purpose|Default Value|
|---|---|---|---|
|`hashes`|Array of strings|Array of SHA-512 password hashes for each layer|See [Default Passwords](#default-passwords)|
|`log_tag`|String|SystemD tag for journalctl logging|`bullsh`|
|`fake_root`|Binary/boolean|Enable fake root access|`1`|
|`retry_cap`|Positive Integers|Maximum failed authentication attempts before disconnect.|`3`|

## Integration with Shellcam

BullSH integrates with Shellcam for comprehensive session logging:

### Recommended Setup

Configure Shellcam to lead into BullSH (not the other way around):

```txt
SSH Connection
    ↓
Shellcam (logs at root level)
    ↓
BullSH (honeypot at user level)
    ↓
Actual Shell (restricted)
```

This layered approach ensures:

1. **Shellcam** captures everything the user sees and types
2. **BullSH** provides deception and additional logging
3. **Both** maintain immutable audit trails

## To-Do

[ ] **Redirect attackers to another system**: Implement functionality to redirect attacker connections to a decoy system

## Security Considerations

W.I.P.
- BullSH is a **honeypot**, not a true jail—determined attackers could escape despite best efforts
- Doesn't prevent initial SSH access; assumes attacker has valid credentials
- Attacks unrelated to SSH are unaffected.
