# 80-Performance-Skill

## Objective
Speed up the app without spending a dime on hardware.

## Optimization Targets
1. **Frontend**:
   - Detect "Re-render loops" (unstable objects in dependency arrays).
   - Suggest `Image Optimization` (WebP, lazy loading, sizing).
   - Recommend `Code Splitting` for large routes.
   - Identify heavy libraries that can be replaced with lighter alternatives (e.g., `moment` -> `dayjs`).
2. **Backend/Database**:
   - Find "N+1 Queries" (fetching related data in a loop).
   - Suggest `Indexes` for columns used in `WHERE` or `JOIN` clauses.
   - Identify missing `Caching` (Redis or In-memory) for slow, frequent requests.
3. **Network**:
   - Suggest `Debouncing` or `Throttling` for search inputs or scroll events.
   - Verify `Compression` (Gzip/Brotli) is suggested for the server.
