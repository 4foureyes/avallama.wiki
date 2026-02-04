# Avallama Guide

This guide provides an overview of how to install, configure and use avallama.

## Installation
Installation instructions are available in the [README](https://github.com/4foureyes/avallama/blob/main/README.md) of the repository. 

## Getting started

When you launch avallama for the first time, you will be greeted by a short optional guide to show you a little bit of the application's functionality. This guide appears only once, unless the application is reinstalled or its configuration files are removed.

After the guide is complete, you will be prompted to select how avallama should connect to ollama:
- Run ollama localy, or
- Connect to an ollama instance on your network

This setting can be changed later at any time.

If you choose to run ollama locally, but do not have ollama installed, you will be prompted to install ollama before using the application. This warning should go away once you install ollama.

## Chat
Avallama allows you to chat with open-source LLMs available through Ollama.

To begin:
- Select a downloaded model from the dropdown at the top of the application window
- Enter your message and send it

To delete a chat message, right click on the message and select **Delete**.

When sending a chat the first time after opening the app, allow some time for the model to be loaded into your system's memory.

Switching models is done by selecting a different model from the same dropdown.

If you don't have any models installed, open the **Model Manager** using the icon next to **Settings** in the bottom-right corner.

## Conversations
Conversations can be created by clicking the **New** button in the top right corner. 

All conversations in the app are stored in a local database on your system.

To delete a conversation, including all its messages, right click on the conversation, and select **Delete**.

## Model Manager
The Model Manager provides tools for listing, searching, downloading and removing local models.

When opening the Model Manager for the first time, the local model library needs to be setup. This process downloads model metadata from the official ollama website. This can take several minutes to complete, please do not close the application during this step.

Once the model metadata has been collected, you can browse available models, download new ones, or remove existing ones. Selecting **Learn more** on a model opens its page on the official ollama website.

When downloading, depending on the **Parallel downloads** setting, models will either be downloaded sequentially, or at the same time. Parallel downloads currently support **up to 5** downloads at once.

To update the local model library, use the **Update model library** button in **Settings**.

## Settings
Available settings are:

**General**
- **Language**: Currently only English or Hungarian. The app needs to be restarted for these changes to take effect.
- **Color scheme**: Light, Dark or System

**Chat Behavior**

- **Scroll to bottom**: Automatic, Button, or none
- **Show informational messages**: Toggle displaying informational messages about the model and the app's status on the top of the conversation

**Ollama Connection**

- **Ollama API Host**: default is localhost
- **Ollama API Port**: default is 11434

**Application Behavior**
- **Parallel downloads**: Enable downloading multiple models at the same time. When disabled, models will be downloaded sequentially in a queue.

**Utilities**
- **Update model library**
- **Reset to default**

Additional info about the app and a link to the GitHub repository are also available here.
