# BrowserAudit Public Updates


## 10/12/24 NLnet and NGI Zero Core support BrowserAudit

[BrowserAudit](https://browseraudit.com) has been helping browser developer and internet users assess the security of their browsers since 2015. Today [NLnet](https://nlnet.nl/) and the European Commission's [Next Generation Internet](https://ngi.eu/) programme [NGI0 Core](https://nlnet.nl/core) have starded supporting further development and upkeep of BrowserAudit, until October 2025. Whatch this space for updates on our progress!


## 07/01/25 BrowserStack support continues

We use [BrowserStack](https://www.browserstack.com/) to run our test suite on different browsers and platforms automatically.
BrowserStack has kindly renewed its support to BrowserAudit until January 2026.


## 15/04/25 Q1 Test analysis

We have analysed test results for the first 3 months of 2025, see dedicated wiki page.


## 05/06/25 BrowserAudit containerised

BrowserAudit now is fully containerised with Docker, so it is easy to run a local deployment for development and testing. Coming soon on GitHub... 


## 16/07/25 Q2 Test analysis

We have analysed test results for months 4-6 of 2025, see dedicated wiki page.


## 08/08/25 One Big Beautiful BrowserAudit Update landed on GitHub

Today is an important day for BrowserAudit: we have finally cleaned up and updated the public GitHub repo.
You will find substantial improvements compared to the previous version:
- The code base has been revised and refactored to enhance maintainability and further development.
- The web application, the web server, memcached and the database now run in Docker containers, making it straightworward to deploy BrowerAudit locally for development and testing.
- The test suite has been debugged and extedend:
  - New tests covering also CSP 3 and more, including fetures of`X-Frame-Options`, `referrer-policy`, `Access-Control-Allow-Credentials`, `frame-ancestors`, `form-action`, `report-to`, `worker-src`.
  - Re-assessment of categorisation of tests as `warning` or `critical` to be in line with current pracitces, such as the deprecation of `document.domain`.
  - Deprecation of obsolete tests (retained in testsuite for reference, but no longer executed).
  - Bug fixes.
  - Improved test descriptions.
- BrowserAudit now offers an [analytics](https://browseraudit.com/analytics) endpoint to see live statistics, and download anonymised test data for further analyis.
  - See charts of monthly test runs and critical failures, find out what user agents fail more often, and more...
- BrowserStack testing is now automated with `python`.

Go to the [repo](https://github.com/browseraudit/browseraudit/issues) to explore the changes, and start your contributions!


## 19/10/25 Q3 Test analysis
We have analysed test results for months 7-9 of 2025, see dedicated wiki page.


## 02/12/25 Security Audit of BrowserAudit
In November, [Radically Open Security](https://www.radicallyopensecurity.com/) has performed a penetration test of the BrowserAudit production website. They found two moderate security issues: an open redirector and a reflected XSS via cookie spoofing, which we have now fixed on GitHub ([bc9a717](https://github.com/browseraudit/browseraudit/commit/bc9a7171268681636fac84e304b197b57385551c), [e0ac019](https://github.com/browseraudit/browseraudit/commit/e0ac01931d6bc38f37f0b598c6269c9265e5e9c1)). The audit report also identified a number of correct low security issues, which are there by design. For example, we intentionally support obsolete TLS protocols, to be able to test old browsers, and we allow x-domain iframes so we can test desired SOP isolation properties.
Many thanks @Vikram for his super-helpful findings!

## 08/12/25 Accessibility Audit of BrowserAudit
In October, [HAN University of Applied Sciences](https://www.hanuniversity.com/en/) has performed a usability audit of the BrowserAudit production website. They found that the *"site follows a simple layout making it easy to use and read with little accessibility issues"*. We are thankful to them for reporting 9 issues, and a list of other minor findings. We have now fixed 8 of the issues (see GitHub commit [e4485b4](https://github.com/browseraudit/browseraudit/commit/e4485b41b844cbe444a3ef65af48bf4c654030c2)) leading to a partial redesign of the GUI to: include a navigation bar; provide full support for keyboard based navigation; provide better screen-reader support; address contrast issues. We did not fix one minor issue "There is no skip button to the test", as by design we do not want users to be able to skip tests once the the suite starts running (users can disable sets of tests before the start, or pause execution and discard during testing.

## 07/01/26 Renewed Support from BrowserStack
We thank [BrowserStack](https://www.browserstack.com/) for extending their sponsorship of BrowerAudit for the 11th year, enabling us to automate testing of BrowserAudit across different browsers and platforms.