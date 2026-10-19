## Shortcut command to connect to O2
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


## Automated password submission for o2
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