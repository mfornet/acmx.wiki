To submit directly from the extension use the command `ACMX: Submit` or activate submit button in [[ configuration | Settings And Commands ]] **showSubmitIconInEditorTitleMenu**. Submissions are submitted using [cf-tools](https://github.com/xalanq/cf-tool). Make sure to [install it](https://github.com/xalanq/cf-tool#installation) and [configure it](https://github.com/xalanq/cf-tool#usage) before trying to submit. ACMX assumes there is a global command `cf` which available in the shell which runs `cf-tool` binary.

After sending to submit a shell is opened and the following command is executed:

```
cf submit -f $CODE $URL
```

-   \$CODE is automatically replaced by the path to the main solution
-   \$URL is automatically replaced by the url of the problem.

TODO: Add gif using submit
