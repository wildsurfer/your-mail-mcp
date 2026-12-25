# Upgrading from 0.6.x

Pull the image or download the new binary, and restart. The accounts file, the
environment variables and the index stay as they are.

`text` answers differently, and an unknown message id is now an error. Both can
affect a script or a prompt that depends on the output.

When a message has both an HTML and a plain version, `text` returns the HTML
converted to text. Before, it returned the plain version, which in some mail is
only a stub or has errors in it. The plain version still comes back when it has
at least twice as much text and no style sheets or tags in it, when the HTML has
no text, or when w3m is missing or fails. `show` returns it in every case.

Files and invites come after the body. A binary outside the container needs w3m
to convert HTML.

Converted HTML can contain text that a mail program hides from the reader. It
stays inside the untrusted-content markers, like the rest of the message.

Links in converted HTML are numbered, and their addresses are listed after the
body. In tables with data, each cell starts with a `|`. Long runs
of spaces are cut.

The headers and the part list have a simpler format. They no longer follow the
text output of notmuch, with lines such as `header{` and `part{ ID: 1`.

`show`, `thread` and `text` return an error when no message has the given id.
Before, they returned an empty result.

Coming from 0.5.x, read
[the notes for that upgrade](https://github.com/wildsurfer/your-mail-mcp/blob/v0.6.0/docs/upgrading.md)
too.
