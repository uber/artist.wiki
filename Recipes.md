We've written some recipes that demonstrate how to solve common problems with Artist. Read through them to learn about how everything works together. Cut-and-paste these examples freely; that's what they're for.

## Perform an Action OnClick

Use the `ArtistRxConfig` object's `processTap` to perform an action whenever a View is clicked.

## Automatic Instrumentation

Use the `ArtistRxConfig` object's `processImpression` to perform an action whenever a View is displayed (such as invoking `onNext()` on a relay/subject exposed by your analytics library).
