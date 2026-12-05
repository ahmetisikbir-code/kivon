# Changelog

## 4.7.0
- Added Turkish and English privacy/KVKK, cookie policy and FAQ pages.
- Added a cookie preference notice; no analytics or advertising trackers are enabled by this update.
- Added contact-form privacy notice acknowledgement and server-side validation; accepted notice version and timestamp are recorded with each new request.
- Added footer links to legal pages and cookie preferences.
- Added the new static routes to the sitemap.

# KIVON CMS 4.3.0

- Added administrator/editor restoration of previous content revisions with an automatic safety snapshot of the current version.
- Added server-rendered SEO title, description, canonical and Open Graph metadata for CMS-managed static pages and services.
- Corrected English CMS service URLs in the dynamic sitemap.
- Tightened Author ownership boundaries and limited Translator views to English content.
- Removed user password hashes and revision snapshots from the general content API response; restricted revision history to Administrator/Editor.

## KIVON CMS 4.2.0

- Added Turkish/English blog index and language-aware article URLs.
- Added translation-group mapping and admin translation overview.
- Added media deletion from the admin media library.
- Added role editing in user management.
- Enforced draft-only publishing for the Author role.
- Invalidated sessions for disabled users and refreshed session roles from stored user records.
- Added a 30-second scheduled-publication check loop.
- Corrected localized service/blog sitemap routes.
- Extended translation updates to SEO fields, slug/path, excerpt and translation group ID.

## 4.4.0
- Updated production domain references to https://kivontr.com.
- Added KIVON contact email, phone, WhatsApp, and Instagram links to Turkish and English contact pages and the site footer.
- Updated sitemap, robots.txt, and Astro canonical site configuration for the selected domain.


## 4.5.0 — Backend hardening & contact notifications
- Added optional Resend email notifications for contact form submissions; submissions remain stored in the CMS if email is not configured or provider delivery fails.
- Added a health endpoint that reports service version and whether email configuration is present without exposing secrets.
- Added contact-form honeypot and stricter same-origin / fetch-site validation.
- Added additional API security headers and production startup checks for HTTPS site URL, secure cookies and admin credentials.
- Added graceful shutdown handling.
- Updated setup and production documentation.
- PostgreSQL migration, MFA and encrypted off-site backups remain future production tasks; JSON storage is still used.

## 4.6.0 — PostgreSQL storage option
- Added PostgreSQL storage using `DATABASE_URL` and a JSONB state row.
- First startup creates the table and imports the existing `data/content.json` when the database is empty.
- Health endpoint reports active storage driver.
- Added optimistic revision checks to prevent silent overwrites on concurrent updates.
- JSON file storage remains the default when `DATABASE_URL` is not set.
