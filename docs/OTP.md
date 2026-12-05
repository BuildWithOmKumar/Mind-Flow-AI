# Native OTP autofill — v0.19

The previous OTP page checked for an enabled Android autofill service but did not receive SMS codes. The base keyboard already declares inline suggestion support. Its native request override could return null when an optional disable-inline-suggestions configuration was active.

v0.19 delegates the request directly to the existing inherited native implementation. This does not bypass OS authorization or create a new SMS receiver. The actual provider supplies suggestions; the original response renderer is retained. No SMS permissions, notification-reading service, clipboard storage or network transfer of OTPs is added by this change.

## Device acceptance
1. Select an authorized autofill provider with SMS verification-code support in Android settings.
2. Enable SMS verification-code autofill in that provider.
3. Open a compatible verification field, request a fresh code and check whether a native suggestion appears without copying.
4. Tap it and confirm that the code is filled without a new clipboard history entry.
5. Compare with the system keyboard using the same app and a different fresh code if necessary.

Never share actual codes. The native callback logs a suggestion count, which can help diagnose provider delivery without exposing codes. Static verification cannot determine whether the original configuration flag was actually enabled on the device.

## Verification

Both v0.18 and v0.19 signatures verified and use the same signing certificate. Class set preserved (23,933 classes); only three method bodies changed (request callback, release changelog, OTP help). No manifest, resource table, icon, theme or other DEX changes. ZIP integrity passed. Runtime test pending. Product version 0.19; underlying platform version retained.

Reference: https://developer.android.com/identity/autofill/autofill-services
