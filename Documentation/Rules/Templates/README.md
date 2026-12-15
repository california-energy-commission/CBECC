# Rule templates

Copy a template, fill in the placeholders, and delete the `;` instruction lines. Keep `//` comments.

| File | Use it for | Specification |
|------|------------|---------------|
| [`TypicalRule.rule`](TypicalRule.rule) | An ordinary NRMF property already in BEMBase: description, input class, default, and the sizing and annual copies | [Rules](../rules.md) |
| [`BlankRule.rule`](BlankRule.rule) | A new NRMF property (`RULE NEW`), or any rule that needs more than the typical shape: checks, ranges, enumerations, resets, labels, single-copy clauses | [Rules](../rules.md) |
| [`BlankRuleList.rule`](BlankRuleList.rule) | A rulelist in `T24SFam` or `shared/`, or an NRMF stage list | [Rulelists](../rulelists.md) |

`BlankRule.rule` lists every keyword and clause in a `;` legend above the rule, marked `RULE NEW only`, `RULE/RULE NEW`, or `RULE only`. The body is a `RULE NEW` with the common keywords live and the rest commented out. For an existing property, change `RULE NEW` to `RULE` and delete `DATATYPE`, `LONGFORM`, and `SHORTFORM`.

Some keywords read every line up to the next keyword, comments included. The legend names them; see [Rules](../rules.md#file-conventions).
