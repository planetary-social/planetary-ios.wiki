If you are a Planetary employee who wants to know how to release Planetary's iOS app you have come to the right place.


# First Time Setup
- [ ] Check out [planetary-ios](https://github.com/planetary-social/planetary-ios) and follow the Developer Installation instructions in the [README.md](https://github.com/planetary-social/planetary-ios/blob/master/README.md).
- [ ] Check out [planetary-social/planetary-config-ios](https://github.com/planetary-social/planetary-config-ios) repository.
- [ ] `brew install mono0926/license-plist/license-plist` to install the tool that generates our acknowledgements.
- [ ] Get added to the Verse Communications Apple Developer team with Manager permissions or higher.
- [ ] Ask an existing team members for the secrets stored in `cocoapods-keys`
	- [ ] For each secret key run `pod keys set {key} {value}`

#  Build & Upload
- [ ] Update the preloaded feed using the instructions at https://github.com/planetary-social/feed_seralizer/blob/main/README.md
- [ ] Checkout the latest commit of the `master` branch.
- [ ] Create a release branch including the version number like `release/1.0.16`.
- [ ] Increment the build number and version number if necessary, following [Semantic Versioning](https://semver.org/) guidelines
- [ ] Copy the `Shared.release.xcconfig` file with build secrets from [planetary-social/planetary-config-ios](https://github.com/planetary-social/planetary-config-ios). If you have checked out the `planetary-config-ios` repo in the same directory as `planetary-ios` then you can just run the following command from the `planetary-ios`  directory:
```
 cp ../planetary-config-ios/Shared.release.xcconfig Source/Configs/
```

- [ ] Copy the bugsnag API key into the Upload Bugsnag dSYM build script phase (#360)
- [ ] Select 'Any iOS Device' as the build destination and run Product → Archive
- [ ] Run `git reset --hard HEAD` in your local Git repo to remove the secrets from `Shared.release.xcconfig`. **Warning: this will erase any other uncommitted changes in your repository.**
- [ ] From the Xcode Archives window, choose your archive and click "Distribute App"
- [ ] Follow the prompts, selecting the following values:
```
- method of distribution: App Store Connect
- destination: Upload
- Include bitcode for iOS content: unchecked
- Upload you app's symbols: checked
- Manage Version and Build Number: checked
- Re-sign "Planetary": Automatically manage signing
```
- [ ] At the end of the the wizard, click "Upload"


# Deploy to TestFlight
- [ ] Wait for the build to finish processing in the [TestFlight dashboard](https://appstoreconnect.apple.com/apps/1481617318/testflight/ios).
- [ ] Click on the build in the TestFlight Dashboard and fill out the Test Details box.
- [ ] Distribute the TestFlight build to the appropriate groups and conduct UAT if necessary.

# Submit for review
- [ ] Fill out the [App Store page](https://appstoreconnect.apple.com/apps/1481617318/appstore/ios/version/inflight) 
- [ ] Select "Manually release this version" in the Version Release Section unless you have already completed testing and want the build to go out automatically. 
- [ ] Click "Submit for Review".
- [ ] Perform final QA testing.

# After QA & App Store Review Approval
- [ ] Update [CHANGELOG.md](https://github.com/planetary-social/planetary-ios/blob/master/CHANGELOG.md) in the Github repository.
- [ ] Create a new page in the [Release Notes section in Zendesk](https://planetarysupport.zendesk.com/hc/en-us/categories/360002335853-Release-Notes).
- [ ] Tag the deployed commit with the semantic version number i.e. "1.0.7".
- [ ] Create a [Github Release](https://github.com/planetary-social/planetary-ios/releases/new), copying in the tag name and changelog entries.
- [ ] Click "Release this Version" in [App Store Connect](https://appstoreconnect.apple.com/apps/1481617318/appstore/ios/version/inflight)
- [ ] Merge the release branch into `master`
- [ ] (Optional) Post release notes from the Planetary account on SSB and other social media.
- [ ] Manually upload dSYM to Bugsnag
- [ ] Update this wiki page with any procedural changes.