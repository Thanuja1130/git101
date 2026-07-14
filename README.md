# Git Setup with SSH (RSA)

This guide explains how to configure Git to use SSH authentication with an RSA key instead of HTTPS.

## 1. Generate an RSA SSH Key

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Press **Enter** to save the key to the default location:

```
~/.ssh/id_rsa
```

Optionally, enter a passphrase for added security.

---

## 2. Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
```

---

## 3. Add the SSH Key

```bash
ssh-add ~/.ssh/id_rsa
```

---

## 4. Copy the Public Key

```bash
cat ~/.ssh/id_rsa.pub
```

Copy the entire output.

---

## 5. Add the Key to GitHub

1. Sign in to GitHub.
2. Go to **Settings** → **SSH and GPG keys**.
3. Click **New SSH key**.
4. Paste the copied public key.
5. Click **Add SSH key**.

---

## 6. Test the SSH Connection

```bash
ssh -T git@github.com
```

Type `yes` if prompted.

Expected output:

```
Hi <username>! You've successfully authenticated.
```

---

## 7. Change the Git Remote to SSH

Check the current remote:

```bash
git remote -v
```

Update the remote URL:

```bash
git remote set-url origin git@github.com:<username>/<repository>.git
```

Verify the change:

```bash
git remote -v
```

---

## 8. Verify Git Operations

Pull the latest changes:

```bash
git pull
```

Push your changes:

```bash
git push
```

If these commands work without asking for a username or password, SSH authentication has been configured successfully.