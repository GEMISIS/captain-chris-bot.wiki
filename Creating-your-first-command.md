# Creating the Command Itself

TBD

# Connecting the Command to the Bot

Adding commands is fairly straightforward, simple update the [Commands array in src/commands/command-list.ts](../../src/commands/command-list.ts#L27) with your command.

Now you can run the command with the following:

```bash
npm run command '{"name": "poke", "options": [{"value": "123"}]}'
```