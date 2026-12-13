# Background Badge Deleter for Roblox

An elegant, open-source instrument to effortlessly mass-delete unwanted Roblox badges from your inventory.

## Features
- **Mass Deletion:** Delete hundreds of badges with a single click.
- **Smart Targeting:** Filter your inventory by typing specific keywords.
- **Whitelist Protection:** Protect badges from deletion by typing a whitelist phrase.
- **Background Execution:** Safe to close the popup while deleting; progress persists automatically with adaptive rate-limit recovery.

## Security
This extension is completely safe and open-source. It does not require any dangerous permissions, and it does not access or read your `.ROBLOSECURITY` cookie. All API calls are made securely through your active browser session.

## Installation
- [Chrome Web Store](https://chromewebstore.google.com/detail/ocmhclefhgfijgcccoojbjhbnchinfgf)
- [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/roblox-badger-deleter/)
- [Project Website & Privacy Policy](https://vector-badger.github.io/roblox-badge-deleter/)

## Credits
- Developed by **Badger Dev**
- *Independent open-source utility; not affiliated with, endorsed by, or sponsored by Roblox Corporation.*

## License
Licensed under the **GNU General Public License v3.0 (GPL-3.0-or-later)**. See [LICENSE](LICENSE) for full terms.

## Support
If you find this tool useful, consider supporting the developer:
- **International:** [Buy me a coffee on Ko-fi](https://ko-fi.com/badgerdev)
- **Brasil (Pix):** [Apoie via LivePix](https://livepix.gg/vectorbadger)

## 🛠️ For Developers & Contributors (Automated Deployment)

**Note:** This repository uses a highly automated deployment pipeline. 
If you are contributing to this project and wish to build the cross-browser `.zip` files, simply ensure you have Node.js installed and run:

```bash
npm install
npm run build
```
This will automatically strip developer files, mutate the `manifest.json` for Firefox compatibility, and output both `ChromeBadgeDeleter.zip` and `FirefoxBadgeDeleter.zip` in the parent directory.

*Note: The `npm run deploy` command requires a configured `.env` file with Google and Mozilla API keys and is strictly for the repository owner.*
