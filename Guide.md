# Avallama Guide

This guide serves as a document to help you get to know avallama.

## Installation
Details on installing avallama are available in the README of the repository. 

Officially supported platforms are: 
- **Windows x64** 
- **Debian GNU/Linux x64**
- **Arch Linux x64**
- **macOS arm64** and **macOS x64** 

The app is frequently tested on **Windows x64**, **Debian GNU/Linux x64** and **macOS arm64**, while additional testing is also conducted on other platforms.

You may also build the app from source on different platforms, but please do not report platform-specific issues on platforms that are not officially supported.

## Getting started

Upon opening the application for the first time, you will be greeted by a short optional guide to show you a little bit of the application's functionality.

This guide only appears the first time you open the app until you reinstall it or delete the configuration files.

After the guide is complete, you will be prompted to select whether you want to run ollama locally, or connect to an ollama instance on your network. Select whichever option is applicable for your setup. This can be changed later in settings.

If you select that you want to run ollama locally, but do not have ollama installed, you will be prompted to install ollama before using the application. This warning should go away once you install ollama.

## Chat
Avallama allows you to chat with open-source LLMs available through Ollama.

To begin a chat, simply select a downloaded model from the dropdown menu at the top of the application window, and send a chat message. When sending a chat the first time after opening the app, allow some time for the model to be loaded into your system's memory.

To switch the model you are chatting with, simply select a different model from the dropdown menu at the top of the application window.

If no models are downloaded, you can navigate to the model manager, located next to the settings icon in the bottom right corner.

## Conversations
Conversations can be created by clicking the "New" button in the top right corner of the application window. All conversations in the app are stored in a local database on your system.

To delete a conversation, including all its messages, right click on the conversation, and click `Delete`.

## Model Manager
The model manager interface is the main interface for managing local LLMs. Here you are able to list, search, download and remove models from your system.

When opening the model manager for the first time, the local model library needs to be setup. This procedure downloads model data from the official ollama website. Please keep in mind that this can take several minutes to complete, please do not close the application while this procedure is running.

Once the model data has been collected, you can start using the model manager to search for, download or remove models from your system.

When viewing a model in the model manager, clicking `Learn more` will open the model's page on the official ollama website.

To update the local model library, simply click the `Update model library` button in Settings.

## Settings
Settings available in the app are:
- **Language**: Currently only English or Hungarian. The app needs to be restarted for these changes to take effect.
- **Color scheme**: Light, Dark or System
- **Scroll to bottom**: Automatic, Button, or none
- **Ollama API Host**: default is localhost
- **Ollama API Port**: default is 11434
- **Show informational message**s: Toggle displaying informational messages about the model and the app's status on the top of the conversation

Here you can also find the `Update model library` and `Reset to default` buttons.

Additional info about the app and a link to the GitHub repository is also found here.
