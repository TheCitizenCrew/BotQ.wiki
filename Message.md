# BotQ Message

## Fields

### id

The unique auto increment message identifier.

### channel_id

The message's channel id. It's a foreign key.

### label

The message label. It's some user text without software meaning.

### priority

The message's priority permit to play a prioritized message and abort the current playing message.

### priority_action

When a prioritized message arrived, the priority_action field informs how to interrupt (or not) the current playing one.

possibles values:
+ pause : interrupt but resume after prioritized message stopped;
+ stop : interrupt the current message and forget it
+ simult : do not interrupt the current message but simultaneous playing the prioritized one

default value:
+ pause

### play_loop

If no other message the current one can infinite plays.

### play_at_time

The message will be played at this time, if there is not a prioritized message.

### play_duration

If the message does not contains a timed content, like video, the play_duration field indicate how long to play the message, like a web page.

### content_type

The message content type (the media type to play).

### content

The data for content_type.

### status_got

At the time the client start processing the message it say to server that it got the message. The message won't be sent any more to the client.

### status_done

When the client finished playing a message it informs the server that it has done.

### status_aborted

Like status_done but to tell that the message play was aborted, because of a prioritized message or something else.

### created_at

ORM managed field to memorize the message created date & time. Eloquent timestamps().

### updated_at

ORM managed field to memorize the message last updated date & time. Eloquent timestamps().

### deleted_at

ORM managed field to memorize the message deleted date & time. Eloquent softDeletes().
