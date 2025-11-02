# Day Copilot API Documentation

[![Mintlify](https://img.shields.io/badge/Powered%20by-Mintlify-blue)](https://mintlify.com)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success)](https://docs.daycopilot.ai)

> Comprehensive API documentation for Day Copilot - AI-powered task and event management platform

## Overview

This repository contains the complete API documentation for Day Copilot, built with [Mintlify](https://mintlify.com). The documentation covers:

- **REST API** - Complete reference for tasks, events, and contexts
- **Authentication** - OAuth 2.0 and JWT token management
- **Core Concepts** - Data models, versioning, and security
- **Practical Guides** - Step-by-step tutorials and examples
- **MCP Protocol** - Model Context Protocol integration (planned)

## Quick Start

### Prerequisites

- Node.js 16+
- npm or yarn

### Local Development

1. **Install Mintlify CLI**

   ```bash
   npm install -g mintlify
   ```

2. **Start Development Server**

   ```bash
   mint dev
   ```

   Preview at: http://localhost:3000

3. **Validate Configuration**

   ```bash
   mint validate
   ```

   Checks `docs.json` for errors before deployment.

## Documentation Structure

```
.
├── index.mdx                    # Landing page
├── quickstart.mdx               # 5-minute tutorial
├── authentication.mdx           # OAuth & JWT
├── rate-limits.mdx              # Rate limiting guide
├── concepts/                    # Core concepts
│   ├── architecture.mdx
│   ├── tasks-events-contexts.mdx
│   ├── draft-workflow.mdx
│   └── row-level-security.mdx
├── guides/                      # Practical guides
│   ├── first-api-call.mdx
│   ├── managing-tasks.mdx
│   ├── working-with-events.mdx
│   ├── error-handling.mdx
│   └── webhooks.mdx
└── api-reference/               # API reference
    └── introduction.mdx
```

## OpenAPI Integration

The API reference is auto-generated from our OpenAPI 3.0 specification:

- **Endpoint:** `https://app.daycopilot.ai/api/v1/docs/openapi.json`
- **Configuration:** See `docs.json` → `openapi` field
- **Source:** `/apps/web/app/api/v1/_contracts/openapi.ts` (in main repo)

Test the endpoint:

```bash
curl https://app.daycopilot.ai/api/v1/docs/openapi.json
```

## Performance Optimization

### Enable Caching (Local Development)

```bash
export MINTLIFY_CACHE=true
mint dev
```

### Disable Analytics (Local Development)

```bash
export MINTLIFY_ANALYTICS=false
mint dev
```

### Custom Port

```bash
mint dev --port 3001
```

## Deployment

Changes are automatically deployed via Mintlify's GitHub App:

1. Commit your changes
2. Push to `main` branch
3. Deployment happens automatically (~30 seconds)

```bash
git add .
git commit -m "docs: Update authentication guide"
git push origin main
```

## Writing Documentation

### MDX Format

All documentation is written in MDX (Markdown + JSX):

- Standard Markdown works as-is
- Use Mintlify components for enhanced UI
- Multi-language code examples supported

### Available Components

- `<Card>` - Navigation cards
- `<CardGroup>` - Card layouts
- `<Accordion>` - Collapsible content
- `<Note>` / `<Tip>` / `<Warning>` - Callouts
- `<CodeGroup>` - Multi-language code blocks

### Code Example Format

```mdx
<CodeGroup>

\`\`\`bash cURL
curl -X GET "https://app.daycopilot.ai/api/v1/tasks" \
  -H "Authorization: Bearer $TOKEN"
\`\`\`

\`\`\`javascript JavaScript
const response = await fetch('https://app.daycopilot.ai/api/v1/tasks', {
  headers: { 'Authorization': `Bearer ${token}` }
});
\`\`\`

\`\`\`python Python
import requests
response = requests.get('https://app.daycopilot.ai/api/v1/tasks',
  headers={'Authorization': f'Bearer {token}'})
\`\`\`

</CodeGroup>
```

## Configuration

All configuration is in `docs.json`:

- **Navigation** - Tabs, groups, page order
- **Branding** - Colors, logos, metadata
- **OpenAPI** - API reference integration
- **Features** - Search, analytics, playground

## Common Commands

| Command | Description |
|---------|-------------|
| `mint dev` | Start local development server |
| `mint validate` | Validate docs.json configuration |
| `mint build` | Build for production (optional) |
| `mint --version` | Check Mintlify CLI version |
| `npm update -g mintlify` | Update Mintlify CLI |

## Troubleshooting

### Port 3000 Already in Use

```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill

# Or use different port
mint dev --port 3001
```

### Pages Not Rendering

Check that file paths in `docs.json` match actual files:

```bash
mint validate
```

### OpenAPI Not Loading

Verify the endpoint is accessible:

```bash
curl https://app.daycopilot.ai/api/v1/docs/openapi.json
```

### Clear Cache

```bash
rm -rf .mintlify
mint dev
```

## Content Guidelines

### Writing Style

- **Voice:** Second-person ("you")
- **Tone:** Professional, concise
- **Code:** Include working examples
- **Links:** Use relative paths for internal links

### Before Committing

- [ ] Run `mint validate` to check configuration
- [ ] Test all code examples
- [ ] Verify links work locally
- [ ] Check mobile responsiveness
- [ ] Review for typos and clarity

## Resources

- **Mintlify Documentation:** https://mintlify.com/docs
- **Dashboard:** https://dashboard.mintlify.com
- **Support:** support@mintlify.com

## Project Status

- **Current Phase:** 10-day Mintlify evaluation spike
- **Completion:** ~95% (API docs complete, MCP docs planned)
- **Pages:** 16+ comprehensive documentation pages
- **Code Examples:** 100+ multi-language examples

## Contributing

1. Create a feature branch
2. Make your changes
3. Test locally with `mint dev`
4. Validate with `mint validate`
5. Create pull request

## License

Proprietary - Day Copilot Documentation

---

**Questions?** Contact the API team at api@daycopilot.ai
