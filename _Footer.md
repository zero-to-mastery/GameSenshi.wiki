Practically speaking, it is cumbersome to implement 100% of the features we want.

Still, we manage to implement most of the features, largely thank React Final Form where a lot of functionality already made available to us.

There is one feature that we are not able to implement now, that is to cancel the after-typing validation delay when blurred (the 500ms stuff). This is due to Final Form only validation when the user is modifying the input, not when the user blur or focus the field.

This, however, doesn't concern much because the user probably takes more than 2 seconds to blur out the field.