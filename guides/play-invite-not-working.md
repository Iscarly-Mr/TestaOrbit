# A Google Play closed-test invitation works for me. Why can’t my tester open it?

Check three things separately. Who has access? Which account accepted the invitation? Can that phone run the available build?

## 1. Check the account

Ask the tester to compare the account selected in Google Groups, in the browser showing the opt-in link, and in the Play Store on Android. A browser can be signed into one Google account while Play is using another. The tester can compare these privately.

If the release uses a Google Group, the tester first joins the group that **this developer** actually included in the track. A pending membership request may still need approval. Then the tester opens the app’s own opt-in invitation and accepts it with the same account.

## 2. Check the release

Open the correct app in Play Console, find its closed testing track and review **Testers**. Check the exact group address or email list. Verify that the intended change is live, the release is available to testers and the country is included. A draft or a pending review is different from a released build. Allow time for recent changes to reach the store.

Adding a group to your own account does not add it to the app’s tester list. Check existing lists before changing the access method, since current testers may depend on them.

## 3. Check the device

If the invitation opens but the install fails, compare the device’s Android version with the app’s minimum SDK and review device exclusions. For a country restriction, review the track’s country availability. Ask for the exact Play message with anything personal removed.

## A private report you can copy

> I joined the intended group. Play showed [message] when I tried [accepting the test / installing the app / opening the build]. My device is [model], running Android [version]. The last step that worked was [step]. I checked that the selected accounts match.

## Example for TestersOrbit

Our own closed test currently accepts the [TestersOrbit group](https://groups.google.com/g/testaorbit) and Testers Community. [Accept the Orbit test](https://play.google.com/apps/testing/br.ia.melhor.testers) and then [install Orbit](https://play.google.com/store/apps/details?id=br.ia.melhor.testers). Other apps have their own track configurations.

For developers opening their own test to our group, its address is **testaorbit@googlegroups.com**. [Copy our access checklist for your AI assistant](https://testers.melhor.ia.br/en/?utm_campaign=github#task-2). Always review the exact app and track before making a change.

[Official Play Console instructions](https://support.google.com/googleplay/android-developer/answer/9845334?hl=en) · [How to recruit testers](./find-android-testers.md)

TestersOrbit · Melhor.ia.br
