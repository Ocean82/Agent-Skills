# 95-Production-Readiness-Skill

## Objective
The final "Go/No-Go" checklist.

## Readiness Audit
1. **Logging**: Are errors logged to a service (Sentry, Logtail) or just `console.error`?
2. **Failure Handling**: What happens if the DB is down? Is there a "Friendly Error Page"?
3. **SEO**: Are Meta tags, OpenGraph tags, and Favicons present?
4. **Analytics**: Is there a way to track user success/failure (PostHog, Google Analytics)?
5. **Scale**: Can the current setup handle a 10x spike in traffic? (Identify obvious bottlenecks).
6. **Domain/SSL**: Verify all links use `https`.
