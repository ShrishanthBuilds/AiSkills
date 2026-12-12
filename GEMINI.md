# Global Agent Preferences

- **Skills on demand only**: Only read and follow a `SKILL.md` when the user's task directly requires that skill. Do not load or apply unrelated skills.
- **Swarm & multi-agent delegation on demand only**: Keep simple or single-step tasks in the main agent. Only delegate to subagents when a task genuinely benefits from parallel or isolated work, and only use Swarm when `/swarm` is invoked.
- **Browser preference (Obscura only)**: For headless browser automation, page rendering, screenshots, PDF export, scraping, and CDP/MCP browser workflows, always use `obscura` (`C:\Users\mdnik\.local\obscura\obscura.exe`) and do not launch or use other browsers (Chrome, Edge, Chromium, Playwright's bundled browser, or Puppeteer's Chromium).

