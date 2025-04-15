# BrowserAudit Test Analysis for Q1 2025

## Analysis

We start the analysis for this quarted by looking at key aggregated statistics on how many different type of browsers (as measured by distinct User Agent strings) were tested, and the break down on passed, failed and skipped results.

##$# Aggregated test results

| month      | distinct user agents | suite executions|    pass |   warn |  crit |   skip |  pass % |   warn % |   crit % |
|------------|----------------------|-----------------|---------|--------|-------|--------|---------|----------|----------|
| 2025-01-01 |                  412 |             3406| 1328941 | 122229 |  2520 |  10355 | 91.4185 |      8.4082 |      0.1734 |
| 2025-02-01 |                  434 |             3651| 1400746 | 133408 |  3983 |  11900 | 91.0677 |      8.6733 |      0.2589 |
| 2025-03-01 |                  531 |             5045| 1959156 | 183029 |  5318 |  18912 | 91.2295 |      8.5229 |      0.2476 |
| Q1         |                 1377	|            12102| 4688843	| 438666 | 11821 |  41167 | 91.2345 |      8.5355 |  	  0.2300 |

We can see that the % figures are fairly stable, with very low (significantly less than 1%) critical failures. We note a significant further dip in January, with corresponding increase in pass and warning rates. There is not apparent reason for the dip, we assume it is just part of the variability.

Drilling deeper into the data, in Q1 we observed 918 User Agents (66%) with 0 critical failures, as part of 3867 test suite executions, and 51 User Agents (4%) with more than 1% critical faliures, within 516 test suite executions.

We have looked into the User Agents that triggered critical failures, in order to determine if there were vulnerabilities to report in current mainstream browsers.
Based on StatCounter’s global browser market share data (April 2025) and OS-specific breakdowns, we focussed on recent and latest versions of
Chrome, Safari, Edge and Firefox, on dektop (Windows/macOS/Linux) and mobile (Android, Safari).
None of the combinations considered suffered from consistent critical failures. Occasional failures turned out to be anomalies as they were not reproduced in subsequent visits by the same browser/platform.

Browsers with the highest numbers of repreated failures tended to belong to two main categories: old browser/plaftorms or browsers in development.
The worst performer was "PrivacyBrowser/1.0" on unknown OS/platform, with 23.43% critical failures. Another typical example was Firfox 50.0 on Windows 7 with with 22.66% failures.

We also looked into what tests failed more often, and the top 5 were related to cookie scope, both path and domain. These were confirmed as still relevant tests, with security impact, justifying their *critical* classification. 



## Statistics


### Failing test categories

Across Q1 2025, the Response Headers and Request Headers categories consistently showed the highest proportion of failing tests, both hovering around 0.25–0.30%. This suggests that the most common implementation gaps remain in areas tied to HTTP header security controls, which directly influence transport security, framing restrictions, and referrer handling. While Content Security Policy (CSP) ranks third in overall failure rate, its subcategory failures—particularly frame-ancestors and manifest-src—are both prevalent and critical, pointing to weaknesses in embedding and resource restriction rules.

#### Categories with Highest % of Failing Tests

| Month   | Response Headers | Request Headers | Content Security Policy | Cross-Origin Resource Sharing | Same-Origin Policy |
|---------|------------------|-----------------|--------------------------|--------------------------------|--------------------|
| Jan     | 0.295%           | 0.247%          | 0.165%                   | 0.031%                         | 0.008%             |
| Feb     | 0.299%           | 0.252%          | 0.168%                   | 0.032%                         | 0.012%             |
| Mar     | 0.295%           | 0.255%          | 0.166%                   | 0.032%                         | 0.011%             |
| **Q1**  | **0.297%**       | **0.252%**      | **0.167%**               | **0.032%**                     | **0.010%**         |

At the subcategory level, the dominance of Strict-Transport-Security (HSTS) failures—at roughly 0.58%—is notable. Given HSTS’s role in preventing protocol downgrade attacks and ensuring HTTPS enforcement, this failure rate is disproportionately high relative to other security directives. The persistence of frame-ancestors and Referrer-Policy issues just above 0.50% highlights continued misconfigurations or omissions in controlling document embedding and referrer leakage. The report-uri and manifest-src failures, though slightly lower, indicate that reporting endpoints and application manifest restrictions are frequently neglected or improperly specified.

#### Subcategories with Highest % of Failing Tests

| Month   | Strict-Transport-Security | frame-ancestors | Referrer-Policy | report-uri | manifest-src |
|---------|---------------------------|-----------------|-----------------|------------|--------------|
| Jan     | 0.581%                    | 0.503%          | 0.494%          | 0.417%     | 0.404%       |
| Feb     | 0.582%                    | 0.505%          | 0.503%          | 0.418%     | 0.407%       |
| Mar     | 0.577%                    | 0.504%          | 0.509%          | 0.429%     | 0.406%       |
| **Q1**  | **0.580%**                 | **0.504%**      | **0.503%**      | **0.422%** | **0.406%**   |

Overall, the data shows that the highest-risk gaps are concentrated in header-based mechanisms and policy enforcement directives, many of which form the first line of defense against common classes of web exploitation. The minimal month-to-month variance suggests these are not transient implementation bugs but entrenched configuration or standards-compliance issues across browsers under test. Addressing these specific directives would yield a disproportionately high improvement in security conformance scores.


### Browser visits and failures breakdown

In Q1 2025, the execution volume data shows a clear dominance of mainstream, up-to-date desktop browsers on Windows 10. Firefox 135.0 leads with 745 complete test suite runs, followed closely by multiple Chrome releases (132.0, 134.0, and 133.0) in the 569–604 range. Firefox 136.0 closes the top five with 499 runs. This distribution indicates that BrowserAudit testing activity is concentrated among a small set of stable, widely deployed desktop browser versions, which are likely being tested repeatedly by security-conscious users, QA teams, or automated CI pipelines.

#### Most Common Browser/OS/Platform Combinations by Test Suite Executions

| Browser & Version           | OS          | Platform | Executions |
|-----------------------------|-------------|----------|------------|
| Firefox 135.0               | Windows 10  | desktop  | 745        |
| Chrome 132.0.0.0             | Windows 10  | desktop  | 604        |
| Chrome 134.0.0.0             | Windows 10  | desktop  | 592        |
| Chrome 133.0.0.0             | Windows 10  | desktop  | 569        |
| Firefox 136.0               | Windows 10  | desktop  | 499        |

In contrast, the highest failure-rate list, restricted to browsers with at least 1000 executed tests, features a very different set of browsers. PrivacyBrowser 1.0 tops the list at 0.807%, well above the rest. The remaining entries, all between 0.301% and 0.322%, include older or less common engines such as monoclesbrowser, Basilisk, and Chrome Webview, as well as Chrome 121.0.0.0 on Windows 10. While these percentages are small in absolute terms, they still represent consistent gaps across hundreds of individual test cases. This indicates that, for these platforms, certain security standards are systematically under-implemented compared to the mainstream browsers dominating execution counts.

#### Browser/OS/Platform Combinations with Highest % Failure Rates (≥1000 samples)

| Browser & Version                     | OS         | Platform | Failure Rate (%) |
|----------------------------------------|------------|----------|------------------|
| PrivacyBrowser 1.0                     | —          | —        | 0.807%           |
| Chrome 121.0.0.0                       | Windows 10 | desktop  | 0.322%           |
| monoclesbrowser 1.0                    | —          | —        | 0.309%           |
| Chrome Webview 133.0.6943.121          | GNU/Linux  | desktop  | 0.305%           |
| Basilisk 20250220                      | Windows 10 | desktop  | 0.301%           |
