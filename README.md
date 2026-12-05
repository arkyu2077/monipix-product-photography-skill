# Monipix Product Photography (`monipix-product-photography`)

Turn a product image into polished commercial photography with Monipix.

Powered by **Monipix** Remote MCP (`https://product-photography.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-product-photography-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-product-photography-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-product-photography": {
      "url": "https://product-photography.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Turn this product image into four clean studio photos`
- `Create a luxury campaign set for this product`
- `Make vertical social product photos from this image`

## Links
- Product page: https://monipix.com/
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
