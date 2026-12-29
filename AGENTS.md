# AGENTS.md

本リポジトリで Codex が作業・レビューする際の指示である．
規律の正本は [CLAUDE.md](CLAUDE.md) とし，本ファイルへ写さない．

## 📖 着手時に読むもの

- 作業の前に [CLAUDE.md](CLAUDE.md) を読み，「行動原則」と「開発の進め方」に従う．
- 設計の全体像と経緯は [ARCHITECTURE.md](ARCHITECTURE.md) を参照する．

## 🔀 読み替え

- `CLAUDE.md` のモデル名と Subagent の割り当ては，Claude Code 向けの指定である．
  Codex の作業には当てはめない．
- `~/.claude/skills/` の Skill は，Codex で使える同名の Skill があればそちらを使う．

## 🚨 見落とすと戻せない制約

- 本リポジトリは Public である．
  個人情報・実名・固有名詞辞書・原稿・録音データ・API キーをコミットしない．
- `git push` は明示の指示があるまで行わない．Pull Request は Draft で作成する．
- `publish.py` に公開フラグを持たせない．投稿は常に下書きとする．
