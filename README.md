# ssh-copy-id-win

`ssh-copy-id` for Windows machines. From a Mac or Linux machine, it installs your SSH key on a Windows PC that runs OpenSSH Server, so you can log in without a password.

```sh
ssh-copy-id-win user@windows-pc
```

It asks for the Windows password once, puts the key where Windows actually looks for it, and then checks that key login works.

## Why plain ssh-copy-id doesn't work

- `ssh-copy-id` runs `sh` commands on the remote machine. Windows has no `sh`.
- Windows OpenSSH ignores `%USERPROFILE%\.ssh\authorized_keys` for accounts in the Administrators group. Admin accounts read `C:\ProgramData\ssh\administrators_authorized_keys` instead.
- sshd silently skips that file unless only Administrators and SYSTEM can access it.
- sshd can't read the file if it's saved as UTF-16, which is what you get from PowerShell 5.1's `echo key > file`.

Each of these makes key login fail with no clear error message.

## What it does

1. Checks whether the account is an administrator (by SID, so it works in any Windows language) and whether `sshd_config` still sends admins to the shared file.
2. Adds the key to the right file unless it's already there, and creates the file or the `.ssh` folder if needed.
3. Rewrites the file as UTF-8 if it was saved as UTF-16.
4. Sets the permissions sshd requires: Administrators and SYSTEM for the admin file; you, Administrators and SYSTEM for your own file.
5. Logs in again with the key only, and tells you whether it worked.

Nothing needs to be installed on Windows. The script uses the built-in Windows PowerShell 5.1. It is tested on Windows 10 with the default `cmd.exe` shell, and written to also work if you've made PowerShell the default shell.

## Install

With [Homebrew](https://brew.sh) (macOS or Linux):

```sh
brew install harveyjing/tap/ssh-copy-id-win
```

Or download the script:

```sh
mkdir -p ~/.local/bin
curl -fsSLo ~/.local/bin/ssh-copy-id-win https://raw.githubusercontent.com/harveyjing/ssh-copy-id-win/main/ssh-copy-id-win
chmod +x ~/.local/bin/ssh-copy-id-win
```

Any folder on your `PATH` works. Requires `bash` (3.2 or later, so the macOS default is fine), `ssh` and `gzip`.

## Usage

```
ssh-copy-id-win [-n] [-i identity_file] [-p port] [-o ssh_option] [user@]host

  -i file   public key to install (default: newest ~/.ssh/id*.pub)
  -p port   SSH port
  -o opt    extra ssh option, as in ssh -o (repeatable)
  -n        dry run: show where the key would go, change nothing
  -h        show this help
  -V        show version
```

Examples:

```sh
ssh-copy-id-win -n alice@192.168.1.50               # see what it would do
ssh-copy-id-win -i ~/.ssh/work_ed25519.pub alice@pc
ssh-copy-id-win -o ProxyJump=bastion alice@pc
```

## Setting up OpenSSH Server on Windows

If the PC doesn't accept SSH connections yet, run this in an administrator PowerShell on Windows:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

## License

MIT
