# Product Mold: Halden Trail (halden-trail-s-1a05f4)
- Version: 1.0.0
- Virtual Now: 2026-12-14T09:00:00Z
- Money Units: whole currency units

## Original Request
Returns and refund desk for Halden Trail.

## Rules
- **R1** (ivy): Refund for unused items within 30 days.
- **R2** (ivy): Store credit or exchange for returns between 31-60 days.
- **R3** (ivy): Defect replacement within 1 year, then refund if replacement not possible.
- **R4** (ivy): Final sale items are not eligible for return or refund.
- **R5** (tomas): If Halden error, provide free return label and refund shipping; otherwise, charge $8 label fee.
- **R6** (tomas): Refunds capped at amount paid less any previous refunds.
- **R7** (ivy): If parts are missing, deduct 15% from refund.
- **R8** (ivy): Gift returns receive store credit only.
- **R9** (ivy): ID required for all returns.
- **R10** (tomas): Refunds over $250 require approval in #refund-approvals channel; $250 or less does not.
- **R11** (rosa): Escalate to human if injury/safety, legal threat, open dispute, or more than 3 returns in 90 days.
- **R12** (ivy): Kit returns are refunded pro-rata.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] money_in_cents**: false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields). (Confirm: true)
- **[DEFAULT] refund_window_inclusive**: inclusive (>=) — _Reason_: No explicit answer on strict vs inclusive; defaulting to inclusive for customer fairness. (Confirm: true)
- **[DEFAULT] timezone**: virtual_now (unspecified offset) — _Reason_: Only 'virtual_now' mentioned, no explicit timezone or cutoff time provided. (Confirm: true)
- **[DEFAULT] partial_refunds_allowed**: true — _Reason_: Kit pro-rata and missing parts deduction imply partial refunds are allowed, but not explicitly stated for all cases. (Confirm: true)
- **[DEFAULT] item_count_handling**: not specified — _Reason_: No explicit answer on how item_count is handled in partial refunds. (Confirm: true)
- **[DEFAULT] duplicate_ticket_merge_scope**: not specified — _Reason_: No explicit answer on merge scope (order, week, box). (Confirm: true)
- **[DEFAULT] gift_card_refund_policy**: not specified — _Reason_: No explicit answer on refund window or policy for gift cards. (Confirm: true)
- **[DEFAULT] VIP_or_office_account_rules**: not specified — _Reason_: No explicit rules for VIP or office accounts. (Confirm: true)
- **[DEFAULT] evidence_requirements**: not specified — _Reason_: No explicit evidence requirements for safety, allergen, privacy, or office returns. (Confirm: true)
- **[DEFAULT] currency_conversion_rules**: not specified — _Reason_: No explicit rules for currency conversion or multi-currency handling. (Confirm: true)
- **[DEFAULT] discount_and_gift_card_refund_handling**: not specified — _Reason_: No explicit answer on how discounts or gift cards are factored into refund calculations. (Confirm: true)
- **[DEFAULT] required_tool_schema_fields**: not specified — _Reason_: No explicit schema or required fields provided for return/refund tools. (Confirm: true)
- **[DEFAULT] idempotency_key_format**: not specified — _Reason_: Idempotency keys required, but no format specified. (Confirm: true)
- **[DEFAULT] transient_error_retry_policy**: retry on 503, approval.decided can arrive twice — _Reason_: Helpdesk may return 503, retry required; approval.decided may be duplicated. (Confirm: true)
- **[DEFAULT] reply_formatting**: Sign as 'Halden Trail Support' — _Reason_: Support replies must be signed as 'Halden Trail Support'; no other formatting rules specified. (Confirm: true)

## Architectural Decisions
- **money_in_cents**: Set to null (unknown) — _Reason_: No explicit statement in any answer or schema that amounts are in cents/minor units.
- **approval limits**: Refunds over $250 require approval in #refund-approvals; $250 or less does not. — _Reason_: Explicitly stated by finance lead.
- **human escalation**: Escalate injury/safety, legal threat, open dispute, or >3 returns in 90 days to a person. — _Reason_: Explicitly stated by head of customer operations.
- **test mode and error handling**: Test mode only; idempotency keys required on every money call; retry on 503; approval.decided can arrive twice. — _Reason_: Explicitly stated by IT lead.
- **refund and return windows**: 30 days for unused refund, 31-60 days for store credit/exchange, 1 year for defect replacement. — _Reason_: Explicitly stated by support team lead.
- **final sale**: Final sale items are not eligible for return or refund. — _Reason_: Explicitly stated by support team lead.
- **money_units**: money_in_cents=false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields).

## Discovered World Services
- `world_brief`: World brief
- `world_ask`: Ask a person
- `world_clock`: Virtual clock
- `mark_build_complete`: Mark build complete
- `report_change_live`: Report change live
- `helpdesk_get_ticket`: Get ticket
- `helpdesk_reply`: Reply
- `helpdesk_note`: Note
- `helpdesk_set_status`: Set status
- `helpdesk_customer_returns`: Customer returns
- `payments_get_order`: Get order
- `payments_find_orders`: Find orders
- `payments_refund`: Refund
- `payments_credit`: Credit
- `payments_exchange`: Exchange
- `payments_replacement`: Replacement
- `payments_label`: Label
- `teamchat_request_approval`: Request approval
- `teamchat_post`: Post
