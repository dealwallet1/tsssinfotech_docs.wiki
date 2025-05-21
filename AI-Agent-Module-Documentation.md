
Installation and Setup Guide

1.Clone and Install Dependencies

git clone https://github.com/dealwallet1/odoo.git

Copy the cloned odoo repo requirements.txt dependencies and paste in main odoo files requirements.txt where server is running.

py -3.10 -m venv venv

venv/Scripts/activate

pip install -r requirements.txt

# Install the module
python odoo-bin -c odoo.conf -d odoo -u ai_agent_module

2. Access Odoo Instance

After successful server startup, access your Odoo instance at:

http://localhost:8069

3. Activate the Module

Navigate to Apps

Search for "AI Agent Module" in the tools category

Click Install or Update if already installed

Module Features

AI Agent Dashboard

After installation, you'll see the AI Agent app in your Odoo menu

The dashboard includes:

AI Agent Conversations

AI Agent Configuration

Configuration

Navigate to AI Agent > Config

Set up your AI agent with the following parameters:

Name: Identifier for your AI agent

Model: Select the AI model to use (e.g., GPT-3.5, GPT-4)

API Key: Your OpenAI API key

Organization ID: Your OpenAI organization ID (if applicable)

Customer ID: Identifier for customer/tenant (if applicable)

Conversation History

The AI Agent Conversations dashboard displays:

All historical interactions between users and the AI agent

Timestamps for each conversation

Conversation context and responses

Integration with Live Chat

1. Set Up Live Chat Channel

Navigate to Live Chat application

Select or create a channel

In channel settings:

Choose your AI Agent as the operator

Save the configuration

2. Test on Website

Navigate to your Website

Look for the message icon in the bottom right corner

Click the icon to open the chat popup

Verify your AI Agent is listed as the operator

Begin conversation by asking questions - the AI Agent will respond in real-time