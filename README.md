# Meysure for Claude

Measure drawings and report quantities in your [Meysure](https://meysure.com/) projects by asking Claude.

## Get started

1. In [Meysure](https://app.meysure.com/), sign in and choose **MCP → Share projects**. Keep that tab open.
2. In Claude Code 2.1.275 or later, install this plugin, then connect Meysure when Claude asks:

   ```
   /plugin install meysure --marketplace meysure/meysure-plugin
   ```

3. Try "Calibrate this page and measure the rooms" or "Total everything by page."

You review each change in Meysure. To skip edit reviews, turn on **Auto** beside the MCP button, only if you trust every connected AI app. Deletions have their own setting.

[Setup guide](https://meysure.com/en/claude/)

## Data

While you share, Claude can request data from **every project visible in that browser profile**, including drawing images if you allow them. Data goes through `https://mcp.meysure.com/mcp`. The plugin runs no code on your computer. [Privacy policy](https://meysure.com/en/privacy/#mcp)
