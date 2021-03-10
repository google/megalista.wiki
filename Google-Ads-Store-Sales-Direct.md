# Description

Uploads store sales direct conversions to Google Ads.

### Selector
**ADS_SSD_UPLOAD**

# Requirements

- Google Ads configured in intro tab
- Store Sales Conversion created in Google Ads
- Google Ads API Enabled in Google Cloud

# Expected Schema

| Column name | Type | Description | Requirement |
| :---: | :---: | :---: | :---: |
| email |STRING | User email | **required** |
| time | STRING | 2020-04-16T12:00:00.000 | **required** |
| amount | STRING | Value in micros | **required** |


# Metadata

- **Conversion Name**: Name of the conversion created on Google Ads	
- **External Upload ID**: Customer provided identifier for this particular conversion

# Additional information

More information on Store Sales direct in the [support link](https://support.google.com/google-ads/answer/7620302?hl=en#:~:text=Store%20sales%20(direct%20upload)%20lets,ads%20translate%20into%20offline%20purchases).
