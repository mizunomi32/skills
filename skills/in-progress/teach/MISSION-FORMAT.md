# MISSION.md フォーマット

`MISSION.md` はワークスペースのルートに置かれます。ユーザーがこのトピックを学ぶ _理由_ を捉えます。すべての教育上の決定 — 次に何を教えるか、どのリソースを浮上させるか、どの演習を設計するか — は、このドキュメントに遡れるべきです。

## テンプレート

```md
# Mission: {Topic}

## Why
{1-3 sentences. The concrete real-world goal the user is chasing. What changes in their life or work when they have this skill? Avoid abstract framings like "to understand X" — push for the underlying outcome.}

## Success looks like
- {A specific, observable thing the user will be able to do}
- {Another specific thing}
- {…}

## Constraints
- {Time, budget, prior commitments, learning preferences, anything that bounds the approach}

## Out of scope
- {Adjacent topics the user explicitly does not want to chase right now — protects the zone of proximal development}
```

## ルール

- **ワークスペースごとに 1 つのミッション。** ユーザーが無関係な 2 つのことを学びたいなら、それは 2 つのワークスペースです。
- **抽象より具体。** 「10 月までにハーフマラソンを走る」は「もっと健康になる」に勝ります。「Rust 製 CLI をチームに出荷する」は「Rust を学ぶ」に勝ります。
- **曖昧さには押し返す。** ユーザーがなぜかを言葉にできないなら、何かを書く前にインタビューします。悪いミッションはミッションがないより悪いです。
- **現実が動いたら改訂する。** ミッションは変わります。ユーザーの目標が動いたら、このファイルを更新します。古いミッションが将来のセッションを方向づけるのを放置しないでください。
- **短く保つ。** `MISSION.md` が画面 1 枚を超えるなら、それは羅針盤であることをやめ、計画になり始めています。
