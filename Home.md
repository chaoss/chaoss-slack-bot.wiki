# Welcome to the chaoss-slack-bot wiki!
Chaoss Slack bot is a Slack app that welcomes newcomers to the CHAOSS Slack community. It was built using [Bolt for JavaScript](https://github.com/SlackAPI/bolt-js) framework.

## Basic Information
### Bot Functions
* When a user joins the team, sends a message in a predefined channel asking them to introduce themselves.
* When a user joins the team, sends an interactive message via DM to determine how they intend to contribute and provide the relevant resources.
* When a user types “newbie” in a channel or to the bot directly, sends an interactive message showing ways you can contribute.
* When a user types “outreachy” in a channel or to the bot directly, responds with information about Outreachy.
* Responds when a user says "hello", "hey" or "hi".
* Can send a DM to all users in the workspace, triggered by the message “intro-CHAOSS”.
### App-Level Tokens
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9e20db05-7fff-2638-bfb3-2d4c1a092213"><div dir="ltr" style="margin-left:0pt;" align="left">

Token Name | Scope
-- | --
welcome-token | connections:write

</div></b><!--EndFragment-->
</body>
</html>
