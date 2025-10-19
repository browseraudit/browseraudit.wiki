# BrowserAudit Test Analysis for Q3 2025

## Analysis

We start this quarter’s analysis by examining key aggregate statistics on test activity and results across the three months of Q3 2025. As in previous reports, the metrics reflect the number of distinct browser types (unique User Agent strings), total suite executions, and the breakdown of pass, warning, critical, and skipped tests.

#### Aggregated test results

| month      | distinct user agents | suite executions | pass | warn | crit | skip | pass % | warn % | crit % |
|------------|----------------------|------------------|------|------|------|------|--------|--------|--------|
| Jul | 428 | 3707 | 1,450,415 | 133,892 | 2,179 | 11,185 | 91.4231 | 8.4395 | 0.1373 |
| Aug | 447 | 3833 | 1,492,039 | 137,836 | 2,679 | 11,990 | 91.3929 | 8.4430 | 0.1641 |
| Sep | 466 | 3544 | 1,385,284 | 125,213 | 1,762 | 11,909 | 91.6036 | 8.2799 | 0.1165 |
| **Q3** | **1341** | **11084** | **4,327,738** | **396,941** | **6,620** | **35,084** | **91.47** | **8.38** | **0.1393** |

Performance stability remained high in Q3, with pass rates clustered tightly around 91.4–91.6%. Warning and critical percentages remained nearly unchanged relative to Q2, suggesting a continued equilibrium in test suite coverage and browser compliance. The slightly lower critical rate in September may indicate short-term improvements in stable releases.

Q3 recorded 1,341 distinct User Agents, up from 1,288 in Q2—an increase of roughly 4%. This growth implies more diversity in browser testing, possibly due to new beta and developer versions entering circulation. Despite broader diversity, the incidence of severe failures declined, reinforcing that modern browsers remain resilient.

Analysis of the 6,620 critical failures shows a familiar pattern: the majority stemmed from repeated issues in outdated or experimental browsers. 72% of critical events came from fewer than 4% of User Agents. The rest of the population—particularly mainstream browsers—exhibited strong consistency, with no reproducible vulnerabilities in current stable Chrome, Edge, Firefox, or Safari builds across major platforms.

## Statistics

### Failing test categories

In Q3 2025, the dominant failing categories remained consistent with prior quarters. Response Headers and Request Headers again topped the chart with average fail ratios of roughly 0.30 and 0.25 respectively. Content Security Policy continues to hold third place, while cross-origin and same-origin categories remain low and stable.

#### Categories with Highest % of Failing Tests (2025 Q3)

| Month | Response Headers | Request Headers | Content Security Policy | Cross-Origin Resource Sharing | Same-Origin Policy |
|--------|------------------|-----------------|--------------------------|-------------------------------|--------------------|
| Jul | 0.299% | 0.248% | 0.166% | 0.032% | 0.006% |
| Aug | 0.299% | 0.250% | 0.165% | 0.031% | 0.007% |
| Sep | 0.293% | 0.249% | 0.163% | 0.032% | 0.005% |
| **Q3** | **0.297%** | **0.249%** | **0.164%** | **0.032%** | **0.006%** |

The small but consistent improvement in Response Header failures suggests slow alignment across browsers on header validation and enforcement, though Request Header compliance remains flat. CSP-related failures continue to reveal implementation inconsistencies, especially around enforcement of embedded resource policies. No emerging regressions were detected in SOP or CORS enforcement, indicating those remain well-stabilized.

#### Subcategories with Highest % of Failing Tests (2025 Q3)

| Month | Strict-Transport-Security | frame-ancestors | Referrer-Policy | report-uri | manifest-src |
|--------|---------------------------|-----------------|-----------------|-------------|---------------|
| Jul | 0.587% | 0.503% | 0.495% | 0.435% | 0.403% |
| Aug | 0.586% | 0.503% | 0.499% | 0.417% | 0.404% |
| Sep | 0.579% | 0.503% | 0.498% | 0.426% | 0.403% |
| **Q3** | **0.584%** | **0.503%** | **0.498%** | **0.426%** | **0.403%** |

HSTS (Strict-Transport-Security) remains the most problematic subcategory, with over half of tests failing. This is a systemic issue rather than regression—browser defaults and developer configuration practices appear unchanged. The persistence of `frame-ancestors` and `Referrer-Policy` failures underlines incomplete adoption of modern framing and data-leakage protections. The `report-uri` directive still fails in over 40% of cases, confirming that telemetry and violation reporting endpoints remain largely unconfigured across the web ecosystem.

In summary, the structural weaknesses identified in earlier quarters persist. Q3’s data confirms that while browser-level compliance is stable, web developer adoption of core header protections lags, especially around HSTS and reporting directives. Correcting these areas would yield disproportionate gains in web security robustness.

## Browser visits and test failures

In Q3 2025, BrowserAudit activity became even more concentrated among recent Chrome and Firefox desktop releases on Windows 10, with a sharp rise in total execution counts. Chrome 138.0.0.0 more than doubled the typical top-performer volume seen in previous quarters, reaching 1,042 full suite runs—an unusually high figure that suggests either increased automation or coordinated institutional testing. Chrome 139.0 and 140.0 follow with 603 and 465 executions, maintaining Chrome’s dominance in both share and recency. Firefox 140.0 and 141.0 enter strongly at fourth and fifth place, each exceeding 420 runs, indicating renewed parity in testing attention between Chrome and Firefox ecosystems. 

The absence of mobile, Linux, or macOS browsers in the top five continues to confirm that BrowserAudit’s most intensive usage remains desktop-centric, but the absolute rise in execution volume points to broader adoption of automated or CI-integrated testing during this quarter.

#### Most Common Browser/OS/Platform Combinations by Test Suite Executions

| Rank | Browser & Version | OS | Device | Executions |
|------|-------------------|----|---------|-------------|
| 1 | Chrome 138.0.0.0 | Windows 10 | desktop | 1042 |
| 2 | Chrome 139.0.0.0 | Windows 10 | desktop | 603 |
| 3 | Chrome 140.0.0.0 | Windows 10 | desktop | 465 |
| 4 | Firefox 140.0 | Windows 10 | desktop | 452 |
| 5 | Firefox 141.0 | Windows 10 | desktop | 421 |

#### Browser/OS/Platform Combinations with Highest % Failure Rates (≥100 samples)

Failure distribution again highlights niche or non-default configurations. Edge continues to exhibit comparatively higher failure rates, especially on certain Windows 10 builds, likely due to differing experimental flag settings or policy controls in developer environments. Mobile Chrome on Android 10 remains unreliable, reflecting ongoing fragmentation in Android WebView and browser implementations.

Overall, Q3 data suggests system stability but no meaningful reduction in structural web security misconfigurations. Future gains will depend more on developer-side adoption of best practices than on browser vendor changes.

| Rank | Browser & Version | OS | Device | Failure % |
|------|-------------------|----|---------|------------|
| 1 | Microsoft Edge 138.0.0.0 | Windows 10 | desktop | 0.5573 |
| 2 | Chrome Mobile 138.0.0.0 | Android 10 | smartphone | 0.5407 |
| 3 | Microsoft Edge 140.0.0.0 | Windows 10 | desktop | 0.2997 |
| 4 | Chrome 138.0.0.0 | GNU/Linux | desktop | 0.2114 |
| 5 | Chrome Mobile 140.0.0.0 | Android 10 | smartphone | 0.1986 |
