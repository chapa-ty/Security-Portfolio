# Linux 実験環境の構築

## 目的
セキュリティを学ぶための実験用Linux環境を、自分のPCの中に作る。

## 環境
| 項目 | 内容 |
|---|---|
| ホストOS | Windows 11 |
| 仮想化ソフト | Oracle VirtualBox 7.2 |
| ゲストOS | Ubuntu 26.04.1 LTS Desktop |
| 割り当て | メモリ 8GB / CPU 4 / ディスク 40GB（可変） |
| ネットワーク | NAT |

## 手順
1. タスクマネージャーで仮想化（Enabled）を確認
2. VirtualBox をインストール
3. 仮想マシンを作成（無人インストールは使わない）
4. Ubuntu を手動インストール（最小構成・暗号化なし）
5. 初期設定：`apt update / upgrade`、Guest Additions
6. ufw を有効化（受信は拒否、送信は許可）
7. スナップショットを作成

## つまずいたことと解決
### 起動すると画面が真っ黒で止まる
- 原因：ビデオメモリーが 16MB しかなかった
- 解決：VMの設定 → ディスプレイ → 128MB に変更

### Guest Additions のファイルが見つからない
- 原因：CDが `/media/` ではなく `/run/media/` にマウントされていた
- 解決：`lsblk` で場所を確認し、`/mnt/cdrom` に手動マウントして実行

### `last` コマンドがない
- 原因：Ubuntu 26.04 では 2038年問題の対策で wtmpdb に置き換わった
- 解決：`wtmpdb last` を使う

## セキュリティチェック
- `sudo ss -tulpn`：待ち受けポートを確認
- `sudo ufw status verbose`：ファイアウォールを確認
- `getent group sudo`：管理者権限を持つユーザーを確認
- `ls -l /etc/passwd /etc/shadow`：重要ファイルの権限を確認

## 学んだこと
- 最小権限の原則：普段は一般ユーザー、必要なときだけ sudo
- ホワイトリスト方式：まず全部ブロックして、必要なものだけ開ける
- 不要なソフトを入れないことで、攻撃される入口を減らせる
