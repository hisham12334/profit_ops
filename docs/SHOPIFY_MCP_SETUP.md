# Shopify MCP Setup

Profit Ops should use a local, owned Shopify MCP server instead of depending on a broad external tool surface.

Recommended base:

```text
https://github.com/ajackus/shopify-mcp-server.git
```

Note: if the GitHub repository is unavailable, use the published npm package:

```bash
npm pack @ajackus/shopify-mcp-server
tar -xf ajackus-shopify-mcp-server-*.tgz
mv package mcp-servers/shopify-mcp-server
```

## 1. Clone And Build

From the project root:

```bash
mkdir -p mcp-servers
git clone https://github.com/ajackus/shopify-mcp-server.git mcp-servers/shopify-mcp-server
cd mcp-servers/shopify-mcp-server
npm install
npm run build
```

## 2. Configure A Store

Use one named MCP config per store.

Example:

```json
{
  "mcpServers": {
    "shopify-mystore": {
      "command": "node",
      "args": ["C:/path/to/profit-ops-main/mcp-servers/shopify-mcp-server/build/index.js"],
      "env": {
        "SHOPIFY_STORE_DOMAIN": "yourstore.myshopify.com",
        "SHOPIFY_ACCESS_TOKEN": "shpat_your_token",
        "SHOPIFY_TOOL_ALLOWLIST": "listProducts,getProduct,createProduct,updateProduct,listOrders,getOrder,listCustomers,getCustomer,getInventoryLevels,adjustInventory,listCollections,listLocations,getShopInfo,getSalesReport,getProductAnalytics,getInventoryReport,getConversionReport,getAbandonmentReport"
      }
    },
    "shopify-friendstore": {
      "command": "node",
      "args": ["C:/path/to/profit-ops-main/mcp-servers/shopify-mcp-server/build/index.js"],
      "env": {
        "SHOPIFY_STORE_DOMAIN": "friendstore.myshopify.com",
        "SHOPIFY_ACCESS_TOKEN": "shpat_friend_token",
        "SHOPIFY_TOOL_ALLOWLIST": "listProducts,getProduct,createProduct,updateProduct,listOrders,getOrder,listCustomers,getCustomer,getInventoryLevels,adjustInventory,listCollections,listLocations,getShopInfo,getSalesReport,getProductAnalytics,getInventoryReport,getConversionReport,getAbandonmentReport"
      }
    }
  }
}
```

Switching stores should mean switching the MCP server name, not changing agent behavior.

## 3. Cut Tool Surface Down

Do not expose the full Shopify MCP tool set to Profit Ops.

Too many tools make agent routing worse. Profit Ops should expose a small allowlist.

This local copy includes an allowlist gate in `build/index.js`.

Override the exposed tools with:

```text
SHOPIFY_TOOL_ALLOWLIST=listProducts,getProduct,createProduct
```

Recommended first allowlist:

| Capability | Purpose |
|---|---|
| Get products | Load catalog context |
| Get product | Inspect a specific product |
| Create product | Add approved product |
| Update product | Change approved product fields |
| Publish/unpublish product | Control product visibility |
| Get inventory | Check stock |
| Update inventory | Set approved variant quantities |
| Get collections | Choose product placement |
| Create/update collection | Launch collection support |
| Get orders | Extract sales history |
| Get customers | Extract customer context |
| Get analytics or shop summary | Store-level context if supported |

Everything else should remain hidden unless a workflow proves it is needed.

## 4. Profit Ops Rule

The Product Agent must only call Shopify tools after:

- MCP store identity is verified.
- Product details are complete.
- Price-sensitive changes are approved.
- Variant quantities are confirmed.
- Images are provided or owner approves draft mode.
