# Genie App — Manual, API & Performance QA

![Type](https://img.shields.io/badge/Testing-Manual%20%7C%20API%20%7C%20Performance-0A66C2)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![JMeter](https://img.shields.io/badge/JMeter-D22128?logo=apachejmeter&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)

Full QA cycle on **Genie (جني)**, an Android app for finding and managing services in Egypt's new cities:
test plan, requirement traceability, 331 executed test cases across functional, API and performance testing,
and 206 documented defects.

[▶ **Watch the project walkthrough**](https://drive.google.com/file/d/1yIW4JJjrsfS21NBMvgjkxfOnARQasqMp/view?usp=sharing)

---

## At a glance

| Total test cases | Passed | Failed | Pass rate | Defects logged | Requirements in RTM |
|---:|---:|---:|---:|---:|---:|
| **331** | 193 | 138 | 58.3% | **206** | 24 |

| Test type | Tool | Cases | Passed | Failed | Pass % |
|---|---|---:|---:|---:|---:|
| Functional & non-functional | Android device | 141 | 80 | 61 | 56.7% |
| API | Postman | 174 | 98 | 76 | 56.3% |
| Performance | JMeter + device | 16 | 15 | 1 | 93.8% |

| Defect report | Count | High | Medium | Low |
|---|---:|---:|---:|---:|
| [UI/UX (vs. XD design)](bug-reports/ui-ux-bugs.csv) | 68 | 3 | 5 | 60 |
| [Functional](bug-reports/functional-bugs.csv) | 61 | 17 | 26 | 18 |
| [API](bug-reports/api-bugs.csv) | 76 | 15 | 61 | 0 |
| [Performance](bug-reports/performance-bugs.csv) | 1 | 0 | 1 | 0 |

## What was tested and how

**1. Planning** — [Test plan](docs/test-plan.md) with scope, environment, entry/exit criteria and a
requirement traceability matrix across 24 requirements in 10 modules.

**2. Functional testing (141 cases)** — positive and negative scenarios on a real device: validation rules,
duplicates, spaces-only input, invalid phone prefixes, keyboard overlap, rapid repeated taps.
→ [functional-test-cases.csv](test-cases/functional-test-cases.csv)

**3. API testing with Postman (174 cases)** — sign-up, sign-in, profile, password, city, providers and offers
endpoints: status codes, response bodies, field validation, and security checks such as expired or
reused tokens, plain-HTTP access and injection strings.
→ [api-test-cases.csv](test-cases/api-test-cases.csv)

**4. Performance testing with JMeter (16 cases)** — response time, load (up to 50 concurrent users),
throughput, a stress ramp to 100 users, plus app launch time, memory and CPU on the device.
→ [performance-test-cases.csv](test-cases/performance-test-cases.csv)

**5. Defect reporting (206 defects)** — every failed case became a reproducible bug with steps, expected vs.
actual result, severity, priority and a screenshot or recording as evidence.

## Highlights from the findings

- **Duplicate data accepted:** sign-up accepts a phone number or email that already exists.
- **Validation gaps:** spaces-only names and passwords are accepted; wrong error messages on short names.
- **Session handling:** several protected endpoints accepted tokens that should no longer be valid.
- **Account actions:** "delete account" and "delete profile picture" did not behave as specified.
- **Performance:** all API timings met their targets under load; images load slowly on a throttled network.

> Reproduction steps for security-related findings are withheld from this public version.

**6. Reporting** — [Test summary report](docs/test-summary-report.md) with results, main findings, exit criteria,
what was not covered, and the release recommendation.

## Repository structure

```
docs/
  test-plan.md                 scope, environment, criteria, RTM
  test-summary-report.md       results, findings, recommendation
test-cases/
  functional-test-cases.csv    141 cases
  api-test-cases.csv           174 cases
  performance-test-cases.csv   16 cases
bug-reports/
  ui-ux-bugs.csv               68 defects
  functional-bugs.csv          61 defects
  api-bugs.csv                 76 defects
  performance-bugs.csv         1 defect
```

Test account details in the test data are replaced with placeholders.

---

**Zeyad Hatem Radwan** · Software Test Engineer ·
[QA Portfolio](https://github.com/ZeyadHatem/QA-Portfolio) ·
[LinkedIn](https://www.linkedin.com/in/zeyadhatem99/)
