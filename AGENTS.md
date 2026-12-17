# Moss

Moss embeds a Spring application context in Minecraft plugins.

- Start in `moss/` for shared context and lifecycle behaviour. Keep platform code in
  `moss-paper/`, `moss-velocity/` or `moss-bungeecord/`.
- For integration changes, check the matching consumer in `example-plugins/` and the relevant
  [README](README.md) setup or lifecycle section. Preserve documented bootstrap contracts.
- For dependency changes check `settings.gradle` and the affected module's build script.

## Changes

- Inspect nearby code and tests. Read CI only for build, packaging or release work.
- Follow existing ownership and error handling. Surface failures and keep blocking I/O
  off server threads. Preserve public APIs unless the task requires a documented change.
- Update affected examples, configuration and operator documentation alongside behaviour.
- Use the Gradle wrapper and existing build conventions. Run the affected module's checks,
  then the full build for shared changes. Check the diff and report any unverified behaviour.

## Delivery

- Follow the user's Git permissions, including standing authorization. Without permission,
  ask before committing or pushing. Preserve unrelated work and never bypass hooks.
- Pushes to `release` and `snapshot` publish to Nexus. Check the deployment workflow before pushing.
