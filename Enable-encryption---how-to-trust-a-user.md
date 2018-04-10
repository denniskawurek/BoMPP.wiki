To enable encryption you need to trust a user.
If you try to send a message to user who is untrusted, you will get an error like `There are undecided identities` followed by a list of devices with fingerprints which you need to trust.

To do this you need to call the command `/trust [JID]`.

In the next step you will get presented the list from above with the current decision status.
Compare the fingerprints with the client you want to chat with.
If they are the same you can trust the identity by pressing the `1` followed by enter.

Congratulation! Your bot trusted an identity and can now start encrypted chatting with the user.

Hints:
The client needs an application which is able to send OMEMO messages. For Android there are many like e.g. conversations.im, zom or XMPP Jabber Client, to name some.
On this side you also need to trust the identity of the bot. To see the fingerprint of the bot you have to call the command `/fingerprint`.