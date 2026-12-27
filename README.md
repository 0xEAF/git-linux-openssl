# Git for Linux with OpenSSL

Git for Linux compiled against OpenSSL instead of the shitty GnuTLS.
To be used if your Git service enforces post-quantum TLS encryption which GnuTLS doesn't yet support 
fully, and thus which makes Git fail any remote operation.

> ## Safety first
>
> The builds are entirelly handled by GitHub Actions and thus impossible to modify without it being seen.
> The builds are also entirely based on Debian's official verified source of Git, and not on the latest
> versions of Git released, which means you still have Debian's security and compatibility as the package is
> still ultimately managed by Debian's package maintainers.

## Setup

### Debian Trixie

```bash
sudo install -d -m 755 /etc/apt/keyrings
# Download the public key
curl -fsSL https://0xeaf.github.io/git-linux-openssl/archive-key.asc |
  sudo tee /etc/apt/keyrings/git-openssl.asc >/dev/null
# Add the APT source
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/git-openssl.asc] https://0xeaf.github.io/git-linux-openssl trixie main" |
  sudo tee /etc/apt/sources.list.d/git-openssl.list
# Pin the git packages on top of the official packages
sudo bash -c 'cat > /etc/apt/preferences.d/git-openssl <<'EOF'
Package: git git-* gitk gitweb
Pin: origin 0xeaf.github.io
Pin-Priority: 990
EOF'
# Update
sudo apt update
sudo apt install git --upgrade -y
# Force OpenSSL usage (GnuTLS may also be included in the build!)
git config --global http.sslBackend openssl
```
