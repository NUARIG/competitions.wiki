Question|Type|Keep?|Note
---|---|---|---
**BASIC**
submission_title|character varying(255)|Yes|What shows in index pages
abstract|text|Yes|Should we limit to number of characters
**Documents**
applicant_biosketch_document_id|integer
application_document_id|integer
budget_document_id|integer
NIH|Other Support Document?
**Committees/Approvals**
is_human_subjects_research|boolean
is_irb_approved|boolean
irb_study_num|character varying(255)
is_iacuc_approved|boolean
iacuc_study_num|character varying(255)
effort_approver_username|character varying(255)
department_administrator_username|character varying(255)
committee_review_approval|boolean
**Research Type**
use_stem_cells|boolean
use_embryonic_stem_cells|boolean
use_vertebrate_animals|boolean
use_va|boolean
**Research Description**
is_new|boolean
not_new_explanation|text
is_conflict|boolean
conflict_explanation|text
type_of_equipment|character varying
**Budget**
direct_project_cost|double precision
other_funding_sources|text
cost_sharing_amount|double precision
cost_sharing_organization|text
received_previous_support|boolean
previous_support_description|text
total_amount_requested|double precision
**ADDITIONAL QUESTIONS**
Key Personnel
team_members?
