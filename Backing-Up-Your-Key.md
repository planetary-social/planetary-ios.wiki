_See Also: [[Identity instead of account. What's a key and how do you back it up? | Identity vs Account]]_

To migrate to a new device you need to back up your key first. It's not a bad idea to back your key up even if you aren't migrating to a new device. 

There are two rules you should always follow when handling your key:
1. Keep it secret.
2. Only one app on one device should have access to your secret. When migrating your key from one app or device to another it is especially important to follow this rule to avoid creating a [[Forked Feed]].

## Backup Up Your Key

To back up your key, you need to access the debug menu. 

1. In Planetary, tap your Avatar / profile icon in the top left to open the side menu
2. From the side menu, navigate through `Settings > Advanced Settings > Dangerous and powerful debug menu`.
3. Once you're in the debug menu, scroll down to the "Configurations" section. You should see at least three options there: 
   * One with your name (or handle) and a purple check mark
   * A button titled "Create new configuration and secret"
   * A button titled "Add new configuration from secret"

4. Select the configuration that has a checkmark next to it. 
5. Look for a section titled "Identity and Secret (Tap to Copy)". Tap the second cell in that section to copy it. It should start with a squiggly bracket (`{`) and look something like this:
```
{"id":"@DpeiL5o4YKErfmXLk88TzyMA31Di0ydzkAIw=.ed25519","private":"ssMOEEWkcd9lVohFCZuETv1a+LertnE8TYOl6IvmjhgoSt+ZcuTzxPPIwDfUOLTJ3OQAjA==.ed25519","curve":"ed25519","public":"S4U0HE2DpeiL585eLk88TzyMA31Di0ydzkAIw=.ed25519"}
```
This is your key, and contains all the information you need to restore your identity provided that you have made some friends in Planetary. 
6. Save your key to a secure place such as a password vault. 

## Restoring Your Key
Once you have backed up your key, you should be able open Planetary on the new device and restore it using the steps below. If you are migrating your key to an app other than Planetary, follow the instructions for that app. Migrating your key presents many opportunities to create a [[Forked Feed]] which is very bad! Exercise caution and get help if you need it.

1. Launch Planetary. If you are presented with the onboarding screens you must go through them. Feel free to enter a fake name. You can delete this profile later.
2. In Planetary, tap your Avatar / profile icon in the top left to open the side menu
3. From the side menu, navigate through `Settings > Advanced Settings > Dangerous and powerful debug menu`.
4. Once you're in the debug menu, scroll down to the "Configurations" section. You should see at least three options there: 
   * One with the name of your current profile and a purple check mark
   * A button titled "Create new configuration and secret"
   * A button titled "Add new configuration from secret"
5. Tap "Add new configuration from secret"
6. Paste your key into the box on the next page and tap "Next"
7. Scroll down to the Networks section and tap the row that says "SSB"
8. Tap "Select" in the top right of your screen.
9. Tap "Advanced Settings" again.
10. Tap "Dangerous and powerful debug menu"
11. Scroll down to the Configurations section. You should see the key you just imported. It's name will be the date and time you created it.
12. *Optional:* You can tap on the cell for your new profile and rename it. You can also tap the cell for the profile you created during onboarding and delete it.
13. From the Debug menu, tap "Logout and login"
14. Reopen the app
15. **Warning!** At this point you will be using Planetary with your migrated key. It is important that you let your device fully sync with the network before using Planetary. Your device has to download your entire feed from your friends before it is safe to use. Failing to do this will create a [[Forked Feed]], rendering your identity unusable. When you see all your old posts show up in your Profile then it is safe to begin using Planetary. Alternatively, if you are migrating from another installation of Planetary you can check the number of Published message by navigating to the Debug menu -> tap on your configuration -> scroll down to Statistics. When both devices have the same number of Published messages then it is safe to use Planetary again.
16. If you haven't already, delete your key on the device/app you are migrating from.
17. When you are fully synced it's a good time to publish a message to make sure your friends can still see you!

If you made it this far, congratulations! Migrating your key will be easier someday, but you get bragging rights for doing it the old-fashioned way.