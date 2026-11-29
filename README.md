# Singularity Coolio

Original APK with all `com.lumi.singularity` package strings replaced with `com.tagtus.coolio`.

## Files
- `original_Singularity.apk` - the untouched original
- `singularity_coolio_source.tar.gz` - modified AndroidManifest.xml + smali package directory

## Rebuild
```bash
tar -xzf singularity_coolio_source.tar.gz
# then apktool b on the decoded folder (needs ~8GB RAM for the big smali)
```

Package is now `com.tagtus.coolio`.

[made by TagtusVR]
