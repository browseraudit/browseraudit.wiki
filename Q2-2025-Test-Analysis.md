# BrowserAudit Test Analysis for Q2 2025

## Analysis

We start the analysis for this quarted by looking at key aggregated statistics on how many different type of browsers (as measured by distinct User Agent strings) were tested, and the break down on passed, failed and skipped results.

#### Aggregated test results

| month      |   distinct user agents | suite executions|     pass |   warn |   crit |   skip |   pass % |   warn % |   crit % |
|------------|------------------------|-----------------|---------|--------|--------|--------|-------------|-------------|-------------|
| 2025-04-01 |                    421 | 3586 | 1389980 | 126563 |   2413 |  14706 |     91.5089 |      8.3322 |      0.1589 |
| 2025-05-01 |                    465 | 3756 | 1469274 | 134005 |   2792 |  11138 |     91.4825 |      8.3437 |      0.1738 |
| 2025-06-01 |                    402 | 3203 | 1251386 | 114611 |   2189 |   9308 |     91.4631 |      8.3769 |      0.16   |
| Q2         |                   1288 | 10545 | 4110640 | 375179 |   7394 |  35152 |     91.4855 |	    8.3499 |	    0.1646 |

The % figures are very stable, even more than in Q1, with a lower rate of critical failures each month. We suspect that this may be dominated by fewer visits by in-development browsers that can trigger ~100 critical failure per suite execution, as observed more frequently in Q1.

Drilling deeper into the data, in Q2 we observed 863 User Agents (67%) with 0 critical failures, as part of 4040 test suite executions, and 38 User Agents (3%) with more than 1% critical faliures, within 252 test suite executions.

We have looked into the User Agents that triggered critical failures, in order to determine if there were vulnerabilities to report in current mainstream browsers.
Based on StatCounter’s global browser market share data (August 2025) and OS-specific breakdowns, we focussed on recent and latest versions of
Chrome, Safari, Edge and Firefox, on dektop (Windows/macOS/Linux) and mobile (Android, Safari).
None of the combinations considered suffered from consistent critical failures. Occasional failures turned out to be anomalies as they were not reproduced in subsequent visits by the same browser/platform.

Browsers with the highest numbers of repreated failures tended to belong to two main categories: old browser/plaftorms or browsers in development.
This quarter the worst performer was Firefox 132.0 on Android 11, with 24.87% critical failures. This browser is still currently supported (should read EOL in September 2025) so we investigated further, but it turned out we did not need to report anything as all the failures were in one odd test suite run out of 8, where the other 7 runs had no critical failures. 
"PrivacyBrowser/1.0" on unknown OS/platform slipped two 3rd position, with 23.24% critical failures. 



## Statistics

### Failing test categories

In Q2 2025, the hierarchy of failing test categories remained almost identical to Q1, with Response Headers and Request Headers still dominating the failure rates at ~0.25–0.30%. The overall magnitudes shifted only slightly, suggesting that the weaknesses observed earlier in the year are persistent rather than seasonal or tied to specific browser releases. Content Security Policy failures remain the third most common, with a stable 0.164% average for the quarter, indicating that enforcement of script, resource, and embedding policies continues to be an under-implemented area.

#### Categories with Highest % of Failing Tests (2025 Q2)

| Month   | Response Headers | Request Headers | Content Security Policy | Cross-Origin Resource Sharing | Same-Origin Policy |
|---------|------------------|-----------------|--------------------------|--------------------------------|--------------------|
| Apr     | 0.296%           | 0.246%          | 0.164%                   | 0.031%                         | 0.007%             |
| May     | 0.294%           | 0.255%          | 0.163%                   | 0.031%                         | 0.008%             |
| Jun     | 0.294%           | 0.250%          | 0.164%                   | 0.031%                         | 0.007%             |
| **Q2**  | **0.295%**       | **0.250%**      | **0.164%**               | **0.031%**                     | **0.007%**         |

At the subcategory level, Strict-Transport-Security remains the most frequently failing individual directive, unchanged at 0.580% for Q2. Failures in frame-ancestors (0.503%) and Referrer-Policy (0.500%) continue to represent significant gaps in controlling document embedding and referrer data exposure. The report-uri failure rate dipped slightly compared to Q1, but still sits above 0.41%, showing that security event reporting endpoints remain underconfigured. manifest-src failures are flat at 0.404%, reflecting no measurable improvement in restricting application manifest sourcing.

#### Subcategories with Highest % of Failing Tests (2025 Q2)

| Month   | Strict-Transport-Security | frame-ancestors | Referrer-Policy | report-uri | manifest-src |
|---------|---------------------------|-----------------|-----------------|------------|--------------|
| Apr     | 0.583%                    | 0.503%          | 0.491%          | 0.422%     | 0.404%       |
| May     | 0.578%                    | 0.503%          | 0.509%          | 0.410%     | 0.404%       |
| Jun     | 0.579%                    | 0.503%          | 0.499%          | 0.417%     | 0.404%       |
| **Q2**  | **0.580%**                 | **0.503%**      | **0.500%**      | **0.416%** | **0.404%**   |

Overall, the quarter’s data reinforces the conclusion that the most prevalent gaps are structural and persistent: missing or misconfigured security headers and directives, rather than transient implementation bugs. The lack of material change over two consecutive quarters indicates that either browser defaults are not shifting in these areas, or developers and site operators are not prioritizing these protections. Targeted interventions on HSTS, framing restrictions, and CSP directives would still yield the largest gains in compliance.



## Browser visits and test failures

In Q2 2025, Chrome continues to dominate BrowserAudit usage, holding the top three spots with recent stable releases on Windows 10 and execution counts between 500 and 587. Firefox maintains a significant presence, with its two latest Windows 10 releases (138.0 and 139.0) recording over 380 executions each. The absence of macOS, mobile, and alternative platforms in the top five suggests that the most intensive BrowserAudit testing remains heavily skewed towards mainstream desktop configurations.

#### Most Common Browser/OS/Platform Combinations by Test Suite Executions

| Rank | Browser & Version | OS         | Device  | Executions |
| ---- | ----------------- | ---------- | ------- | ---------- |
| 1    | Chrome 136.0.0.0  | Windows 10 | desktop | 587        |
| 2    | Chrome 135.0.0.0  | Windows 10 | desktop | 549        |
| 3    | Chrome 137.0.0.0  | Windows 10 | desktop | 500        |
| 4    | Firefox 138.0     | Windows 10 | desktop | 405        |
| 5    | Firefox 139.0     | Windows 10 | desktop | 386        |

The highest failure rates are concentrated in older or niche platforms. Mobile Safari 12.1.2 on iOS 12.5.7 leads with 0.439%, likely reflecting legacy device limitations and outdated WebKit security support. Ubuntu’s Safari 60.5 and Chrome Mobile 130.0.0.0 on Android 10 both exceed 0.3%, indicating cross-platform inconsistencies in standards compliance. Modern Firefox Mobile (138.0) and an older Firefox desktop build (133.0) also appear, suggesting that even well-supported engines can show repeatable weaknesses under certain versions or OS constraints. 

#### Browser/OS/Platform Combinations with Highest % Failure Rates (≥1000 samples)

| Rank | Browser & Version       | OS         | Device     | Failure % |
| ---- | ----------------------- | ---------- | ---------- | --------- |
| 1    | Mobile Safari 12.1.2    | iOS 12.5.7 | smartphone | 0.439     |
| 2    | Safari 60.5             | Ubuntu     | desktop    | 0.329     |
| 3    | Chrome Mobile 130.0.0.0 | Android 10 | smartphone | 0.315     |
| 4    | Firefox Mobile 138.0    | Android 11 | smartphone | 0.248     |
| 5    | Firefox 133.0           | Windows 10 | desktop    | 0.214     |




