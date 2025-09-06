# 🚀 Quick Start

## What is ScriptGenie?

ScriptGenie is a revolutionary Chrome extension that combines the power of AI large language models with browser script development. Without programming knowledge, you can create powerful browser automation scripts through natural language conversations.

**Key Advantages:**
- 🤖 **AI-Powered Development**: Supports multiple AI models (DeepSeek, Claude, OpenAI, etc.)
- 🧠 **Context Understanding**: Uses current page as context for more accurate understanding
- 🛠️ **Professional Editor**: Provides a professional code editing experience
- 📸 **Version Management**: Complete snapshot system with version rollback
- 🔒 **Secure & Reliable**: Local storage, no user data collection

## Installation Guide

**Method 1: Chrome Web Store (Recommended)**
1. Open Chrome browser
2. Visit Chrome Web Store
3. Search for "ScriptGenie"
4. Click "Add to Chrome"
5. Confirm installation permissions

**Method 2: Developer Mode Installation**
1. Download extension files（[Click Download](https://github.com/scriptgenieai/scriptgenie/releases)）
2. Open Chrome extensions page (chrome://extensions/)
3. Enable "Developer mode"
4. Click "Load unpacked"
5. Select ScriptGenie folder

## Initial Setup

After installation, complete basic configuration:

1. **Click extension icon**: Find ScriptGenie in Chrome toolbar
2. **Configure AI model**: Click "Model Configuration" to add your AI model

# ⚙️ Basic Configuration

## AI Model Configuration

ScriptGenie supports multiple AI providers. You need to configure at least one model to start using.

**Supported AI Providers:**
- DeepSeek
- Claude
- OpenAI
- SiliconFlow
- OpenRouter

**Configuration Steps:**

1. **Go to Model Configuration**
   - Click "Model Configuration" in main menu

2. **Add New Model**
   - Click "+ Add Model" button
   - Select provider type
   - Fill required information:
     - **API Key**: Obtained from provider
     - **Model ID**: Specific model name (e.g. gpt-4, claude-3)
     - **API URL**: Service endpoint (usually auto-filled)
     - **Notes**: Descriptive label

**API Key Guide:**

- **DeepSeek**: Visit [platform.deepseek.com](https://platform.deepseek.com)
- **OpenAI**: Visit [platform.openai.com](https://platform.openai.com)
- **Claude**: Visit [console.anthropic.com](https://console.anthropic.com)
- **SiliconFlow**: Visit [siliconflow.cn](https://siliconflow.cn)
- **OpenRouter**: Visit [openrouter.ai](https://openrouter.ai)

## Permission Settings

ScriptGenie requires these permissions:

- **Storage**: Save scripts and configurations
- **Active Tab**: Get current page information
- **Script Injection**: Execute generated scripts
- **Network Requests**: Call AI APIs

**How to Set Permissions:**

1. **During Installation**
   - Browser will prompt for permissions
   - Click "Allow" to grant

2. **Manual Setup**
   - Enter `chrome://extensions` (Chrome) or `edge://extensions` (Edge)
   - Find ScriptGenie extension
   - Click "Details"
   - Ensure all permissions are enabled

3. **Troubleshooting**
   - Check permissions if features don't work
   - Try reinstalling to reset permissions
   - Refer to Troubleshooting section if issues persist

# 🛠️ Core Features

## Script Development

Create browser scripts through AI conversation.

**Development Process:**

1. **Describe Requirements**
   - Select target website tab
   - Describe your needs in chat panel

2. **AI Generates Code**
   - AI will generate Tampermonkey-compatible script

3. **Code Editing**
   - Edit code with syntax highlighting
   - Real-time error checking

4. **Save Script**
   - Click "Save" to store script
   - Manage scripts in script list

**Conversation Tips:**

- Be specific about requirements
- Provide concrete examples
- Break complex tasks into steps
- Share test results for optimization

## Version Control

Track script development history.

**Snapshot Features:**

1. **Auto Snapshots**
   - Created on each save
   - Record complete code state

2. **Version Rollback**
   - Revert to any previous version

**Snapshot Management:**
- Stores up to 30 snapshots
- Pin important versions

## Smart Context

**Multi-dimensional Context:**
- **Page Context**: Current webpage information
- **Code Context**: Current script code
- **Role Settings**: Customize AI behavior
- **History**: Previous conversations

## Role Management

Configure AI roles for specialized assistance.

**Preset Roles:**
System provides default roles

**Custom Roles:**
1. Modify role configuration
2. Save and apply to conversations

# 🔧 Troubleshooting

## Common Issues

**Q: AI not responding or slow?**
A:
1. Check network connection
2. Verify API Key
3. Check provider status
4. Try different model

**Q: Script not working?**
A:
1. Check script syntax
2. Verify URL patterns
3. Check browser console
4. Verify permissions

**Q: Editor display issues?**
A:
1. Refresh extension
2. Restart browser
3. Check browser version
4. Reset extension data

## Debugging Guide

**Enable Debug Mode:**
1. Open DevTools (F12)
2. Go to Console tab
3. Check ScriptGenie logs

**Debug Commands:**
```javascript
// Check script status
scriptGenie.getScriptStatus()

// Check model config
scriptGenie.getModelConfig()
```

## Support

For unresolved issues:

- **GitHub Issues**: [Submit report](https://github.com/scriptgenieai/Feedback/issues)
- **Email**: scriptgenieai@outlook.com

**Include in report:**
- Detailed description
- Reproduction steps
- Browser & OS version
- Console errors
- Relevant script code