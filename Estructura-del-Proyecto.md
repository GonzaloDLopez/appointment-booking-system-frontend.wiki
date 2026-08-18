# Project structure

```text
src/
|- api/          # Typed HTTP clients and API contracts
|- chatbot/      # Chatbot UI, copy, types, and API adapter
|- components/   # Shared and landing-page components
|- config/       # Build configuration
|- customHooks/  # Session, toast, and UI hooks
|- lib/          # Session storage and PDF helpers
|- pages/        # Public, access, and role dashboards
|- routes/       # Router and access guards
`- utils/        # Date, error, debounce, and throttle helpers
```

Pages use route-level code splitting. Future work should extract feature modules from the three large role dashboards.
