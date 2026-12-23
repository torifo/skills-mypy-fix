[English](#english) | [日本語](#日本語)

---

## English

### skills-mypy-fix

> Fixes mypy/pyright type errors at root cause — prefers narrow types over Any

A [Claude Code](https://claude.ai/code) skill that resolves type errors by addressing the root cause rather than silencing them. Prefers `TypedDict`, `NewType`, `Literal` over `Any` or `# type: ignore`.

#### Install

```bash
git clone https://github.com/torifo/skills-mypy-fix /tmp/skills-mypy-fix
cp -r /tmp/skills-mypy-fix/mypy-fix ~/.claude/skills/
```

#### Usage

Use when mypy or pyright reports errors, or when adding type hints to existing code.

**Approach:**
1. Read the error message — distinguish type mismatch from missing annotation
2. Trace to the actual data shape (don't guess)
3. Apply the narrowest correct type (`Literal["a", "b"]` > `str` > `Any`)
4. Use `TypedDict` for dict shapes, `NewType` for branded types
5. Never add `# type: ignore` without a comment explaining why

**Example:**
```python
# Before: Any leaks through
def get_user(id) -> Any: ...

# After: precise
def get_user(id: int) -> User: ...
```

---

## 日本語

### skills-mypy-fix

> mypy/pyrightの型エラーをroot causeで修正。Anyより狭い型を優先する

[Claude Code](https://claude.ai/code) のスキル。型エラーをサイレンス化せずにroot causeで解決します。`Any`や`# type: ignore`より`TypedDict`・`NewType`・`Literal`を優先します。

#### インストール

```bash
git clone https://github.com/torifo/skills-mypy-fix /tmp/skills-mypy-fix
cp -r /tmp/skills-mypy-fix/mypy-fix ~/.claude/skills/
```

#### 使い方

mypyやpyrightがエラーを報告したとき、または既存コードに型ヒントを追加するときに使います。

**アプローチ:**
1. エラーメッセージを読む — 型の不一致とアノテーション欠如を区別する
2. 実際のデータ形状を辿る（推測しない）
3. 最も狭い正しい型を適用する（`Literal["a", "b"]` > `str` > `Any`）
4. dict形状には`TypedDict`、ブランド型には`NewType`を使う
5. 理由のコメントなしに`# type: ignore`を追加しない

---

## License / ライセンス

[MIT](LICENSE) © 2026 torifo
