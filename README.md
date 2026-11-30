# Grant Review Kit

Compare a funder's questions with your nonprofit's records. The kit drafts supported answers and shows exactly what still needs a document or decision. It contains one Codex skill and uses the materials you choose for each review. Installation adds no server, account connection, scheduler or submission tool.

## Install

Extract the complete marketplace folder, including its hidden `.agents` directory. From the extracted folder, run these commands with the Codex CLI:

```sh
codex plugin marketplace add "$PWD"
codex plugin add grant-review-kit@grant-review-tools
```

Open a new conversation and select **Grant Review Kit**. Give it the official guidelines or an excerpt, the actual questions and a short program description your organization has approved. Include any approved amount or restriction that applies to this opportunity. You can begin with public materials and add a redacted excerpt when a question needs more support.

## Try a fictional example

Paste the following into a conversation with the kit selected. All names, terms and figures in this exercise are fictional.

> Review Harbor Study Circle's application to the Lantern Learning Fund. Use only these excerpts.
>
> Fund guidelines, practice cycle, section 1: North Harbor nonprofits may request up to $4,000 for existing youth tutoring. Applications are free. The two required fields are “Describe the activity” (35 words maximum) and “Amount requested.”
>
> Applicant program brief, practice cycle, page 1: Harbor Study Circle is a North Harbor nonprofit. Volunteers run an after-school homework group for middle school students at the neighborhood library. The group uses notebooks and math workbooks. No request amount has been approved for this fund.

A review of these materials should produce answers like these:

| Required field | Draft or remaining decision | Evidence |
| --- | --- | --- |
| Describe the activity | Volunteers run an after-school homework group for middle school students at the neighborhood library. Students use notebooks and math workbooks. | Program brief, page 1. 20 of 35 words. |
| Amount requested | An authorized applicant representative needs to approve the amount for this fund. The $4,000 ceiling is the funder's limit. | Fund guidelines, section 1, and program brief, page 1. |

The organization and activity match the stated eligibility rules. The fee is zero in the example. The amount still needs a decision before the application is ready for review. For a real application, include a dated official source and verify the live deadline and submission channel.
