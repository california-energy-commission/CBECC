# BEMBase and enums

BEMBase is the building-database schema: which classes exist, their properties, and their parent/child links. BEMEnums files hold the enumeration symbol lists. Both are authored here, in `RulesetSrc`, and compiled into the BEMBase `.bin` ([Compile](compile.md)). Each file's header documents its record format; this page tells you which file to open and how the pieces fit.

## BEMBase files

Three kinds of file make up the schema: one root per ruleset, plus shared fragments those roots include.

| File | Used by |
|------|---------|
| [`RulesetSrc/BEMBase.txt`](../../RulesetSrc/BEMBase.txt) | NRMF (`T24N_*`) |
| [`RulesetSrc/BEMBase-SFam.txt`](../../RulesetSrc/BEMBase-SFam.txt) | SFam (`Rules-*`) |
| [`RulesetSrc/shared/BEMBase_*.txt`](../../RulesetSrc/shared/) | Fragments included by the files above (CSE, residential envelope, HVAC, DHW, CUAC, CF1R, …) |

`BEMBase.txt` includes the shared fragments with record type `2` (`BEMBase_Res Zones.txt`, `BEMBase_Res HVACSys.txt`, and the rest). `BEMBase-SFam.txt` is mostly self-contained; its include is `T24SFam\BEMBase_Res CUAC.txt`. Include file names resolve through the compiler's shared path ([Compile](compile.md#shared-path)).

## Format version

Both files declare format version `1007` (the minimum is `1001`). The header records what each version added:

| Version | Added |
|--------:|-------|
| 1002 | Default name template, more parent types, copy and XML-write flags |
| 1003 | `SP` write-to-simulation flag (0 never, 1 if defined, 2 only if user-defined) |
| 1004 | Several compatible classes for one object reference |
| 1005 | Explicit `US` user specification on properties |
| 1006 | Trailing notes string for conditional requirements |
| 1007 | Up to 20 parent types per class |
| 1008 | Previous class names |

## Records

A BEMBase file is a sequence of numbered records. The type number is the first field on the line.

| Type | Meaning |
|-----:|---------|
| `-1` | End of file |
| `0` | New class: short name, long name, default name template, maximum definable, parent class names (`P1`–`P20`), maximum children, copy / simulation-split / XML flags, help ID |
| `1` | New property on the current class: short name, type, array count, `SP`, `US`, units, compatible classes for a reference, long name |
| `2` | Include another BEMBase file |

Property types: `BEMP_Int`, `BEMP_Flt`, `BEMP_Str`, `BEMP_Sym` (enumeration), `BEMP_Obj` (reference to another object). The screens header calls the same types `BDP_Int`, `BDP_Flt`, and so on.

Name templates can use tokens such as `<pn>` (parent name) and `<i>` (1-based index of this class).

### User specification (`US`)

The `US` field is the schema default for who supplies a value. An NRMF `RULE` can refine it per ruleset with `INPUTCLASS` ([Rules](rules.md#inputclass)).

| `US` | Input class |
|------|-------------|
| `Comp` | Compulsory |
| `Req` | Required |
| `CReq` | CondRequired |
| `Opt` | Optional |
| `Def` | Default |
| `Pres` | Prescribed |
| `NInp` | NotInput |

### BEMBase or `RULE NEW`

`RULE NEW` in an NRMF rule file can add a property that is not in BEMBase. Put properties that belong in the shared schema in BEMBase. Use `RULE NEW` for ruleset-only and reporting fields.

## Parent/child versus references

The model links objects in two ways. Parent/child is the ownership tree. A reference is a property that names another object.

| Mechanism | Set up by | Read with |
|-----------|-----------|-----------|
| Parent/child tree | The parent class names on the class `0` record, and the order objects are created | `Parent`, `SumChildren`, `ChildCount`, `ChildRef` |
| Named reference | A `BEMP_Obj` property assigned by object name (`FenConsRef`) | `FenConsRef:FenType`, `LocalRef`, `SumRevRef` |

An exterior wall can be a child of its space and also reference a construction. `BEM-Parent-Child.md` in the 'CBECC core' repository ([CBECC-software/cbecc](https://github.com/CBECC-software/cbecc)) describes the same split.

## Enumerations

Enumeration files list the legal symbols for a property and which symbol is the default.

| File | Used by |
|------|---------|
| `T24NRMF/T24N_YYYY BEMEnums.txt` | NRMF, one per year |
| `T24SFam/CAR25 BEMEnums.txt`, `CAR22 BEMEnums.txt` | SFam |
| `shared/BEMEnums_*.txt` | Shared CSE and residential lists |

Records, from the enums file header:

| Type | Meaning |
|-----:|---------|
| `0` | Start a symbol list for `Class:Property[index]` and give the default symbol's integer |
| `1` | Conditional list: use the following symbols when another property equals a match value; may give an overriding default. At most two `1` records follow a `0` |
| `2` | One choice: integer value and the symbol string the user sees |
| `3` | Include another enums file (`BEMEnums_Res HVACSys.txt` and the other shared fragments) |

Several `0` records in a row share the symbol list that follows. Avoid `&`, `/`, `<`, `"`, `>`, and super- or subscripts in symbol strings.

An `OPTION` block on an NRMF `RULE` is the rule-side equivalent. If a property has both, `OPTION` wins. SFam's `Symbols.txt` uses the same record layout for conditional lists ([Screens and side files](screens-and-side-files.md#symbolstxt)).
