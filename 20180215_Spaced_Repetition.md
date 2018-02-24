# **Spaced Repetition model**
### なぜ**Spaced Repetition**を導入する必要があるか
---
- せっかくメモ（ノート）をとっても、メモを見直さずに放置してしまうことがほとんど。
- 見直しても、時間がたち過ぎていて、自分のメモを理解することができない。(メモをとった背景、内容そのものが雑過ぎて、思い出せないなど…)
---
### **Spaced Repetition**を導入している例
- Anki: [https://apps.ankiweb.net/](https://apps.ankiweb.net/)  
無料フラッシュカード学習アプリ(desktop, mobile, web)
- Wanikani: [https://www.wanikani.com/](https://www.wanikani.com/)  
日本語学習サービス
- Eidetic: [http://www.eideticapp.com/](http://www.eideticapp.com/)　← コレはみて欲しい
  - 数種類(word（iphoneの辞書に接続）, note(titleとbodyで構成) etc...)のフォーマットに対応したSpaced Repetition mobile app  
  - テスト機能によって、spaced repetitionを実現
  - 無料版の場合は、1 testのみ保存可能。 有料版は600円課金の一回払い
---
### 具体的な実装案
- メールによる通知、ボードの共有  
一定の時間経過後にメールを送信。  
メールの内容としては、 
  - メモが作られてから、経過した時間。
  - 復習した（通知した）回数
  - メモの内容
  - 親子カードの情報（or ボードの情報)
- dashboard ページ(login後のページ)に復習のタイミングが過ぎたが、開いていないボードを見直すように、開きやすい場所に配置、復習することをオススメ。
---
### テーブル案
- space repetition(SR) master  
**masterで管理しなくてもいい気がしたので、一回消します(代わりにsr_eventで管理)**  
反復学習の間隔を管理
こちら側で、決めたものの中から選んでもらう。or ユーザーがカスタムできるようにしてもいいかも？  
  - **has_many sr_events**
  - **has_many cards**
  - id: int(or stinrg)
  - space(時間): int
- SR event  
反復学習の記録を管理  
ユーザーがレビュー（next_review_at後に対象カードを開く）するたびに、レコードを追加　→ 実際にユーザーがどのくらいレビューのペースを維持しているかの確認など、後々のSR機能向上のため、更新ではなく追加
  
  - **belongs_to card**
  - **belongs_to sr_master**
  - id: int(or stinrg)
  - interval: int
  - card_id: int(or stinrg)
  - sr_id: int(or stinrg)
  - review_count: int
  - next_review_at: timestamp
  - last_review_at: timestamp

- card  
**belongs_to sr_master**  
**has_many sr_event**

