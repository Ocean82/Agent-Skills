# 70-Env-Docker-Git-Skill

## Objective
Ensuring clean deployments and infrastructure.

## Hygiene Rules
1. **Git**:
   - Verify `.gitignore` includes `.env`, `node_modules`, `dist`, `.DS_Store`.
   - Flag large binary files accidentally committed.
2. **Environment**:
   - Verify a `.env.example` exists.
   - Ensure no default "secrets" are used for production config.
3. **Docker**:
   - **Multi-stage builds**: Verify separate `build` and `run` stages to keep images small.
   - **No Root**: Ensure `USER node` (or equivalent) is used; never run as root.
   - **Base Image**: Use `alpine` or `slim` variants.
   - **Caching**: Ensure `package.json` is copied and installed before the rest of the source code.
   - **Secrets**: Verify secrets are NOT passed via `ENV` in Dockerfile (use secret mounts or runtime env).
