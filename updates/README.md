# Required game updates

These public files contain no player data or credentials. Each game checks only its own application ID and store channel. `available: false` disables the gate. Network errors do not block a previously unrestricted player; a previously validated minimum is cached on the device.

Set `minimumVersion` and `available: true` only after verifying that this version is publicly downloadable in the same store. Do not activate for a draft, moderation submission, phased rollout, or TestFlight. To roll back a minimum, publish `available: false` and verify the HTTPS response. Changes propagate on next startup, foreground return, or within five minutes while running; a failed network request preserves the last valid policy.

Existing released binaries without StoreUpdateGate cannot be forced remotely: users must install the first supporting update normally. Yandex players should reopen/reload the game page. A different store's update never blocks them.
