# Release Process

- Merge all the releasing changes into `development`.
- Update the `moe-android-sdk` and `android-dependency-catalog-internal` version in `development`.
- Push the changes to remote and run the **Segment Release** workflow in `moengage/sdk-automation-scripts`. It merges `development` into `master` and releases.
- To only bump the MoEngage SDK version and release, run **Segment Update MoEngage Core Version** in `moengage/sdk-automation-scripts`. The MoEngage-Android-SDK release starts it automatically.

Note: The release workflow takes care of updating the release version and the dates in the changelog file. Do not update manually.