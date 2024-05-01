# Bot Token Scopes
Scopes that govern what your app can access. This is a list of the CHAOSS Slack bot enabled scopes. A comprehensive list of permission scopes is available at [api.slack.com/scopes](https://api.slack.com/scopes).
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0ab866c8-7fff-2282-619e-4442ccb43da5"><div dir="ltr" style="margin-left:0pt;" align="left">

OAuth Scope | Description
-- | --
[app_mentions:read](https://api.slack.com/scopes/app_mentions:read) | View messages that directly mention @welcometochaoss in conversations that the app is in
[channels:history](https://api.slack.com/scopes/channels:history) | View messages and other content in public channels that welcome-to-CHAOSS has been added to
[channels:join](https://api.slack.com/scopes/channels:join) | Join public channels in a workspace
[channels:read](https://api.slack.com/scopes/channels:read) | View basic information about public channels in a workspace
[chat:write](https://api.slack.com/scopes/chat:write)| Send messages as @welcometochaoss
[chat:write.customize](https://api.slack.com/scopes/chat:write.customize) | Send messages as @welcometochaoss with a customised username and avatar
[chat:write.public](https://api.slack.com/scopes/chat:write.public) | Send messages to channels @welcometochaoss isn't a member of
[groups:history](https://api.slack.com/scopes/groups:history) | View messages and other content in private channels that welcome-to-CHAOSS has been added to
[groups:read](https://api.slack.com/scopes/groups:read) | View basic information about private channels that welcome-to-CHAOSS has been added to
[im:history](https://api.slack.com/scopes/im:history) | View messages and other content in direct messages that welcome-to-CHAOSS has been added to
[im:read](https://api.slack.com/scopes/im:read) | View basic information about direct messages that welcome-to-CHAOSS has been added to
[im:write](https://api.slack.com/scopes/im:write) | Start direct messages with people
[incoming-webhook](https://api.slack.com/scopes/incoming-webhook) | Post messages to specific channels in Slack
[mpim:history](https://api.slack.com/scopes/mpim:history) | View messages and other content in group direct messages that welcome-to-CHAOSS has been added to
[mpim:write](https://api.slack.com/scopes/mpim:write) | Start group direct messages with people
[users:read](https://api.slack.com/scopes/users:read) | View people in a workspace
[users:write](https://api.slack.com/scopes/users:write) | Set presence for welcome-to-CHAOSS

</div></b><!--EndFragment-->
</body>
</html>

# Event Subscriptions
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c63b581e-7fff-6af4-871a-91d28eff0952"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">These are the subscribed bot events. The other available events are documented at </span><a href="https://api.slack.com/events" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">api.slack.com/events</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Event Name | Description | Required Scope
-- | -- | --
[member_joined_channel](https://api.slack.com/events/member_joined_channel) | A user joined a public or private channel | channels:read or groups:read
[message.channels](https://api.slack.com/events/message.channels) | A message was posted to a channel | channels:history
[message.groups](https://api.slack.com/events/message.groups) | A message was posted to a private channel | groups:history
[message.im](https://api.slack.com/events/message.im) | A message was posted in a direct message channel | im:history
[message.mpim](https://api.slack.com/events/message.mpim) | A message was posted in a multiparty direct message channel | mpim:history
[team_join](https://api.slack.com/events/team_join) | A new member has joined | users:read

</div></b><!--EndFragment-->
</body>
</html>
