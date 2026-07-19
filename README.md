PARASCOPE
Android AR Application — Functionality Reference

AR Head Mechanic
    • Zombie head (custom GLB model) placed in real-world space via tap, using ARCore instant placement/hit-test
    • Head visually tracks/faces the camera
    • Approaches slowly when the camera is pointed at it; retreats when it isn't -- unless locked in
    • Approach speed: 0.14 meters/second
    • “Point of no return” lock: once within 60cm, keeps advancing regardless of whether the camera is still pointed at it -- turning away no longer makes it retreat
    • Stops advancing at 30cm -- this moment triggers vibration, red screen, alarm, and the survival/restart sequence
    • Retreats out to a max of 6 meters when not being looked at (and not locked in)
    • Only one head can exist in the scene at a time
    • Persistent placement: head's position is saved to disk and automatically reappears in the same real-world spot on every app relaunch
    • Tapping the “Paranormal” title clears the head from the scene AND permanently forgets the saved position
    • Reaching 30cm auto-clears the head from the current scene but preserves the saved position, so it reappears after Restart
    • Once the head is reached, no new head can be placed until Restart (full app relaunch)
Camera Feed
    • Green-tinted night-vision shader effect over the live camera feed
    • Screen flashes red for 5 seconds the instant the head reaches the camera
Audio / Haptic Feedback
    • Proximity beep: interval speeds up and volume triples as the head gets closer
    • Pulsating vibration (2 seconds, 200ms on / 100ms off) when the head reaches the camera
    • 2-second siren-style alarm (alternating tones on the alarm audio stream) when the head reaches the camera
“RUN! DANGER!” Voice Sequence
    • Deep, commanding male TTS voice (best-effort selection -- picks the highest-quality male-labeled voice available on the device)
    • Forces the phone's media volume to maximum for the duration, restores the user's original level afterward
    • Active continuously whenever the head is within 1 meter
    • Three escalating lines, 5 seconds apart, looping while still in range; a 60-second cooldown between full 3-line rounds
    • Never cuts a line off mid-sentence -- stops only between lines if the head has moved back out of range
Dark-Room Warning
    • Ambient light sensor detects a dark room (below ~10 lux)
    • Speaks “It's too dark, USE A FLASHLIGHT, camera light is deactivated!” once per transition into darkness (re-arms once the room brightens back up)
An automatic torch/flashlight was attempted but is blocked at the OS level -- Android does not allow torch control while ARCore holds the camera for tracking (confirmed via device logs).
HUD / Display
    • Screen stays on (dim/auto-lock override) for as long as the app is in the foreground
    • Neon-green glowing range gauge -- live distance in centimeters, bottom-center, refreshes 10x per second
    • Circular radar display -- transparent background, neon rings/crosshair, phone-relative blip showing the head's live direction and distance
    • “PARANORMAL SCOPE” title -- bold monospace, wide tracking, olive-drab tint, steady (no blink); tapping it clears the current head
Survival Tracking
    • Timer starts the moment the app launches
    • On reaching the camera: timer stops, and a full-screen white-on-black message reads “You Survived X minutes, be proud” for exactly 3 seconds
    • Compares this run's time against the previous run's saved time; appends “You did better than before” if it's an improvement
    • Saves the new time to a private on-disk record file for the next run's comparison
    • Restart button appears once the message finishes, and fully relaunches the app process when tapped
