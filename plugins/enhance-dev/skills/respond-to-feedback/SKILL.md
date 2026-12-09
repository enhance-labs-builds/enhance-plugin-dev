---
name: respond-to-feedback
description: Act on clear Enhance canvas and prototype feedback, implement the underlying change, republish when needed, and verify the result. Use when a user asks to address, resolve, or work through review comments.
---

# Respond to feedback

Do what each clear review comment on an Enhance canvas asks, on the canvas or in the source its prototype was published from. Reply to and resolve the ones you finished, and leave open the ones you could not act on.

## Tools

- The description of `feedback_read` shows how to read the comment threads on a canvas.
- The descriptions of `feedback_reply` and `feedback_set_resolved` show how to answer a thread and resolve it.
- The description of `canvas_search_layers` shows how to find a layer by its name. When you know the name of a layer, search by the name first, then read that layer's screen. Pass `next` back as `after` until it is null, also when an answer holds no match. A part of a long name is enough; do not send a whole paragraph. The first layer above a match is its screen, and a match with nothing above it is a screen itself. If a read of that screen says it is absent, the canvas does not show the match.
- The descriptions of `canvas_read` and `canvas_update_html` show how to read a screen and change it.
- The description of `prototype_publish` shows how to update a prototype from changed source.
