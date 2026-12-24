# KeyQuay 1.0

[配布ZIPをダウンロード](./KeyQuay-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Local YAML implicit-key collapse review

Three settings in a YAML configuration have keys on, true and 1. Under the actual PyYAML SafeLoader, on and true are boolean true; Python also considers True equal to integer 1 in dictionaries. A value can disappear even though all three physical entries remain in the source. Under a YAML 1.2 Core model, on stays a string, and the typed boolean and integer are distinct, but a Python host might still collapse the latter two when materializing a dictionary.

KeyQuay inventories every **physical mapping entry before dictionary construction**, compares three clearly separated key equality policies, identifies overwritten values, and can quote explicitly selected keys to pin them as literal strings in a separate file. It does not guess whether any key should be a string or rewrite unselected values and keys.

## Quick start

Python 3.10+ and PyYAML (free; verified with 6.0.3 and 6.0.2). Use an existing trusted installation or obtain PyYAML from its official package index if necessary; the app itself has no network, account or fee. Extract the whole ZIP.

~~~sh
python key_quay.py audit examples/generated/source.yaml
python key_quay.py prepare examples/generated/source.yaml examples/generated/plan.json my-prepared.yaml
python key_quay.py audit my-prepared.yaml
~~~

The synthetic configuration includes on/true/1, legacy octal-looking 010, decimal 8, explicit Core octal 0o10, a quoted "8", and a nested flow mapping. The first audit reports three legacy-Python collision groups, one typed Core duplicate group, and two Core-Python-host collision groups. The supplied plan pins six explicitly selected literal keys, resulting in zero collision groups under all three models. The unselected scalar value on still differs between the two resolution models. Both audits therefore intentionally exit 3; the scoped prepare succeeds, and is not an approval of configuration equivalence or a deployment action.

## Review your configuration

1. Use a trusted local YAML file in the limited profile below. Run audit. The result includes exact SHA-256, physical key IDs, literal/source lexeme, line and column, actual legacy tag/value, Core tag/value, and collision groups.
2. Read all conflicting entries and the constructed effective values. A hidden physical entry can reappear when a key is quoted. Verify the source of the intended string identity rather than assuming every implicit key should be quoted.
3. Copy the example plan with the exact source hash and each reviewed physical key ID/literal pair:

~~~json
{
  "source_sha256": "copy source_sha256 from the audit",
  "keys": [
    {"key": "$/m1/k", "literal": "on"},
    {"key": "$/m3/k", "literal": "1"}
  ]
}
~~~

The path notation is physical and positional, not an ordinary semantic JSON Pointer: root $, first mapping entry /m1, /k for its key, /v for its value; /s1 for the first sequence item. Counts are one-based. Thus $/m1/v/s2/m3/k is the third physical key inside the second sequence item under the first root mapping entry. This works even when an earlier key was overwritten by the constructed mapping. Path stability is bound to your exact source bytes, not inferred across revisions.

4. Run prepare with the same source and plan, and a new output pathname. A selected single-line plain key must be its exact literal source span. It is replaced with a double-quoted JSON-compatible YAML string. An already quoted, aligned, noncolliding selected key is a no-op. All selected keys must be noncolliding afterwards under all three policies; a pin that creates or retains a collision aborts the entire preparation. Other existing warnings may remain.
5. The copy is re-parsed, all physical node kinds/values and unselected keys/values are checked, and actual SafeLoader / available CSafeLoader construction is compared to the model. Bytes outside the selected key lexeme spans are verified identical, including all comments and line endings. A no-op request copies input byte-for-byte. Open the new copy, audit again and check the actual application before use. Output is an intentional semantic change to string keys, including changed reachability of formerly overwritten entries. It is not necessarily a behavior-preserving configuration migration.

Exit 0 for audit = no tracked key/value drift/collision in the subset; 3 = complete receipt requiring review; prepare exit 0 = selected string pins verified, possibly remaining unselected findings; 2 = refused/error. stdout JSON, stderr diagnostic. Output creation is exclusive (no overwrite). Use a new report pathname for stdout redirection. Never redirect onto the source. Source files are read only.

## Three equality policies

| Policy | Resolution | Key equality / collision evidence |
|---|---|---|
| legacy_python | Actual PyYAML SafeLoader implicit tag resolution | Python dictionary equality, including bool/int equal values. Observed first retained key object and last assigned value. |
| core_typed | Restricted YAML 1.2.2 Core tag/value model | Equal tag and canonical value means duplicate typed key. No winner assumed: duplicate keys violate the uniqueness model. |
| core_python | The same restricted Core resolution, constructed through a configured PyYAML SafeLoader/CSafeLoader host | Python dictionary equality again. Models a host-level collapse; not a claim about all Core consumers. |

The actual standard PyYAML constructor and LibYAML-backed CSafeLoader (if installed) must agree with the explicit legacy model. A separately configured loader uses only the supported Core integer/boolean/null/string resolvers and integer constructor; its native Python result must agree with the explicit Core-host model. This is **not a separate full YAML 1.2 parser implementation**, nor proof that a particular application uses these exact rules.

Each scalar records its typed value, so string "1", integer 1 and boolean true are distinct representations even if one host collapses two. The legacy and modeled Core Python collision groups list the physical first retained key ID and last value winner ID. Core typed groups report only duplicate members, never a winner. The receipt also lists physical scalar **values** with resolution drift, and both native constructed trees with typed keys to expose lost entries. Value drift is never repaired by KeyQuay. Equal displayed text is not sufficient to establish equal semantics.

Core 1.2 admitted plain resolutions: null/Null/NULL/~ or empty ordinary value; true/True/TRUE and false/False/FALSE; signed decimal (including 010), unsigned 0o octal and 0x hexadecimal; other admitted non-float plain tokens are strings. Quoted and block scalar values are strings. PyYAML's actual old resolution can differ (e.g. yes/on, 010, 0b10, sexagesimal 1:20, underscore numerals); this is not a claim that PyYAML exactly implements all YAML 1.1 rules. Value comparison is exact typed equality, not Python loose equality. For example, 8 versus 10 differs, and bool true versus int 1 differs in typed evidence.

## Primary sources and existing work

- [YAML 1.2.2 §10.3.2 Core tag resolution](https://yaml.org/spec/1.2.2/#1032-tag-resolution) and [changes from 1.1](https://yaml.org/spec/1.2.2/ext/changes/) provide the specified Core scalar resolution distinctions (yes/on strings, decimal leading zero, explicit 0o octal). [YAML representation model](https://yaml.org/spec/1.2.2/#321-representation-graph) defines mapping key uniqueness and tag/canonical equality.
- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation) describes parsing/representation events, implicit resolution and SafeLoader. Its [resolver](https://github.com/yaml/pyyaml/blob/main/lib/yaml/resolver.py) and [constructor](https://github.com/yaml/pyyaml/blob/main/lib/yaml/constructor.py) implement observed legacy resolution and mappings. [Python dict documentation](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict) explains interchangeability of equal keys such as 1 and True.
- MergeHarbor in this portfolio addresses YAML anchor/merge provenance and carries selected inherited scalar **values**; it rejects non-string keys and YAML 1.2 declarations. MemberReceipt covers JSON duplicate keys. README inventory and Masanori-Spec YAML 1.2 repository search found no direct duplicate. KeyQuay's concrete workflow difference is pre-construction physical-key/three-policy collision evidence, selective literal-key pinning, and full post-check. It is not a new YAML parser or a market novelty/demand claim.

## Bounded profile

Trusted UTF-8 without BOM, no mixed LF/CRLF or bare CR, exactly one YAML document with root mapping, 256 KiB max. Limits: 15,000 parsing events, 40 nesting levels, 10,000 nodes including keys, 4,096 characters per scalar, int magnitude ≤10^15, ≤100 selected keys and 64 KiB plan. No explicit tags, directives, aliases, anchors, merge keys, arbitrary object constructors, complex/empty/multiline/block-style keys, float or timestamp values/keys, nonfinite numbers, decoded NUL or invalid Unicode. Duplicate physical scalar keys are deliberately allowed for review, but not accepted as safe. Maps/sequences may be nested and block/flow style. Strings can be quoted; physical plain keys can be pinned when their source span equals the literal exactly. Other syntaxes refusal rather than partial guesses.

No environment lookup, include, network, execution of configuration, actual deployment, application-specific JSON schema checking, arbitrary YAML 1.1/1.2 dialects or external parser. The full output includes parsed values which can contain secrets, names or local configuration; keep it local and do not upload it casually. The included data are entirely synthetic. Actual YAML 1.2 consumer, other OS, real organizational configurations and demand not verified.

## Verification

~~~sh
python tests/oracle.py
python tests/guards.py
python tests/fixtures.py rebuilt-examples
~~~

Each Python 3.12.16/PyYAML 6.0.3 and Python 3.13.5/PyYAML 6.0.2: 120 generated configurations, 2,236 physical keys, 667 typed key drifts and 866 scalar value drifts; independent known literal/type matrix and pairwise equality oracle found 239 legacy Python, 191 Core typed and 200 Core Python collision groups. 432 selected string pins (350 changed), 120 prepared copies, 19 exact no-op copies. 240 extra actual SafeLoader and 240 extra actual CSafeLoader replay checks per runtime, in addition to the application's model/native construction checks including configured Core host. 52 CLI refusal/control scenarios. Randomized final suite used the public main entry function in process; sample generation and guards exercised the actual command-line process as well. No existing input changed. See verification/ for exact deterministic counts.
