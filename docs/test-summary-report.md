# Test Summary Report — Genie App (جني), Version 1

## 1. Overview
Manual functional, API and performance testing of the Genie Android app, plus a UI/UX review against the Adobe XD design.
Scope, environment, techniques and traceability are in the [test plan](test-plan.md).

| Item | Value |
|------|-------|
| Environment | Samsung M12 (6.5"), Android 11 · Postman · Apache JMeter |
| Test basis | 24 requirements in 10 modules, and the Adobe XD screens |

## 2. Execution summary

| Test type | Executed | Passed | Failed | Pass rate |
|-----------|---------:|-------:|-------:|----------:|
| Functional and non-functional | 141 | 80 | 61 | 56.7% |
| API | 174 | 98 | 76 | 56.3% |
| Performance | 16 | 15 | 1 | 93.8% |
| **Total** | **331** | **193** | **138** | **58.3%** |

Blocked or not run: 0.

## 3. Defect summary

| Source | High | Medium | Low | Total |
|--------|-----:|-------:|----:|------:|
| [Functional](../bug-reports/functional-bugs.csv) | 17 | 26 | 18 | 61 |
| [API](../bug-reports/api-bugs.csv) | 15 | 61 | 0 | 76 |
| [Performance](../bug-reports/performance-bugs.csv) | 0 | 1 | 0 | 1 |
| [UI/UX](../bug-reports/ui-ux-bugs.csv) | 3 | 5 | 60 | 68 |
| **Total** | **35** | **93** | **78** | **206** |

All 206 defects are open. No retest was part of this version.

## 4. Main findings

| Area | Finding | Examples |
|------|---------|----------|
| Session handling | Expired tokens are accepted by protected endpoints | BUG-155, BUG-163, BUG-171 |
| Account verification | An unverified account can log in | BUG-070, BUG-030 |
| Input validation | Names and passwords made only of spaces are accepted, and invalid phone numbers | BUG-086, BUG-087 |
| Account management | Account deletion and password reset do not complete | BUG-097, BUG-128 |
| Transport security | Endpoints are served over plain HTTP | BUG-158, BUG-186 |
| Performance | All API timings met their targets. Images load slowly on a throttled 3G network | BUG-206 |

## 5. Exit criteria

| Criterion | Status |
|-----------|--------|
| Every planned case executed | Met |
| Every failure logged as a defect with severity and priority | Met |
| Summary report delivered | Met |

## 6. Not covered in this version
- Requirements with no functional case, API case or design check: Home Page, Featured Providers, Featured Offers, Sub Categories, Search Providers,
  Filter Providers, Favorite Providers and Notifications Center.
- iOS, and Android devices other than the Samsung M12.

## 7. Conclusion and recommendation
The build is not recommended for release while 35 High severity defects are open.

1. Fix session handling, account verification and input validation first.
2. Retest the fixes and run a regression on Authentication and Profile.
3. Cover the untested requirements in the next cycle.
