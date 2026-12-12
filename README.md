# dmarts.app packages

The apt and dnf repository for [shint](https://shint.dmarts.app), served at **https://pkg.dmarts.app**.

Do not edit this repository by hand. shint's release workflow rewrites it for every release (`.github/scripts/package-repo.sh` in [dmartsapp/shint](https://github.com/dmartsapp/shint)) as one commit with no history. It keeps the last 5 versions; older ones are on [shint's releases](https://github.com/dmartsapp/shint/releases).

## Debian, Ubuntu

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://pkg.dmarts.app/dmarts.gpg | sudo tee /etc/apt/keyrings/dmarts.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/dmarts.gpg] https://pkg.dmarts.app/apt stable main" | sudo tee /etc/apt/sources.list.d/dmarts.list
sudo apt update && sudo apt install shint
```

## Fedora, RHEL, Rocky, Alma

```bash
sudo curl -fsSL -o /etc/yum.repos.d/dmarts.repo https://pkg.dmarts.app/rpm/dmarts.repo
sudo dnf install shint
```
