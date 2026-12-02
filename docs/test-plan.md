# Test Plan — Genie App (جني), Version 1

## 1. Product
Genie is an Android app that helps residents of Egypt's new cities find and manage local services
from one place: browse providers and offers, send service requests, track them, and manage a profile.

## 2. Scope
End-to-end testing of the core modules: Authentication (login, sign-up, forgot / reset password,
social and guest login), Home, Search, Categories, Providers (listing, details, reviews), Favorites,
Offers and coupons, Account management (edit profile, change password, change city), and App info.

## 3. Test types
| Type | Tool | Cases |
|------|------|------:|
| Functional and non-functional (manual) | Android device | 141 |
| API | Postman | 174 |
| Performance (load, throughput, stress, app metrics) | JMeter + device | 16 |
| UI/UX review against the XD design | Android device | 68 findings |

## 4. Test environment
- Device: Samsung M12 (6.5"), Android
- API client: Postman · Load tool: Apache JMeter · Tracking: JIRA / Google Sheets
- Design reference: Adobe XD screens

## 5. Test design techniques
Equivalence partitioning and boundary values on input fields (name length, phone prefixes, passwords),
negative and edge cases (spaces-only input, duplicates, rapid taps, keyboard overlap),
and security-minded API checks (expired and reused tokens, HTTP vs HTTPS, injection strings).

## 6. Entry and exit criteria
- **Entry:** build installed on the test device, API collection available, test account created.
- **Exit:** every planned case executed, every failure logged as a defect with severity and priority,
  summary report delivered.

## 7. Requirement Traceability Matrix (RTM)
Counts come from the Requirement ID column of each suite.

| Module | Requirement | Req ID | Functional TCs | API TCs | UI/UX checks (defects) |
|---|---|---|---:|---:|---:|
| Authentication | Login | RQ1 | 16 | 15 | 12 |
| Authentication | Register | RQ2 | 25 | 44 | 7 |
| Authentication | Social Login | RQ3 | 8 | — | — |
| Authentication | Forgot Password | RQ4 | 8 | — | 11 |
| Home | Home Page | RQ5 | 8 | — | — |
| Home | Featured Providers | RQ6 | — | — | — |
| Home | Featured Offers | RQ7 | — | — | — |
| Categories | Categories | RQ8 | — | — | — |
| Categories | Sub Categories | RQ9 | — | — | 7 |
| Search | Search Providers | RQ10 | — | — | — |
| Search | Filter Providers | RQ11 | — | — | — |
| Providers | Provider Listing | RQ12 | — | 16 | — |
| Providers | Provider Details | RQ13 | — | 8 | 5 |
| Offers | Offers Listing | RQ14 | — | 18 | 2 |
| Offers | Offer Details | RQ15 | — | 8 | — |
| Offers | Coupons | RQ16 | — | — | 3 |
| Favorites | Favorite Providers | RQ17 | — | — | 2 |
| Notifications | Notifications Center | RQ18 | — | — | — |
| Profile | View Profile | RQ19 | — | 13 | — |
| Profile | Edit Profile | RQ20 | — | 28 | — |
| Profile | Change Password | RQ21 | 56 | 15 | 9 |
| Profile | Change City | RQ22 | 20 | 9 | 2 |
| About & Information | About App | RQ23 | — | — | — |
| About & Information | Privacy Policy | RQ24 | — | — | 4 |

Requirements with no linked case in this version are candidates for the next test cycle.
