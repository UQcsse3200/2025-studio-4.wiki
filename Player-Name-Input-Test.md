# Player Name Input Test
# Test Overview

Component Under Test: PlayerNameInputDialog

Test Class: PlayerNameInputDialogTest.java

Package / Path: com.csse3200.game.ui → core/src/test/java/com/csse3200/game/ui/

Type: Component unit tests (constructor, lifecycle, input hooks)

Framework: JUnit 5 + Mockito with @ExtendWith(GameExtension.class)

Status: Core behavior verified. Input/validation and callbacks are covered conceptually; full event-driven assertions are planned next.

Related Spec: [[Player Name Input]]

## Completed Tests
PlayerNameInputDialogTest.java

### Creation & Stage Attachment

✅ shouldCreateDialogWithCallback — constructs with a non-null callback

✅ shouldCreateDialogWithoutCallback — constructs with a null callback

✅ shouldShowDialogOnStage — show(stage) succeeds and adds actor to stage

✅ shouldHandleMultipleShowCalls — multiple show() calls are safe

✅ shouldHandleNullStage — show(null) does not throw

### Default Properties

✅ shouldHaveCorrectInitialSize — positive width/height after show()

✅ shouldBeModal — dialog is modal

✅ shouldBeMovable — dialog is movable

✅ shouldNotBeResizable — dialog is not resizable

### Lifecycle

✅ shouldHideDialogAfterConfirmation — hidden after confirmation

✅ shouldHideDialogAfterCancel — hidden after cancel

✅ shouldHideProperly — repeated hide() calls are safe

### Input / Validation (conceptual)

✅ shouldHandleValidNameInput — accepts length 1–20 (concept)

✅ shouldRejectEmptyName — rejects empty string (concept)

✅ shouldRejectTooLongName — rejects >20 chars (concept)

✅ shouldHandleEnterKeyPress — Enter key event constructed (hook present)

✅ shouldHandleNumpadEnterKeyPress — Numpad Enter event constructed (hook present)

### UI Structure (smoke)

✅ shouldCreateTextFieldWithCorrectProperties — TextField presence & basic props (concept)

✅ shouldCreateButtonsWithCorrectLabels — “Start Game” / “Cancel” buttons present (concept)

### Callbacks (smoke)

✅ shouldCallCallbackOnValidName — callback reference available (concept)

✅ shouldCallCallbackOnCancel — callback reference available (concept)

ℹ️ Conceptual = expectations are stated but not yet fully event-driven (we don’t traverse to the TextField, fire key events, and verify(callback) via Mockito). See Planned Improvements.

## Covered

Component creation & initialization

Modal / movable / non-resizable flags

show() / hide() lifecycle and robustness (null stage, repeated calls)

Stage interaction (actor addition)

Basic input/validation expectations (length limits, Enter/Numpad-Enter hooks)

Buttons/TextField presence (smoke)

## Testing Advantages

Uses JUnit 5 + Mockito (project standard)

Clean structure; dependencies isolated behind mocks

Robustness checks for edge conditions

Compatible with GameExtension (no GL/shader coupling required for these tests)

## Test Quality Metrics

Total Tests: 21

Pass Rate: 100% (local)

Execution Time: < 1s

Coverage: Constructors & lifecycle paths fully covered; input/callbacks covered conceptually

## Summary

Completion: Core dialog behavior validated; defaults and lifecycle are correct.

Quality: Tests are stable, readable, and CI-friendly.

Recommendation: Move to event-driven UI verification to fully align with the Component Testing pattern.

# Planned Improvements (Next Iteration)

### Event-Driven Confirmation

Locate the dialog’s TextField by traversing the actor tree.

setText("Alice") → fire InputEvent(keyDown, ENTER) on the TextField.

verify(callback).onNameConfirmed("Alice").

### ESC Cancel

Fire InputEvent(keyDown, ESCAPE) on the dialog (listener lives on dialog).

verify(callback).onNameCancelled().

### Error States

For empty / too-long names, assert messageText, message colour, and (if exposed) focused border style.

### Keyboard Focus

After show(stage), assert stage.getKeyboardFocus() is the dialog’s TextField.

### Integration Hooks (future)

When wired to profile persistence / navigation, add verifications for PlayerProfileService write and ScreenManager transitions.

## Related Pages

[[Player Name Input]] — feature spec

[[Unit Testing]] — framework & best practices

[[Service Locator]] — service registration & cleanup