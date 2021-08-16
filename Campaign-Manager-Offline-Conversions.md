# Description

Uploads Campaign Manager offline conversions to Campaign Manager floodlights (compatible with CM, SA360 and DV360 conversion optimization and CM + DV360 audience creation).

### Selector
**CM_OFFLINE_CONVERSION**

# Requirements

- Campaign Manager ID configured in intro
- Floodlight configuration created in CM
- Floodlight activity created in CM
- Campaign Manager API enabled in Google Cloud

# Expected Schema

| Column name | Type | Description | Requirement |
| :--- | :---: | :--- | :---: |
| uuid | STRING | Unique event identifier used by megalista to deduplicate events before sending | **required**|
| gclid |STRING | Click id | optional* |
| mobileDeviceId | STRING | Mobile Advertising ID | optional* |
| encryptedUserId | STRING | Extracted from CM reports | optional* |
| matchId | STRING | Sent to floodlight tag | optional* |
| value | INT64 | Total value of the conversion | optional |
| quantity | INT64 | Number of conversions _(Default: 1)_ | optional |
| customVariables | STRING | Array of u-variable values | optional |
| customVariables.type | [Enum](https://developers.google.com/doubleclick-advertisers/rest/v3.4/Conversion#Type) | String of u-var index, from "U1" to "U100" | optional |
| customVariables.value | STRING | Value of u-var | optional |

_\* Must have at least one of gclid, mobileDeviceId, encryptedUserId, matchId._
# Metadata

- **Floodlight Activity ID**: Can be obtained in the URL for the activity
- **Floodlight Configuration Id**:  Can be obtained in the URL for the activity

# Additional information
- [Documentation](https://support.google.com/searchads/answer/7384231?hl=en) for offline conversions in Campaign Manager.
- At every request successfully sent, Megalista stores its uuid on a temporary table for 15 days. At every new execution, it consults stored uuids and, in case request has already being sent, it  prevents it to be sent again. As a result, source table should not maintain events for more than 15 days.
