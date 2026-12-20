# Security: encryption, recovery key, startup

## The encrypted disk

If you ticked **Encrypt the system** when installing, the whole disk is
encrypted: a stolen computer gives nothing away without the password.

On most recent computers the **security chip** (TPM) opens the disk by
itself at startup, and you only type your account password. If the chip
does not answer (firmware update, disk moved to another computer), the
startup screen asks for the disk password.

## The recovery key

Installing creates a **recovery key**: eight groups of six digits, shown by the
window that opens the first time you sign in. Slate keeps it in
**.local/share/slate/recovery-key**, in your home folder. It opens the disk if
you forget its password: type it instead of the password at startup.

**Write it down** on paper or in a password manager, keep it somewhere
other than the computer, then **delete the file**. **Settings → Privacy &
security → Device security** reminds you while the file is there.

## If the computer crashes

The screen turns grey and shows the SlateOS logo: your files are safe and the
computer restarts by itself after 30 seconds.

## The Slate kernel (optional)

**Settings → Drivers → Slate kernel** offers the same kernel with the Slate
crash screen. With Secure Boot, the Slate key has to be enrolled once: at
the restart a blue screen shows. Press a key **within 10 seconds**, choose
**Enroll MOK**, **Continue**, **Yes**, type the six-digit code Settings
showed, then **Reboot**. The original kernel stays installed as a fallback.

### "bad shim lock signature" at startup

With Secure Boot on, a startup that stops on `error: bad shim lock
signature` / `you need to load the kernel first` means the firmware does
not know the Slate key: the Slate kernel is signed, but its key has to be
enrolled once (a MOK). It happens when Secure Boot was off while the
Slate kernel was set up and is turned on afterwards, or when the firmware's
keys were reset.

1. Restart, open the firmware setup and turn Secure Boot **off**.
2. Start Slate, open **Settings → Drivers → Slate kernel** and enroll the
   key as described above (or, in a terminal:
   `sudo mokutil --import /usr/share/slate/kernel/slate-boot.der`, choose a
   one-time password, restart, then **Enroll MOK** and type that password).
3. Restart once more, turn Secure Boot back **on**.

From now on Slate keeps Ubuntu's signed kernel as a fallback until the key
is really enrolled. The key (public part) is also at
https://dl.slateinside.com/keys/ ; the kernel and its modules are always
signed, so nothing needs to be left unsigned.

## Starting Windows

If Windows is installed alongside, **Restart to Windows** in the menu
restarts straight into it, once.

## Root and sudo

Changes to the whole system (installing for everyone, the firewall, the
start-up menu) run as **root**, the system account. Slate asks first: a
window names the program and asks for a password.

- A **sudo user** types their own password. The account made when
  installing is one.
- A **standard user** cannot make these changes alone: the window asks
  for the password of a sudo user of the PC.

**Settings → Accounts → Other users → Account type** switches between
the two.
