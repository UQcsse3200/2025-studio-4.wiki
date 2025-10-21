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

### 3. Dialogue Box Font Adaptation
- **Test Item**: Dialogue box font automatically adjusts based on game screen resolution
- **Expected Result**:
  - Font size automatically adapts across different resolutions
  - Text remains clear and readable
  - Font size coordinates with dialogue box dimensions
- **Check Points**:
  - Test common resolutions (720p, 1080p, 1440p, 4K, etc.)
  - Whether font is too large or too small
  - Whether text overflows the dialogue box
  - Whether line spacing and letter spacing are reasonable
  - Display of special characters and multilingual text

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


## Testing Method
1. Prepare test environments with multiple resolutions
2. Record UI state before, during, and after dialogue
3. Use screen recording tools to capture UI transition process
4. Compare font performance across different resolutions
5. Document any anomalies or behaviors that don't meet expectations