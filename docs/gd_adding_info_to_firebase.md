# Adding Player Information to Firebase

Since you’ve added a new game mechanic, you might want to track how your work is helping improve gameplay, whether or not players are actually utilizing it. It’s hard to actually get feedback from players on mechanics like this, but it’s extremely easy to collect in game data of what they’re doing. Now you currently may not have access to see what data is being collected and sent to the Firebase Database. However you can still add information so that it can be tracked.

This section will go over how to add player information to the firebase database.

1. Open **`FirebaseManager.gd`** and scroll down just under `log_pressed_gravity_button`.
2. Under `log_pressed_gravity_button`, create a function called `log_jumppad_activated` and utilize the template below:

   ```gdscript
   func log_jumppad_activated(level_id: String = "") -> void:
   ```

3. Within the function copy and paste the following:
   ```gdscript
   var lid := level_id
   if lid == "":
       lid = current_level_id
   _log_event("jumppad_activated", lid, {}, true, "after_jumppad_event")
   ```
   > **Note** make sure to save the changes before testing the functionality
4. Navigate to your jumppad script and add this log to **`_on_body_entered`**:

   ```gdscript
   FirebaseManager.log_jumppad_activated()
   ```