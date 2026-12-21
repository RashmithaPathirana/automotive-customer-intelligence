# Ford Ranger vs Toyota HiLux

**Automotive Customer Intelligence Analytics** · Australia · Independent portfolio project

Which ownership concerns warrant further investigation, and how sensitive are those conclusions to the way comments are counted?

## Current scope

The interactive example uses fictional observations. Open [index.html](index.html) locally in a browser with [style.css](style.css) beside it. No API key, account or installation is needed.

| Method | Calculation | Positive share |
| --- | --- | ---: |
| Weight each comment equally | (72 + 2) / (90 + 10) | 74% |
| Weight each review equally | (80% + 20%) / 2 | 50% |

The 24 percentage point difference comes from the weighting rule. Neither number estimates customer satisfaction with the Ranger or HiLux.

## Research plan

- Compare similar model years, powertrains, vehicle configurations and review types.
- Check feature-level sentiment labels against a manually coded sample. Keep dictionary themes and model topics separate.
- Report denominators and limitations. Track each finding to an action, a validation step or a reason for deferral.

The proposed private research client would use Python in Google Colab. YouTube data access, derived metrics, aggregation across channels and release of results depend on applicable permissions. This repository contains no live YouTube API integration or real customer records.

[Privacy policy](privacy.html) · [Terms of use](terms.html) · [Project questions](https://github.com/RashmithaPathirana/automotive-customer-intelligence/issues)

Independent educational project. No affiliation with the manufacturers or platforms discussed.
