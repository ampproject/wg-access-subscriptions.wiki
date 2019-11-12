## Github - Since July Status Update.

[Issues Created](https://github.com/ampproject/amphtml/issues?utf8=%E2%9C%93&q=+is%3Aissue+label%3A%22WG%3A+access-subscriptions%22++created%3A%3E2019-07-23) since last update: 8 (4 Open) 

PR's merged:
* `amp-subscriptions` 12
* `amp-subscriptions-google` 8
* `amp-access` 2
* `amp-access-*` 1 (vendor extensions)

## Notable
 
* I2I for real time config of amp-subscriptions-google offers #24651
* Return READERID is `amp-subscriptions-google` save subscription flow
* Multiple bug fixes and logging improvements
* Extension load bug in runtime cased user facing problems under specific narrow cases.

## Upcoming

Loss of 3p cookie mitigation.  `amp-subscriptions` and `amp-access` will work without 3p cookies if the READERID is used to meter or grant entitlements.  We need to more strongly document this in light of browser changes to 3p cookies.  

Improve ease of implementation and document use of `amp-subscriptions-google` in multi step flows (meter -> registration wall -> meter -> paywall)




