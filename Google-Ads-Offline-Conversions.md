# Description

Uploads gclid based offline conversions to Google Ads.

### Selector
**ADS_OFFLINE_CONVERSION**

# Requirements

- Google Ads configured in intro tab
- Offline Clicks Conversion created in Google Ads
- Google Ads API Enabled in Google Cloud.

# Expected Schema

| Column name | Type | Description | Requirement |
| :---: | :---: | :---: | :---: |
| gclid |STRING |Gclid of the conversion | **required** |
| time | STRING | 2020-04-16T12:00:00.000 | **required** |
| amount | STRING | Conversion value | **required** |


# Metadata

- **Conversion name**: Name of the created conversion on google ads

# Additional information

[Documentation](https://support.google.com/google-ads/answer/7012522?hl=en) for setting up offline conversions tracking