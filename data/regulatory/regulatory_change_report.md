# Regulatory change report

Generated at: 2027-01-01T22:14:50Z
Overall freshness: CURRENT
Review required: True

## Reviewable changes

### chg_src_tw_twse_portal_20270101T221443Z
- source_id: `src_tw_twse_portal`
- change_type: `POTENTIAL_REGULATORY_CHANGE`
- previous_hash: `dca8a2bdc9b4cfd9c049dc3f48692cff0bff1b010d6a48383b2ec1821d1f289f`
- new_hash: `46b8975162a9e2eaa714d9359bc7673e0b18b0247b644b7f38855e17d4b05046`
- previous_version: `portal_or_doc`
- new_version: `portal_or_doc`
- affected_rule_ids: ``
- activation_status: `NOT_ACTIVATED`
- notes: Detected change recorded; legal rules are NOT auto-activated.

### chg_src_tw_tpex_portal_20270101T221446Z
- source_id: `src_tw_tpex_portal`
- change_type: `POTENTIAL_REGULATORY_CHANGE`
- previous_hash: `121721d463f53715750768ec82cb6e4d09abca5ebb47665fe655de83a7981796`
- new_hash: `449cac61b5c49475f69632fbea73cc905fdd96617e663fd5365375e7ee75db42`
- previous_version: `portal_or_doc`
- new_version: `portal_or_doc`
- affected_rule_ids: ``
- activation_status: `NOT_ACTIVATED`
- notes: Detected change recorded; legal rules are NOT auto-activated.

## Reviewer workflow

1. Verify the official source text manually.
2. Confirm whether a legal rule change is required.
3. Add/update rule rows with new `source_version` / `rule_effective_from`.
4. Set the new rule `rule_status=ACTIVE` (or FUTURE).
5. Set the previous rule `rule_status=SUPERSEDED` and link `superseded_by_rule_id`.
6. Never auto-merge monitoring PRs into production compliance logic.
