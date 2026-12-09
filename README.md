<div align="center">

<img width="100%" src="docs/banner.png" alt="Velolist Banner">

<p><b>Velolist</b> is a high-performance, security-hardened whitelist plugin for Velocity proxies with first-class Bedrock (Floodgate) support, fully managed in-game.</p>

<p>
  <img src="https://img.shields.io/badge/Velocity-3.3+-2196F3?style=for-the-badge" alt="Velocity 3.3+" />
  <img src="https://img.shields.io/badge/Java-21+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21+" />
  <img src="https://img.shields.io/badge/Floodgate-Optional-9C27B0?style=for-the-badge" alt="Floodgate Optional" />
  <img src="https://img.shields.io/badge/License-MIT-4CAF50?style=for-the-badge" alt="MIT License" />
</p>

</div>

---

<div align="center">
  <h2>What It Does</h2>
  <p>
    <b>In-Game Management</b>: add, remove, and check players directly from the proxy console or in-game with <code>/vlist</code> &mdash; no file editing required.<br>
    <b>Bedrock / Floodgate Support</b>: distinguishes Bedrock players with a <code>.Name</code> prefix so Java and Bedrock usernames never collide.<br>
    <b>In-Memory Cache</b>: verifies joins against an in-memory UUID set for instant authentication with zero disk I/O on the login path.<br>
    <b>Platform Badges</b>: shows <code>[Java]</code> / <code>[Bedrock]</code> markers in <code>list</code> and <code>check</code> views.<br>
    <b>Bypass Permission</b>: grants staff and admins <code>velolist.bypass</code> to skip the whitelist.<br>
    <b>Configurable Kick Message</b>: supports both MiniMessage and legacy color codes.<br>
    <b>Smart Tab Completion</b>: context-aware suggestions for subcommands and player names.
  </p>
  <p>
    <i>Forked from <a href="https://github.com/0PandaDEV/Vitelist">PandaDEV's Vitelist</a> to add in-game command management and improve reliability.</i>
  </p>
</div>

---

<div align="center">
  <h2>Commands &amp; Permissions</h2>
</div>

| Command | Permission | Description |
|---|---|---|
| `/vlist on` | `velolist.on` | Turn the whitelist on. |
| `/vlist off` | `velolist.off` | Turn the whitelist off. |
| `/vlist add <player\|uuid>` | `velolist.add` | Add a Java (`Name`) or Bedrock (`.Name`) player. |
| `/vlist remove <player\|uuid>` | `velolist.remove` | Remove a player from the whitelist. |
| `/vlist check <player\|uuid>` | `velolist.check` | Check if a player or UUID is on the whitelist. |
| `/vlist list [page]` | `velolist.list` | View whitelisted players with platform badges. |
| `/vlist status` | `velolist.user` | View current whitelist status and count. |
| `/vlist reload` | `velolist.reload` | Reload the whitelist and config from disk. |

> Aliases: `/velolist`, `/vlist`.

```yaml
permissions:
  velolist.*:
    description: Full access to all Velolist commands
    default: op
  velolist.add:
    description: Allows adding players
    default: op
  velolist.remove:
    description: Allows removing players
    default: op
  velolist.check:
    description: Allows checking whitelist status of a player
    default: op
  velolist.on:
    description: Allows enabling the whitelist
    default: op
  velolist.off:
    description: Allows disabling the whitelist
    default: op
  velolist.list:
    description: Allows viewing the whitelist
    default: op
  velolist.reload:
    description: Allows reloading the configuration
    default: op
  velolist.bypass:
    description: Allows bypassing the proxy whitelist
    default: false
```

---

<div align="center">
  <h2>Configuration</h2>
</div>

`plugins/velolist/config.yml`:

```yaml
whitelist-enabled: true
kick-message: "&cYou are not whitelisted on this server."
whitelisted-uuids: []
```

---

<div align="center">
  <h2>Quick Install</h2>
  <p>
    Requires <b>Velocity 3.3.0+</b> and <b>Java 21+</b>.<br>
    <i>(Optional: <a href="https://geysermc.org/download#floodgate">Floodgate</a> &mdash; only needed for Bedrock player names.)</i><br><br>
    Download <code>velolist-2.2.0.jar</code> from <a href="https://github.com/Dxrmy/velolist/releases">Releases</a>, drop it into your Velocity <code>plugins/</code> folder, and restart the proxy.
  </p>
</div>

---

<details>
<summary><strong>Technical Details &amp; Building from Source</strong></summary>

- Built against <code>velocity-api 3.4.0-SNAPSHOT</code> and Configurate YAML; shaded with the Maven Shade plugin into a single jar.
- The whitelist is a <code>ConcurrentHashMap</code>-backed UUID set loaded from <code>config.yml</code>; joins are checked in <code>LoginEvent</code> before the player reaches a backend server.
- Build with <b>JDK 21</b>:

```bash
git clone https://github.com/Dxrmy/velolist.git
cd velolist
mvn clean package
```

The compiled jar is written to `target/velolist-2.2.0.jar`.

</details>

---

## License

MIT License. See [LICENSE](LICENSE) for details.
