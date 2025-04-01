This processor will delete the app if the VirusTotal positives is greater than the configured positives.

This processor requires that `io.github.hjuutilainen.VirusTotalAnalyzer/VirusTotalAnalyzer` is run before this processor.

Should be used as a post-processor.

Example:

```bash
autopkg run -v \
--post io.github.hjuutilainen.VirusTotalAnalyzer/VirusTotalAnalyzer \
--post com.github.almenscorner.intune-upload.processors/IntuneVTAppDeleter -k test_mode=True \
AltTab.intune.recipe
```

## Input variables
- display_name
  - required: True,
  - description: The name of the app to check.

- version
  - required: False,
  - description: The version of the app to remove,

- positives
  - required: False
  - description: The amount positives of VirusTotal results to delete the app.
  - default: 10

- test_mode
  - required: False
  - description: If True, will only print what would have been done.
  - default: False

## Output variables
- intunevtappdeleter_summary_result
  - description: Description of interesting results.