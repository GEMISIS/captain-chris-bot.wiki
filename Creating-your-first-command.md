# Creating the Command Itself

TBD

# Connecting the Command to the Bot

Adding commands is fairly straightforward, simply update the [Commands array in src/commands/command-list.ts](https://github.com/GEMISIS/captain-chris-bot/blob/main/src/commands/command-list.ts#L32) with your command.

Now you can run the command with the following:

```bash
# Build first so your code is compiled!
npm run build
# Now test the command
npm run command '{"name": "poke", "options": [{"value": "123"}]}'
```