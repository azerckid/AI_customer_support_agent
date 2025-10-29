# 🤖 Customer Support Agent

An intelligent, multi-agent customer support system powered by OpenAI's latest models. This system uses specialized AI agents to handle different types of customer inquiries with context-aware routing and comprehensive tool integration.

## ✨ Features

- **🎯 Intelligent Triage**: Automatically routes customer inquiries to the most appropriate specialist
- **👥 Specialized Agents**: Four domain-specific agents for different support areas
- **🎤 Voice Interface**: Real-time audio input/output with voice synthesis
- **💬 Text Interface**: Streamlit-based chat interface for text interactions
- **🔒 Security Guardrails**: Input/output filtering to prevent inappropriate responses
- **📊 Context Awareness**: Maintains customer context across conversations
- **🛠️ Rich Tool Integration**: Comprehensive toolset for each support domain

## 🏗️ System Architecture

### Agent Specialization

1. **🎯 Triage Agent** - Entry point that classifies and routes inquiries
   - Analyzes customer requests
   - Routes to appropriate specialist
   - Handles multi-issue scenarios
   - Provides context-aware handoffs

2. **👤 Account Agent** - User account management
   - Password resets and security updates
   - Profile and email changes
   - Two-factor authentication setup
   - Account deactivation and data export

3. **💰 Billing Agent** - Payment and subscription management
   - Payment processing and refunds
   - Subscription plan changes
   - Invoice and billing disputes
   - Payment method updates

4. **📦 Order Agent** - Order processing and fulfillment
   - Order status and tracking
   - Returns and exchanges
   - Shipping and delivery issues
   - Product availability queries

5. **🔧 Technical Agent** - Technical support and troubleshooting
   - Product diagnostics and troubleshooting
   - Bug reports and feature requests
   - Integration and setup assistance
   - Engineering escalation

### Key Components

- **Voice Pipeline**: Real-time audio processing with OpenAI's voice models
- **Context Management**: SQLite-based session storage for conversation history
- **Tool Integration**: 15+ specialized tools across different domains
- **Guardrails**: Input/output filtering for safety and compliance

## 🚀 Quick Start

### Prerequisites

- Python 3.13 or higher
- UV package manager
- Valid API keys for OpenAI, Serper, and Firecrawl

### Installation

1. **Clone and setup**:
```bash
git clone <repository-url>
cd customer-support-agent
uv sync
```

2. **Configure environment**:
```bash
cp .env.example .env
# Edit .env with your actual API keys
```

3. **Run the application**:
```bash
# Text-based interface
uv run streamlit run main.py

# Voice-enabled interface  
uv run streamlit run main_audio.py
```

## 🔑 Required API Keys

| Service | Purpose | Get Key |
|---------|---------|---------|
| **OpenAI** | AI agent functionality and voice processing | [platform.openai.com](https://platform.openai.com/api-keys) |
| **Serper** | Web search capabilities | [serper.dev](https://serper.dev/) |
| **Firecrawl** | Web scraping and content extraction | [firecrawl.dev](https://firecrawl.dev/) |

## 🛠️ Available Tools

### Account Management Tools
- `reset_user_password()` - Secure password reset with token generation
- `enable_two_factor_auth()` - 2FA setup and configuration
- `update_account_email()` - Email address changes with verification
- `export_account_data()` - GDPR-compliant data export

### Technical Support Tools
- `run_diagnostic_check()` - Automated system diagnostics
- `provide_troubleshooting_steps()` - Step-by-step problem resolution
- `escalate_to_engineering()` - Technical issue escalation

### Billing & Payment Tools
- `process_refund()` - Automated refund processing
- `update_payment_method()` - Payment information updates
- `change_subscription_plan()` - Plan modifications
- `generate_invoice()` - Invoice generation and delivery

### Order Management Tools
- `check_order_status()` - Real-time order tracking
- `initiate_return()` - Return and exchange processing
- `update_shipping_address()` - Delivery address changes
- `check_product_availability()` - Inventory and availability queries

## 🔒 Security

⚠️ **CRITICAL SECURITY REQUIREMENTS:**

- **Never commit `.env` files** - Contains sensitive API keys
- **Rotate exposed keys immediately** - If keys are accidentally committed
- **Use environment variables** - All sensitive data via `.env` file
- **Enable input guardrails** - Prevents off-topic or inappropriate requests
- **Monitor tool usage** - All tool calls are logged for audit purposes

### Security Features
- Input/output guardrails for content filtering
- Secure token generation for password resets
- GDPR-compliant data export functionality
- Comprehensive audit logging

## 📁 Project Structure

```
customer-support-agent/
├── main.py                 # Text interface entry point
├── main_audio.py          # Voice interface entry point
├── workflow.py            # Voice workflow implementation
├── models.py              # Data models and context definitions
├── tools.py               # Tool implementations and utilities
├── output_guardrails.py   # Output filtering and safety
├── my_agents/             # Specialized agent implementations
│   ├── triage_agent.py    # Request routing and classification
│   ├── account_agent.py   # Account management specialist
│   ├── billing_agent.py   # Billing and payment specialist
│   ├── order_agent.py     # Order processing specialist
│   └── technical_agent.py # Technical support specialist
├── .env.example          # Environment variables template
└── README.md             # This file
```

## 🎯 Usage Examples

### Text Interface
```bash
uv run streamlit run main.py
```
- Chat-based interaction
- Real-time agent handoffs
- Conversation history tracking
- Tool execution visualization

### Voice Interface
```bash
uv run streamlit run main_audio.py
```
- Voice input recording
- Real-time audio processing
- Voice synthesis output
- Seamless agent transitions

## 🔧 Customization

### Adding New Agents
1. Create agent file in `my_agents/`
2. Implement agent instructions and tools
3. Add handoff configuration in `triage_agent.py`
4. Update tool imports as needed

### Extending Tools
1. Add new tool functions in `tools.py`
2. Import in relevant agent files
3. Update agent instructions to reference new tools
4. Test tool integration and error handling

## 📊 Performance & Monitoring

- **Session Management**: SQLite-based conversation persistence
- **Tool Logging**: Comprehensive audit trail for all tool usage
- **Error Handling**: Graceful degradation and user-friendly error messages
- **Context Preservation**: Customer information maintained across agent handoffs

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Implement changes with proper testing
4. Update documentation as needed
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Built with ❤️ using OpenAI Agents, Streamlit, and modern Python tooling.**
