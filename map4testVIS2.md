# Visible Test 2: UI Display Control During Dialogue and Adaptive Testing

## Test Objective
Verify the show/hide logic of UI elements during dialogue, as well as the adaptive font size functionality.

## Test Content

### 1. UI Hiding During Dialogue
- **Test Item**: Display state of Defense Tower UI and Hero UI during dialogue
- **Expected Result**:
  - Defense Tower UI should be hidden when dialogue starts
  - Hero UI should be hidden when dialogue starts
  - These UIs remain hidden during dialogue progression
- **Check Points**:
  - Whether UI hiding is complete (no residual elements)
  - Whether hiding timing is correct
  - Whether it affects dialogue experience

### 2. UI Restoration
- **Test Item**: UI restoration after dialogue ends
- **Expected Result**:
  - After "Ready for Fight" indicator appears and ends
  - Defense Tower UI restores to normal display
  - Hero UI restores to normal display
  - All functions become available again
- **Check Points**:
  - Whether UI restoration timing is accurate
  - Whether UI state is normal after restoration
  - Whether any UI elements are missing or misaligned
  - Whether players can immediately perform game operations

## Test Scenarios

### Scenario 1: Dialogue Trigger
1. Enter game level
2. Trigger dialogue event
3. Verify Defense Tower and Hero UI immediately hide

### Scenario 2: During Dialogue
1. Click Continue during dialogue progression
2. Verify UI remains in hidden state
3. Attempt to operate Defense Tower and Hero (should be inoperable)

### Scenario 3: Dialogue End
1. Complete dialogue, display "Ready for Fight" indicator
2. Wait for indicator to end
3. Verify all UI restores display and functionality

### Scenario 4: Resolution Testing
1. Launch game at different resolutions
2. Trigger dialogue scenarios
3. Check font size and readability
4. Take screenshots to record performance at each resolution

https://github.com/user-attachments/assets/64ac8a68-a690-419d-ba5c-7e16a06a6d93


## Testing Result
<head></head><h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Test Results</h2><h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">UI Hiding and Restoration</h3><pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">
Test Scenario | Status | Notes
-- | -- | --
Defense Tower UI Hidden on Dialogue Start | ✅ Pass | UI completely hidden within 0.2s of dialogue trigger
Hero UI Hidden on Dialogue Start | ✅ Pass | UI completely hidden, no residual elements visible
UI Remains Hidden During Dialogue | ✅ Pass | Tested across 10+ dialogue sequences, no premature display
Defense Tower UI Restoration | ✅ Pass | UI restored immediately after "Ready for Fight" indicator ends
Hero UI Restoration | ✅ Pass | All controls functional, no missing elements
Player Operations Post-Restoration | ✅ Pass | Can place towers and control hero without delay

</pre>