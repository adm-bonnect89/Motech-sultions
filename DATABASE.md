# Concept datamodel (geen migratie uitgevoerd)
PostgreSQL met versioned migrations, UUID PK, timestamps in UTC, constraints, indexen en foreign keys. Public content gescheiden van drafts/operational records. Locale nl/en/ar met unieke entity+locale. RLS standaard deny; public alleen select op expliciet gepubliceerde projecties, nooit drafts of private velden.
- profiles, roles, user_roles, invitations: server-managed rollen, geen user-editable auth claims; owner/admin/editor/viewer.
- pages, page_translations, content_revisions: slug, status, locale, editor, revision, publish timestamp; herstel via nieuwe revisie.
- experiences, education, certifications, skills en vertalingen: volgorde, data, status, bron/owner approval (interne metadata privé).
- services, projects, articles en vertalingen: status, slug, body, SEO, categorie, approved media; projecten customer/own, realized/in_development.
- media_assets: storage key, MIME, size, alt per locale, visibility, owner approval; buckets private-originals, private-cv en approved-public-media.
- site_settings, locale_settings, theme_settings: begrensde configuratie; public projection alleen veilige velden.
- contact_requests, cv_requests, cv_access_tokens: minimale persoonsgegevens, status, handled_at, expires_at, hashed token, revoked_at; owner/expliciet geautoriseerde admin only. Public submit uitsluitend server route met abuse check.
- audit_events, security_events, daily_metrics, health_checks, backup_runs, deployment_runs: redacted, beperkt toegankelijk, werkelijk gemeten; retention en timestamps.
Rollenmatrix: owner alle rechten, administrator technische/operationele rechten zonder owner-overdracht, editor content drafts/media en afgesproken publish-rechten (default geen publish tot toegekend), viewer uitsluitend toegestane read-only contentbeheer, geen aanvragen/secrets. MFA voor alle beheerrollen. Test ieder CRUD pad per rol, directe API en storage. Voeg SQL pas toe na actuele Supabase-documentatie, lokale test en review; geen productiemigraties zonder toestemming.
