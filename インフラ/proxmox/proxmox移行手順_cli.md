## Proxmox ノード更新・移行手順書（CLI版）

### 要件
Proxmoxノードをアップデートするため、稼働中のVM/CTを別ノードへ退避し、更新後に元のノードへ戻す。

- 更新はカーネル更新を伴い再起動が必要なため、事前のVM/CT退避が必須
- 更新は1ノードずつ行い、完了確認後に次のノードへ進む

### 事前確認

各ノードのリソース状況を確認する:
```bash
pvesh get /nodes --output-format text
```

ノード単位のストレージ空きを確認する:
```bash
pvesh get /nodes/<ノード名>/storage --output-format text
```

稼働中のVM/CT一覧を記録しておく:
```bash
qm list
pct list
```

### 手順

#### 1. HA設定の確認

```bash
ha-manager status
ha-manager config
```

#### 2. サーバ整理（VM/CTの退避）

ISOマウントがある場合は外す:
```bash
qm set <VMID> --cdrom none
```

稼働中のVMをライブマイグレーションで別ノードへ移す:
```bash
qm migrate <VMID> <移行先ノード> --online
```

稼働中のCTをライブマイグレーションで別ノードへ移す:
```bash
pct migrate <CTID> <移行先ノード> --online
```

停止中のVM/CTは対応不要。

#### 3. メンテナンスモードの有効化

```bash
ha-manager crm-command node-maintenance enable <ノード名>
```

#### 4. 更新処理

```bash
apt update && apt full-upgrade
```

再起動する:
```bash
reboot
```

再起動後、バージョンが上がっていることを確認する:
```bash
pveversion
```

#### 5. メンテナンスモードの解除

```bash
ha-manager crm-command node-maintenance disable <ノード名>
```

#### 6. サーバを元のノードに戻す

```bash
qm migrate <VMID> <元ノード> --online
pct migrate <CTID> <元ノード> --online
```

元通りに戻っていることを確認する:
```bash
qm list
pct list
```
