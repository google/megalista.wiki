 To configure using JSON:
 - Make a copy of the [JSON template](https://github.com/google/megalista/tree/main/cloud_config/configuration_sample.json)
 - Provide Account IDs for Google Ads, Analytics, CM360, etc.
 - Configure Sources and Destinations, separating entries with commas
 - Connect Sources to Destinations in the "Connections" field
 - Save and upload this JSON file to a Google Cloud Storage bucket (default bucket options are fine)
 - Make note of the files's Authenticated URL in the Cloud Storage UI: `storage.cloud.google.com/`**mybucketname/myconfig.json**