To migrate to a new device you need to back up your key first. It's not a bad idea to back your key up even if you aren't migrating to a new device. 

To back up your key, you need to access the debug menu. You can either give your device a firm side to side shake (with Planetary open) to expose the debug menu, or in Planetary, tap your Avatar / profile icon in the top right to open a menu where you can select `Settings > Advanced Settings > Dangerous and powerful debug menu`.

Once you're in the debug menu, scroll down to the "Configurations" section. You should see at least three options there: 
* One with your name (or handle) and a red check mark
* Create new configuration and secret 
* Add new configuration from secret 

Select the configuration that has a checkmark next to it. Look for a section titled "Identity and Secret (Tap to Copy)". You'll see your public and private keys there. Copy both to a secure place such as a password vault. 

## Migrating Your Key
Once you have your key, you should be able follow the same steps to open the debug menu on a new device and add your configuration. That doesn't work but we're tracking the issue at #[285](https://github.com/planetary-social/planetary-ios/issues/285)

Note that posting (or commenting or following or :heart:) from one device with your account running on a second device is a great way to irrevocably break your account.  

## Can you say that again?

Okay, try this. Your key is pretty easy to get at, just a few menus deep.  

1. Tap on your profile icon, then press settings.
1. Choose Advanced Settings
1. Open Dangerous and powerful debug menu
1. Under configurations you should see scuttlebutt identities.
1. Choose your identity 

You can delete or tap to copy your identity there. This is also where you can create new identities if i you want to use multiple accounts within your single app.