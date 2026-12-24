sorry i am just a bit dum idk how to make a folder so sorry all the files below readme.md are the files which i changed 
Summary

The Deauther menu item fails to send deauth frames because attack_running remains false when the menu is first selected.

Root Cause

The deautherLoop() function (line 839) only executes its deauth frame-sending logic when both conditions are true:

if (attack_running && isDetailView) {
    // ... send deauth frames at 100ms intervals
}

When you press the right button to select the Deauther menu, only isDetailView is set to true (line 752). The attack_running flag is never set to true at that point.

The Fix

Add attack_running = true; to the code block at line 751-755, or ensure deautherSetup() sets it. Here's the exact change:

     if (uiButtonEdge(BTN_PIN_RIGHT, 120) || uiButtonEdge(BUTTON_SELECT_PIN, 120)) {
-         if (!isDetailView && network_count > 0) {
-             isDetailView = true;
-             selectedAp = ap_list[currentIndex];
-             selectedChannel = ap_list[currentIndex].primary;
-             drawAttackScreen();
-         } else if (isDetailView) {
+         if (!isDetailView && network_count > 0) {
+             isDetailView = true;
+             selectedAp = ap_list[currentIndex];
+             selectedChannel = ap_list[currentIndex].primary;
+             attack_running = true;  // <-- ADD THIS
+             drawAttackScreen();
+         } else if (isDetailView) {

Alternative Fix

If you prefer to keep the logic as-is, ensure deautherSetup() (or wifiscanSetup()) sets attack_running = true initially when the Deauther menu is entered.

Why It Works

The handleButtons() function at lines 757-764 does toggle attack_running correctly when the right button is pressed while isDetailView is already true (lines 757-764). But on the first press into the Deauther menu (when both flags are false), only isDetailView is set to true — that's where we need to also set attack_running.
