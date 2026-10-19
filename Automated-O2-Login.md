## PC Instructions
### Shortcut command to connect to O2

These instructions are for **Windows**. Use **PowerShell** (search "PowerShell" in the Start menu) for the local commands. Windows 10/11 includes the OpenSSH client. To check, run `ssh -V`. If it isn't found, go to Settings → System → Optional features → add "OpenSSH Client".

On your **local machine**, in PowerShell, make sure the `.ssh` folder exists:
```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh"
```

Then add the config entry (replace `els8255` with your username):
```powershell
Add-Content "$HOME\.ssh\config" @"

Host o2
    HostName o2.hms.harvard.edu
    User els8255
    IdentityFile ~/.ssh/id_ed25519
"@
```

This appends to the file and creates it if it doesn't exist. It also avoids Notepad's habit of saving the file as `config.txt`, which SSH ignores.

If you'd rather edit it manually, run `notepad $HOME\.ssh\config`. When saving, set "Save as type" to **All files** and make sure the name is exactly `config`, with no `.txt`.

You can now connect to O2 by running `ssh o2` in PowerShell.


### Automated password submission for O2

This will bypass the need to input your password when you log into O2, but if you are off-campus you will still need to do 2-factor authentication (unless you connect via VPN).

1. Check for existing keys:
    ```powershell
    ls ~/.ssh
    ```

    If you see files like `id_rsa`/`id_rsa.pub` or `id_ed25519`/`id_ed25519.pub`, you already have a key. If it's an `id_rsa` key, change `id_ed25519` to `id_rsa` in the config file and in the commands below.

2. If not, create one. **If you do see files after running the above command, skip this step**.
    ```powershell
    ssh-keygen -t ed25519 -C "HMS O2 access"
    ```
    Press enter to accept the default location. A passphrase is optional.

3. Copy your key to your O2 login. `ssh-copy-id` doesn't exist on Windows, so use the command below instead. You will need to update it with your own O2 account name (replace `abc1234`).

    ```powershell
    Get-Content "$HOME\.ssh\id_ed25519.pub" | ssh abc1234@o2.hms.harvard.edu "mkdir -p ~/.ssh && chmod 700 ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
    ```

If it works, you will be asked about the authenticity of the server. Type "yes" and press enter.

This will prompt for your HMS password once, then it will append your public key to `~/.ssh/authorized_keys` on O2 with correct permissions. The `tr -d '\r'` part strips the Windows line endings that PowerShell would otherwise add, since they can make the key unreadable on O2.

Test that it worked by trying to connect to O2 again, possibly with your fancy new command: `ssh o2`

#### Alternative Approach
If the above DID NOT WORK, then...

1. Copy your public key to the clipboard:
    ```powershell
    Get-Content "$HOME\.ssh\id_ed25519.pub" | Set-Clipboard
    ```
    Or print it with `cat ~/.ssh/id_ed25519.pub` and copy the output manually.

2. Now log on to O2:
    ```powershell
    ssh abc1234@o2.hms.harvard.edu
    ```

3. Run the following **on O2** (these are Linux commands, so they're the same as on Mac):
    ```bash
    mkdir -p ~/.ssh
    chmod 700 ~/.ssh

    nano ~/.ssh/authorized_keys
    ```

4. Paste the public key into nano (right-click in the PowerShell window, or use `Ctrl+Shift+V`), then save by pressing `Ctrl+X`, `Y`, then `Enter`.

5. Finish up:
    ```bash
    # update the permissions on the key
    chmod 600 ~/.ssh/authorized_keys

    # then log out of O2
    exit
    ```

### Other options and troubleshooting
- **Git Bash** (installed with Git for Windows) or **WSL** let you use the Mac instructions nearly unchanged, including `ssh-copy-id` in most cases. If you use WSL, keys live in the WSL home folder, which is separate from the Windows `C:\Users\you\.ssh`, so stick with one environment.
- If it still asks for a password, run `ssh -v o2` to see whether your key is being offered.
- Check that `config` has no `.txt` extension by running `ls ~/.ssh`.

## Mac
### Shortcut command to connect to O2
On your **local machine**, edit your ssh config file:
```bash
nano ~/.ssh/config
```

Paste the following at the end of the file (but with your username)
```bash
Host o2
    HostName o2.hms.harvard.edu
    User els8255
    IdentityFile ~/.ssh/id_ed25519
```
Save by pressing `control+X`, `Y` then `enter`

You can now connect to o2 by running `ssh o2` in your terminal


### Automated password submission for o2
This will bypass the need to input your password when you log into O2, but if you are off-campus you will still need to do 2-factor authentication (unless you connect via VPN).

1. Check for existing keys:
    ```bash
    ls ~/.ssh
    ```

    If you see files like `id_rsa`/`id_rsa.pub` or `id_ed25519`/`id_ed25519.pub`, you already have a key.

2. If not, create one. **If you do see files after running the above command, skip this step**.
    ```bash
    ssh-keygen -t ed25519 -C "HMS O2 access"
    ```

3. Copy your key to your o2 login - you will need to update this line with your own O2 account name

    ```bash
    ssh-copy-id abc1234@o2.hms.harvard.edu
    ```

If it works, you will be asked about the authenticity of the server. Type "yes" and press enter

This will prompt for your HMS password once, then it will automatically append your public key to `~/.ssh/authorized_keys` on O2 with correct permissions.

Test that it worked by trying to connect to o2 again, possibly with your fancy new command: `ssh o2`

### Alternative Approach
If above DID NOT WORK, then...

```bash
#run
cat ~/.ssh/id_ed25519.pub

#the copy the output
```

Now log on to o2:
```bash
ssh abc1234@o2.hms.harvard.edu
```

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

nano ~/.ssh/authorized_keys
```

paste the public key into nano then save by pressing `control+X`, `Y` then `enter`

```bash
#update the permissions on the key
chmod 600 ~/.ssh/authorized_keys

#the log out of O2
exit
```