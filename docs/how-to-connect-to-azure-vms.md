# VM への接続方法

## Linux

- SSH キーを使用して接続します。Key は事前に生成し、ローカルディレクトリに管理します。インタラクティブモードは使用しません。
  例: `sshkeygen -t ed25519 -f .local/id_ed25519 -N ""`
  例: `ssh -i .local/id_ed25519 <username>@<vm-ip-address> <command>`
- ただし、スクリプトの実行は `az` を使用して行います。
  例: `az vm run-command invoke --command-id RunShellScript -n <vm-name> -g <resource-group> --scripts @<path-to-script>`

## Windows

- `az` を使用して PowerShell スクリプトを実行します。
  例: `az vm run-command invoke --command-id RunPowerShellScript -n <vm-name> -g <resource-group> --scripts @<path-to-script>`
