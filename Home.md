# Slash Command Reference

This page details the slash commands available for the Offkai Bot.

**Permissions:** Most commands require the user to have the `Offkai Organizer` role within the server (this role ID is configured in `config.py`).

---

## `/create_offkai`

Creates a new offkai event and its associated discussion thread.

**Description:** Create a new offkai in the current channel.

**Parameters:**

| Parameter          | Description                                                               | Required |
| :----------------- | :------------------------------------------------------------------------ | :------- |
| `event_name`       | The unique name for the event (e.g., "Hasu 4L Yokohama D2").              | Yes      |
| `venue`            | The name of the venue where the offkai will be held.                      | Yes      |
| `address`          | The full address of the venue.                                            | Yes      |
| `google_maps_link` | A direct link to the venue on Google Maps.                                | Yes      |
| `date_time`        | The date and time of the offkai (Format: `YYYY-MM-DD HH:MM`, assumes JST). | Yes      |
| `drinks`           | Comma-separated list of specific drink choices available for this event.  | No       |
| `announce_msg`     | An optional message to include in the announcement post.                  | No       |

**Behavior:**

1.  Checks if an event with the same name already exists.
2.  Validates the `date_time` format.
3.  Creates a new public thread in the channel where the command was used, named after the `event_name`.
4.  Creates a new `Event` record in the bot's data.
5.  Sends an initial message into the new thread containing the event details, standard rules (`OFFKAI_MESSAGE`), and buttons for users to interact with (Confirm Attendance, Withdraw, Attendance Count).
6.  Sends a confirmation message back to the channel where the command was run, linking to the newly created thread and including the `announce_msg` if provided.

---

## `/modify_offkai`

Modifies the details of an existing, non-archived offkai event.

**Description:** Modifies an existing offkai event.

**Parameters:**

| Parameter          | Description                                                                    | Required | Autocomplete |
| :----------------- | :----------------------------------------------------------------------------- | :------- | :----------- |
| `event_name`       | The name of the event to modify.                                               | Yes      | Yes          |
| `update_msg`       | A message explaining the reason for the modification (posted in event thread). | Yes      | No           |
| `venue`            | The *new* name for the venue.                                                  | No       | No           |
| `address`          | The *new* full address for the venue.                                          | No       | No           |
| `google_maps_link` | The *new* Google Maps link for the venue.                                      | No       | No           |
| `date_time`        | The *new* date and time (Format: `YYYY-MM-DD HH:MM`, assumes JST).             | No       | No           |
| `drinks`           | The *new*, comma-separated list of allowed drinks. Overwrites previous list.   | No       | No           |

**Behavior:**

1.  Finds the specified event (must not be archived).
2.  Updates the event data with any provided optional parameters.
3.  Saves the updated event data.
4.  Edits the main event message in the thread to reflect the changes.
5.  Sends the provided `update_msg` as a separate message in the event thread.
6.  Sends an ephemeral confirmation back to the user who ran the command.

---

## `/close_offkai`

Closes attendance registration for an active offkai event.

**Description:** Close responses for an offkai.

**Parameters:**

| Parameter   | Description                                        | Required | Autocomplete |
| :---------- | :------------------------------------------------- | :------- | :----------- |
| `event_name`| The name of the event to close registration for.   | Yes      | Yes          |
| `close_msg` | An optional message to post in the event thread.   | No       | No           |

**Behavior:**

1.  Finds the specified event (must be open and not archived).
2.  Sets the event's status to `open = False`.
3.  Saves the updated event data.
4.  Updates the main event message in the thread, disabling the "Confirm Attendance" and "Withdraw Attendance" buttons and potentially changing the view.
5.  Sends the `close_msg` (if provided) as a separate message in the event thread.
6.  Sends an ephemeral confirmation back to the user who ran the command.

---

## `/reopen_offkai`

Reopens attendance registration for a closed, non-archived offkai event.

**Description:** Reopen responses for an offkai.

**Parameters:**

| Parameter    | Description                                          | Required | Autocomplete |
| :----------- | :--------------------------------------------------- | :------- | :----------- |
| `event_name` | The name of the event to reopen registration for.    | Yes      | Yes          |
| `reopen_msg` | An optional message to post in the event thread.     | No       | No           |

**Behavior:**

1.  Finds the specified event (must be closed and not archived).
2.  Sets the event's status to `open = True`.
3.  Saves the updated event data.
4.  Updates the main event message in the thread, re-enabling the "Confirm Attendance" and "Withdraw Attendance" buttons.
5.  Sends the `reopen_msg` (if provided) as a separate message in the event thread.
6.  Sends an ephemeral confirmation back to the user who ran the command.

---

## `/archive_offkai`

Archives an offkai event, hiding it from most lists and optionally archiving the thread.

**Description:** Archive an offkai.

**Parameters:**

| Parameter   | Description                     | Required | Autocomplete |
| :---------- | :------------------------------ | :------- | :----------- |
| `event_name`| The name of the event to archive. | Yes      | Yes          |

**Behavior:**

1.  Finds the specified event (must not be already archived).
2.  Sets the event's status to `archived = True`.
3.  If the event was still open, it also sets `open = False` and updates the message view one last time.
4.  Saves the updated event data.
5.  (Optional) Attempts to archive and lock the associated Discord thread.
6.  Sends an ephemeral confirmation back to the user who ran the command.
7.  Archived events will no longer appear in autocomplete lists for most commands.

---

## `/broadcast`

Sends a message to the discussion thread associated with an offkai event.

**Description:** Sends a message to the offkai channel.

**Parameters:**

| Parameter   | Description                                  | Required | Autocomplete |
| :---------- | :------------------------------------------- | :------- | :----------- |
| `event_name`| The name of the event whose thread to use.   | Yes      | Yes          |
| `message`   | The message content to send to the thread.   | Yes      | No           |

**Behavior:**

1.  Finds the specified event.
2.  Retrieves the event's associated thread channel ID.
3.  Sends the provided `message` content as a new message in that thread.
4.  Sends an ephemeral confirmation back to the user who ran the command.

---

## `/delete_response`

Manually removes a specific user's attendance response for an event.

**Description:** Deletes a specific user's response to an offkai.

**Parameters:**

| Parameter   | Description                                       | Required | Autocomplete |
| :---------- | :------------------------------------------------ | :------- | :----------- |
| `event_name`| The name of the event to remove the response from. | Yes      | Yes          |
| `member`    | The Discord member whose response should be deleted. | Yes      | No           |

**Behavior:**

1.  Finds the specified event.
2.  Removes the response associated with the given `member`'s user ID from the event's response data.
3.  Saves the updated response data.
4.  (Optional) Attempts to remove the specified `member` from the event's discussion thread.
5.  Sends an ephemeral confirmation or error message back to the user who ran the command.

---

## `/attendance`

Displays the current attendance list and total count for an event.

**Description:** Gets the list of attendees and count for an event.

**Parameters:**

| Parameter   | Description                                     | Required | Autocomplete |
| :---------- | :---------------------------------------------- | :------- | :----------- |
| `event_name`| The name of the event to get attendance for.    | Yes      | Yes          |

**Behavior:**

1.  Finds the specified event.
2.  Retrieves all responses for that event.
3.  Calculates the total number of attendees (including +1s specified in each response).
4.  Generates a list of attendee names (displaying the responder's username, plus entries like "Username +1", "Username +2" for extra people).
5.  Sends the total count and the formatted attendee list as an ephemeral message back to the user who ran the command. The list may be truncated if it exceeds Discord's message length limits.

---
