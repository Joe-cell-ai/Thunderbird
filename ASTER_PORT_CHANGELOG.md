# Thunderbird Android: Aster-inspired UI work log

All paths below are relative to `thunderbird-android-main/`.

## Current changes (visual styling only)

| Area | File | Changes |
|---|---|---|
| Sync setup | `feature/account/setup/src/main/kotlin/app/k9mail/feature/account/setup/domain/entity/EmailCheckFrequency.kt` | Added `EVERY_MINUTE(1)` enum option; background scheduler NOT modified. |
| Compose / global Bolt palette | `components/ui/bolt/src/commonMain/kotlin/net/thunderbird/components/ui/bolt/theme/thunderbird/ThemeColors.kt` | Updated light/dark palette values. |
| Inbox | `feature/mail/message/list/api/src/main/kotlin/net/thunderbird/feature/mail/message/list/ui/component/organism/MessageItem.kt` | Removed row bottom border; added outer row spacing. |
| Drawer | `feature/navigation/drawer/dropdown/src/main/kotlin/net/thunderbird/feature/navigation/drawer/dropdown/ui/DrawerContent.kt` | Updated drawer surface colors. |
| Compose toolbar | `legacy/ui/legacy/src/main/res/layout/message_compose.xml` | Dedicated MaterialToolbar, 56dp height and spacing. |
| Compose menu | `legacy/ui/legacy/src/main/res/menu/message_compose_option.xml` | Request icon + text for Send and attachment actions. |
| Compose content | `legacy/ui/legacy/src/main/res/layout/message_compose_content.xml` | Increased editor spacing and min lines; unified subject surface. |
| Recipient rows | `legacy/ui/legacy/src/main/res/layout/message_compose_recipients.xml` | Rounded recipient containers, 56dp min height. |
| Recipient row background | `legacy/ui/legacy/src/main/res/drawable/aster_recipient_field.xml` | Rounded 14dp field with theme-aware border. |
| Recipient chips | `legacy/ui/legacy/src/main/res/layout/recipient_token_item.xml` | 36dp chips and padding. |
| Chip drawable | `legacy/ui/legacy/src/main/res/drawable/aster_recipient_chip.xml` | Rounded 18dp chip. |
| Suggestions | `legacy/ui/legacy/src/main/res/layout/recipient_dropdown_item.xml` | Increased contact suggestion spacing. |
| Compose attachments | `legacy/ui/legacy/src/main/res/layout/message_compose_attachment.xml` | Rounded 14dp flat cards; 48dp remove button. |
| Message header | `legacy/ui/legacy/src/main/res/layout/message_view_header.xml` | Header surface, rounded participant section, styled Reply and More actions. |
| Read attachments | `legacy/ui/legacy/src/main/res/layout/message_view_attachment.xml` | Matched compose attachment cards. |
| Light colors | `legacy/ui/legacy/src/main/res/values/aster_colors.xml` | Light-theme outlines, action and conversation colors. |
| Dark colors | `legacy/ui/legacy/src/main/res/values-night/aster_colors.xml` | Dark-theme equivalents for the same resources. |
| Action background | `legacy/ui/legacy/src/main/res/drawable/aster_message_action.xml` | Rounded 12dp message-action surface. |
| Conversation background | `legacy/ui/legacy/src/main/res/drawable/aster_conversation_surface.xml` | Rounded 16dp participant surface. |

## Known limitations

- This is an incremental native styling port, NOT an exact Aster Mail UI or feature port.
- The Android project has not been compiled, installed or device-tested in this environment.
- The one-minute option does not guarantee one-minute background polling. WorkManager/OS limits and IMAP push behavior remain to be addressed.
- Existing Thunderbird handlers for sending, attachments, reply, menu, recipient chips and suggestions are retained; no new email behavior was implemented.
- Message conversation threading, collapse/expand behavior, full action redesign, and HTML message dark-mode handling have not been implemented.

## Inbox and navigation follow-up
- `MessageItem.kt`: rounded 14dp message cards, 8dp horizontal and 4dp vertical gutters; existing click/long-click retained.
- `FolderList.kt`: added horizontal folder-list inset; existing folder selection and expansion retained.
- Full Aster layout, search/filter redesign, navigation rail and responsive breakpoints are still pending.

## Account switcher and search UI
- `AccountView.kt`: rounded 16dp account switcher hit area; original account switching callback retained.
- `message_list_toolbar.xml`: theme-aware toolbar surface and horizontal padding.
- `message_list_option_menu.xml`: SearchView expands/collapses through the existing search handler; existing Sort menu is more visible where space permits.
- This does not implement Aster-specific advanced filters or new search backend behavior.

## Inbox refinement
- `MessageList.kt`: filter chips also refine the existing search engine result list (`state.messages`); added an empty/loading message for zero filtered results. This is NOT server-side flag filtering.
- `MessageItemAvatar.kt`: circular clipping, softer accent fill and border.
- Search and pagination must be device-tested, especially empty states and folder changes.
