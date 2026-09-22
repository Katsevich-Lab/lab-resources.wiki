# Set up SSH access to PARCC Betty

This page retains its old URL so existing links still work. HPC3's password-less login instructions do not apply to Betty.

First, make sure Gene has added your PennKey to the lab's Betty allocation in ColdFront and that you can log in using [PARCC's instructions](https://parcc.upenn.edu/training/getting-started/logging-in/). You must be on campus or connected to Penn GlobalProtect VPN. Betty uses two of Kerberos, a registered SSH key, and Duo; an SSH key alone is not a promise of password-free login.

PARCC recommends a passphrase-protected SSH key on your laptop. If you do not already have one, create one with `ssh-keygen -t ed25519`. To register its public key with Betty, PARCC documents:

```sh
kinit <PennKey>@UPENN.EDU
ssh-copy-id <PennKey>@login.betty.parcc.upenn.edu
```

Then test `ssh <PennKey>@login.betty.parcc.upenn.edu`. Never copy your private key to another person's account. See [PARCC's guide](https://parcc.upenn.edu/training/getting-started/logging-in/) for its current authentication and SSH multiplexing instructions.
