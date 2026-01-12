Frontend Conf Fukuoka で登壇プロポーザルを募集する場合の、プロセスを説明するガイドです。

## 提出方法

1. **テンプレートに沿って Issue を作成**
   - [New Issue](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues/new/choose) から該当するプロポーザルタイプを選択します
     - **一般応募の方** - Issue テンプレートの「Proposal_一般/General」を選択
     - **ゲストスピーカー** - Issue テンプレートの「Proposal_ゲスト/Guest」を選択

2. **内容確認**
   - テンプレートの内容に不足があれば [fec-fukuoka-bot](https://github.com/apps/fec-fukuoka-bot) からコメントでフィードバックされます。Issue の内容を Edit して修正してください
   - 修正後は自動的に再チェックされます

3. **運営によるレビュー・承認**
   - 基本的な内容が揃っていれば、[`status: reviewing`](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22status%3A%20reviewing%22) ラベルが付与され、運営チームが Issue をレビューします
   - 採択されると [`status: approved`](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22status%3A%20approved%22) ラベルが付与されます

4. **サイト反映**
   - 採択されたプロポーザルは、登壇内容をサイトに反映するための PR が自動的に作成されます
   - マージされると自動的にサイトに反映されます
   - **Issueは開いたまま**になり、[`accepted-proposal`](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues?q=is%3Aissue%20state%3Aopen%20label%3Aaccepted-proposal) ラベルが付与されます

5. **内容の更新**
   - 採択後でも、Issue を編集することで内容の更新を受付ます
   - 更新後は再度運営が確認し、[`status: approved`](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22status%3A%20approved%22) ラベルが付与されれば、登壇内容を更新する新しい PR が作成されます

---

## プロポーザルの種類

### ゲストスピーカー

運営が依頼したゲストスピーカーの方が、登壇内容を登録する際に使用します。
ゲストスピーカーのプロポーザルには `${year}-proposal:guest` が付与されます。

### 公募枠

公募で登壇を希望する方が、登壇内容を登録する際に使用します。
公募枠のプロポーザルには `${year}-proposal:general` が付与されます。

---

## 質問・相談

登壇やプロポーザル提出に関する質問・相談は以下で受け付けています：

- **GitHub Discussions**: [CFP カテゴリ](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/discussions/categories/01_call-for-proposals)
- **メール**: fec.fukuoka[at]gmail.com
