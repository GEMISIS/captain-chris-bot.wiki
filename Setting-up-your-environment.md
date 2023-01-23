# Getting Started

Development for the bot is primarily done in a NodeJS environment, with a focus on being fairly minimalistic in terms of things to install. However, there are two primary things you will need to install:

- [NodeJS](https://nodejs.org/) (Version 18.x is Recommended)
- [Visual Studio Code (VSCode)](https://code.visualstudio.com/) - Recommended development IDE

While other IDEs and NodeJS versions may work for development, this wiki will assume you are using these two specifically.

## Recommended VSCode Plugins

There are a few VSCode plugins that are recommended to make your life easier during development:

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) - Used for ensuring the code you write follows our linting rules.
- [Prettify JSON](https://marketplace.visualstudio.com/items?itemName=mohsen1.prettify-json) - Useful for making your JSON files pretty.

# Project Setup

Getting the project setup for development is pretty straightforward. To start, run the following commands to get the code:

```bash
# Clone the repo
git clone https://github.com/GEMISIS/captain-chris-bot.git
# Go into the directory
cd captain-chris-bot
```

From this point on you should be able to open a terminal window with a view like this:

<img width="1680" alt="image" src="https://user-images.githubusercontent.com/3916133/213970910-6b4a8e2d-7d39-41fd-abde-22a3796f1238.png">

Now go ahead and get the project built and run a sample command with the following commands:

```bash
# Install all Node dependencies
npm install
# Build the TypeScript code
npm run build
# Run a sample command
npm run command '{"name": "poke", "options": [{"value": "123"}]}'
```

You should see the following output in your terminal:
<img width="1222" alt="image" src="https://user-images.githubusercontent.com/3916133/213970835-dcad3cf4-c387-4e13-a15f-776d903909c2.png">

**At this stage, you are able to begin creating commands for the bot! If you want to contribute to the infrastructure however, read on!**

# Infrastructure Development Setup

To contribute to the infrastructure of the bot, you'll need a few additional things before moving on:

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
  - Make sure you have set it up with your own AWS account

# Building and Deploying the Infrastructure

This project uses [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html) for its infrastructure, as well as the [Discord Bot CDK Construct](https://constructs.dev/packages/discord-bot-cdk-construct/). As a result, you'll need to build the code, synthesize a CloudFormation stack, and then deploy the stack to your AWS account. You can do so with the following commands:

```bash
# Compile the TypeScript code
npm run build
# Synthesize the CDK application
cdk synth
# Deploy the CDK application
cdk deploy
```

After this, you'll need to update your AWS Secrets Manager secret created from this deployment with the following JSON structure:

```json
{
    "applicationId": "123",
    "publicKey": "456",
    "botToken": "789",
    "authToken": "789"
}
```

This information is used when validating things with Discord's APIs. Once you have done this, you can get deploy your API Gateway endpoint, and enter its URL into your Discord bot's `INTERACTIONS ENDPOINT URL` section. This will have Discord reach out to your endpoint going forward. You can learn more about creating a bot via Discord's documentation [here](https://discord.com/developers/docs/getting-started).