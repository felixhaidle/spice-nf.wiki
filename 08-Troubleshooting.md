# Troubleshooting 

## Common Issues & Solutions

### Issue 1
- **Problem:** The process `FAS_ANNOTATION` sometimes crashes, apparently due to issues with multithreading. I cannot reproduce this bug and don't know what causes it; sometimes it just happens.
- **Solution:** Re-run the pipeline. When executing the same command again, use the `-resume` flag. This allows the Ensembl download to be reused.

