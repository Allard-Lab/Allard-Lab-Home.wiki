This guide shows how to (1) set up a short `ssh o2` command and (2) log in without typing your password each time.

Instructions for [Windows](#Connecting-to-O2-with-SSH-(Windows)) or [Mac](# ). 

## Connecting to O2 with SSH (Windows)

This guide shows how to (1) set up a short `ssh o2` command and (2) log in without typing your password each time.

> **Note:** Replace `YOUR_O2_USERNAME` (e.g. `abc1234`) with your own O2 username everywhere it appears.

### Before you start

Use **PowerShell** for all local commands (search "PowerShell" in the Start menu). Windows 10/11 includes the OpenSSH client. To check, run:
```powershell
ssh -V
```

If the command isn't found, go to **Settings → System → Optional features**, then add **OpenSSH Client**.


### 1. Shortcut command to connect to O2

On your **local machine**, in PowerShell:

1. Make sure the `.ssh` folder exists:
    ```powershell
    New-Item -ItemType Directory -Force "$HOME\.ssh"
    ```

2. Add the config entry, using your username:
    ```powershell
    Add-Content "$HOME\.ssh\config" @"

    Host o2
        HostName o2.hms.harvard.edu
        User YOUR_O2_USERNAME
        IdentityFile ~/.ssh/id_ed25519
    "@
    ```

    This appends to the file, and creates it if it doesn't exist. It also avoids Notepad's habit of saving the file as `config.txt`, which SSH ignores.

> **Note:** The closing `"@` must be at the very start of its line (no indentation), or PowerShell will give an error. If you paste the block above and get an error, remove any leading spaces before `"@`.

> **Prefer to edit manually?** Run `notepad $HOME\.ssh\config`. When saving, set "Save as type" to **All files** and make sure the name is exactly `config`, with no `.txt`.

You can now connect by running:
```powershell
ssh o2
```

### 2. Log in without a password

This removes the need to type your password when you log into O2.

> **Note:** If you are off campus, you will still need to complete 2-factor authentication unless you connect via the HMS VPN.

#### Step 1: Check for an existing key

```powershell
ls ~/.ssh
```

If you see `id_ed25519` and `id_ed25519.pub` (or `id_rsa` and `id_rsa.pub`), you already have a key. **Skip to Step 3.**

> **Tip:** If your key is `id_rsa`, replace `id_ed25519` with `id_rsa` in the config file above and in the commands below.

#### Step 2: Create a key (only if you don't have one)

```powershell
ssh-keygen -t ed25519 -C "HMS O2 access"
```

Press `Enter` to accept the default location. A passphrase is optional.

#### Step 3: Copy your key to O2

`ssh-copy-id` doesn't exist on Windows, so use this command instead:

```powershell
Get-Content "$HOME\.ssh\id_ed25519.pub" | ssh YOUR_O2_USERNAME@o2.hms.harvard.edu "mkdir -p ~/.ssh && chmod 700 ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

- If asked about the authenticity of the server, type `yes` and press `Enter`.
- You will be prompted for your HMS password once.
- Your public key is then added to `~/.ssh/authorized_keys` on O2 with the correct permissions.
- The `tr -d '\r'` part strips the Windows line endings that PowerShell would otherwise add, since they can make the key unreadable on O2.

#### Step 4: Test it

```powershell
ssh o2
```

If you get in without a password prompt (aside from 2FA, if off campus), you're done.

### Alternative approach (if Step 3 didn't work)

1. **Copy your public key to the clipboard** (on your local machine):
    ```powershell
    Get-Content "$HOME\.ssh\id_ed25519.pub" | Set-Clipboard
    ```
    Or print it with `cat ~/.ssh/id_ed25519.pub` and copy the output manually.

2. **Log on to O2:**
    ```powershell
    ssh YOUR_O2_USERNAME@o2.hms.harvard.edu
    ```

3. **On O2**, create the `.ssh` folder and open the key file. These are Linux commands, so they're the same as on Mac:
    ```bash
    mkdir -p ~/.ssh
    chmod 700 ~/.ssh
    nano ~/.ssh/authorized_keys
    ```

4. **Paste** the public key into nano (right-click in the PowerShell window, or use `Ctrl+Shift+V`). Then save and exit with `Ctrl+X`, `Y`, `Enter`.

5. **Set permissions and log out:**
    ```bash
    # restrict access to the key file
    chmod 600 ~/.ssh/authorized_keys

    # log out of O2
    exit
    ```

6. Test again with `ssh o2`.


### Other options

- **Git Bash** (installed with Git for Windows) or **WSL** let you follow the Mac instructions nearly unchanged, including `ssh-copy-id` in most cases.
- If you use WSL, your keys live in the WSL home folder, which is separate from the Windows `C:\Users\YOUR_WINDOWS_USERNAME\.ssh`. Stick with one environment.

### Troubleshooting

- **Still asked for a password?** Run `ssh -v o2` to see whether your key is being offered.
- **`ssh o2` not recognized or ignored?** Run `ls ~/.ssh` and check that the file is named `config`, not `config.txt`. Also check the `Host o2` block for typos.
- **"Permission denied"?** Re-check the permissions on O2: `~/.ssh` should be `700` and `authorized_keys` should be `600`.
- **Key not working after copying?** Make sure you used the Step 3 command (with `tr -d '\r'`) or the alternative approach, since Windows line endings can break the `authorized_keys` file.

---

## Connecting to O2 with SSH (Mac)

This guide shows how to (1) set up a short `ssh o2` command and (2) log in without typing your password each time.

> **Note:** Replace `YOUR_O2_USERNAME` (e.g. `abc1234`) with your own O2 username everywhere it appears.


### 1. Shortcut command to connect to O2

On your **local machine**:

1. Open your SSH config file:
    ```bash
    nano ~/.ssh/config
    ```

2. Paste the following at the end of the file, using your username:
    ```
    Host o2
        HostName o2.hms.harvard.edu
        User YOUR_O2_USERNAME
        IdentityFile ~/.ssh/id_ed25519
    ```

3. Save and exit: press `Control+X`, then `Y`, then `Enter`.

You can now connect by running:
```bash
ssh o2
```

---

### 2. Log in without a password

This removes the need to type your password when you log into O2.

> **Note:** If you are off campus, you will still need to complete 2-factor authentication unless you connect via the HMS VPN.

#### Step 1: Check for an existing key

```bash
ls ~/.ssh
```

If you see `id_ed25519` and `id_ed25519.pub` (or `id_rsa` and `id_rsa.pub`), you already have a key. **Skip to Step 3.**

> **Tip:** If your key is `id_rsa`, replace `id_ed25519` with `id_rsa` in the config file above and in the commands below.

#### Step 2: Create a key (only if you don't have one)

```bash
ssh-keygen -t ed25519 -C "HMS O2 access"
```

Press `Enter` to accept the default location. A passphrase is optional.

#### Step 3: Copy your key to O2

```bash
ssh-copy-id YOUR_O2_USERNAME@o2.hms.harvard.edu
```

- If asked about the authenticity of the server, type `yes` and press `Enter`.
- You will be prompted for your HMS password once.
- Your public key is then added to `~/.ssh/authorized_keys` on O2 with the correct permissions.

#### Step 4: Test it

```bash
ssh o2
```

If you get in without a password prompt (aside from 2FA, if off campus), you're done.

---

### Alternative approach (if Step 3 didn't work)

1. **Copy your public key to the clipboard** (on your local machine):
    ```bash
    pbcopy < ~/.ssh/id_ed25519.pub
    ```
    Or print it with `cat ~/.ssh/id_ed25519.pub` and copy the output manually.

2. **Log on to O2:**
    ```bash
    ssh YOUR_O2_USERNAME@o2.hms.harvard.edu
    ```

3. **On O2**, create the `.ssh` folder and open the key file:
    ```bash
    mkdir -p ~/.ssh
    chmod 700 ~/.ssh
    nano ~/.ssh/authorized_keys
    ```

4. **Paste** the public key into nano, then save and exit with `Control+X`, `Y`, `Enter`.

5. **Set permissions and log out:**
    ```bash
    # restrict access to the key file
    chmod 600 ~/.ssh/authorized_keys

    # log out of O2
    exit
    ```

6. Test again with `ssh o2`.

---

### Troubleshooting

- **Still asked for a password?** Run `ssh -v o2` to see whether your key is being offered.
- **"Permission denied"?** Re-check the permissions on O2: `~/.ssh` should be `700` and `authorized_keys` should be `600`.
- **`ssh o2` not recognized?** Make sure the `Host o2` block was saved in `~/.ssh/config` with no typos.