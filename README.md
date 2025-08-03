# MyFleaMarket 🏪

**A Personal Marketplace Demo Built with Claude Code Agents & CommerceTools**

MyFleaMarket is a demonstration project that showcases the power of AI-assisted development using Claude Code agents, subagents, context engineering, and CommerceTools as the backend ecommerce engine. Think of it as your personal garage sale in the digital world - perfect for when you're moving houses and need to sell your belongings without dealing with the complexity of eBay or Amazon.

## 🎯 Project Vision

Instead of navigating complex marketplace platforms, MyFleaMarket gives users their own personal marketplace instance. Whether you're decluttering, moving, or just want to sell items within your community, this platform provides a simplified, personalized selling experience.

**Note: This is a DEMO project designed to showcase technical capabilities. It is not intended for commercial use.**

## 🚀 Key Features

- **Personal Marketplace Instances**: Each user gets their own customized marketplace
- **AI-Powered Development**: Built using Claude Code agents and advanced context engineering
- **CommerceTools Integration**: Robust ecommerce backend handling payments, inventory, and orders
- **Garage Sale Experience**: Simplified selling process optimized for personal item sales
- **Subagent Architecture**: Modular AI agents handling different aspects of the platform

## 🏗️ Architecture Overview

### Claude Code Agents Structure

```
MyFleaMarket/
├── agents/
│   ├── marketplace-agent/          # Main marketplace logic
│   ├── inventory-agent/            # Item cataloging and management
│   ├── user-interface-agent/       # Frontend development
│   ├── commercetools-agent/        # Backend integration
│   ├── payment-agent/              # Payment processing
│   └── deployment-agent/           # Infrastructure and deployment
├── subagents/
│   ├── image-processing/           # Product photo optimization
│   ├── pricing-suggestions/        # AI-powered pricing recommendations
│   ├── category-classification/    # Automatic item categorization
│   └── search-optimization/        # Search and discovery features
└── context/
    ├── user-stories/               # Context for user experience
    ├── technical-specs/            # Technical requirements
    └── commercetools-schemas/      # CommerceTools API schemas
```

### Technology Stack

- **AI Development**: Claude Code agents with context engineering
- **Backend**: CommerceTools ecommerce engine
- **Frontend**: React.js with modern UI components
- **Database**: CommerceTools managed data layer
- **Authentication**: CommerceTools customer management
- **Payments**: CommerceTools payment integration
- **Hosting**: Cloud deployment (AWS/Vercel)
- **MCP Servers**: Context7

## 🤖 Claude Code Agents in Action

### 1. Marketplace Agent

**Role**: Orchestrates the overall marketplace functionality
**Responsibilities**:

- User instance creation and management
- Marketplace customization
- Business logic coordination
- Integration between subagents

### 2. Inventory Agent

**Role**: Manages product listings and inventory
**Responsibilities**:

- Item creation and editing
- Photo upload and processing
- Inventory tracking
- Bulk listing operations

### 3. CommerceTools Agent

**Role**: Handles all backend ecommerce operations
**Responsibilities**:

- Product catalog management
- Order processing
- Customer management
- Payment gateway integration

### 4. User Interface Agent

**Role**: Creates and maintains the frontend experience
**Responsibilities**:

- Responsive design implementation
- User experience optimization
- Component development
- Mobile-first approach

## 🛠️ Getting Started with Claude Code

### Prerequisites

- Claude Code CLI installed
- CommerceTools account and API credentials
- Node.js 18+ and npm
- Git for version control

### Installation

1. **Clone and Initialize**

```bash
git clone https://github.com/leonardoleenen/myfleamarket.git
cd myfleamarket
claude-code init --project-type ecommerce
```

2. **Set Up Environment**

```bash
cp .env.example .env
# Configure your CommerceTools credentials
```

3. **Deploy Agents**

```bash
claude-code deploy --agents all
claude-code start --watch
```

### Agent Configuration

Create your `claude-code.config.js`:

```javascript
export default {
  project: "MyFleaMarket",
  agents: {
    marketplace: {
      context: ["user-stories", "marketplace-requirements"],
      dependencies: ["commercetools-agent", "inventory-agent"],
    },
    commercetools: {
      context: ["commercetools-schemas", "api-documentation"],
      apiKeys: ["COMMERCETOOLS_PROJECT_KEY", "COMMERCETOOLS_CLIENT_ID"],
    },
  },
  subagents: {
    enabled: true,
    autoScale: true,
  },
};
```

## 📋 Development Workflow

### 1. Context Engineering Setup

```bash
# Set up project context for agents
claude-code context add --type user-stories ./docs/user-stories/
claude-code context add --type technical-specs ./docs/technical/
claude-code context add --type api-schemas ./schemas/commercetools/
```

### 2. Agent Development

```bash
# Develop with specific agents
claude-code develop --agent marketplace-agent --focus "user onboarding"
claude-code develop --agent inventory-agent --focus "bulk listing features"
```

### 3. Subagent Coordination

```bash
# Deploy coordinated subagents
claude-code subagents deploy --category image-processing
claude-code subagents deploy --category pricing-suggestions
```

## 🔧 CommerceTools Integration

### API Configuration

The CommerceTools agent handles:

- **Product Types**: Custom schemas for garage sale items
- **Categories**: Automatic categorization of household items
- **Inventory**: Real-time stock management
- **Orders**: Simplified checkout process
- **Customers**: Personal marketplace owners
- **Payments**: Integrated payment processing

### Custom Product Schema Example

```json
{
  "name": "GarageSaleItem",
  "attributes": [
    {
      "name": "condition",
      "type": "enum",
      "values": ["new", "like-new", "good", "fair", "poor"]
    },
    {
      "name": "originalPrice",
      "type": "money"
    },
    {
      "name": "story",
      "type": "text",
      "description": "Personal story about the item"
    }
  ]
}
```

## 🎨 Features Showcase

### AI-Powered Features

- **Smart Pricing**: Subagents suggest optimal prices based on item condition and market data
- **Auto-Categorization**: AI classifies items into appropriate categories
- **Photo Enhancement**: Automatic image optimization for better visibility
- **Description Generation**: AI helps write compelling item descriptions

### User Experience

- **One-Click Setup**: Personal marketplace ready in minutes
- **Mobile-First Design**: Optimized for phone-based selling
- **Social Sharing**: Easy sharing of your marketplace with friends and neighbors
- **Local Focus**: Features designed for community-based selling

## 📊 Demo Scenarios

### Scenario 1: Moving Sale

- User creates marketplace instance
- Bulk uploads photos of items
- AI categorizes and prices items
- Shares marketplace link with local community

### Scenario 2: Spring Cleaning

- Gradual item addition over time
- AI suggests seasonal pricing adjustments
- Integrated social media sharing
- Simple order management

## 🧪 Advanced Features (Planned)

- **Multi-Agent Coordination**: Complex workflows managed by agent orchestration
- **Context Learning**: Agents learn from user behavior and preferences
- **Community Features**: Local marketplace discovery
- **AR Integration**: Virtual item preview capabilities

## 📚 Documentation

- [Agent Development Guide](./docs/agent-development.md)
- [CommerceTools Integration](./docs/commercetools-setup.md)
- [Context Engineering Best Practices](./docs/context-engineering.md)
- [Deployment Guide](./docs/deployment.md)
- [API Reference](./docs/api-reference.md)

## 🤝 Contributing

This is a demonstration project showcasing Claude Code capabilities. Contributions are welcome for:

- New agent implementations
- Context engineering improvements
- CommerceTools integration enhancements
- Documentation updates

## 📄 License

MIT License - This project is for demonstration purposes only.

## 🙏 Acknowledgments

- **Anthropic** for Claude Code and AI agent capabilities
- **CommerceTools** for providing robust ecommerce infrastructure
- **Open Source Community** for inspiration and best practices

## 📞 Support

For questions about this demo project:

- Create an issue in this repository
- Check the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)
- Review [CommerceTools documentation](https://docs.commercetools.com/)

---

**Remember**: This is a demonstration project showing the potential of AI-assisted development with Claude Code agents and modern ecommerce infrastructure. It's not intended for production commercial use, but rather as a learning tool and proof of concept.
