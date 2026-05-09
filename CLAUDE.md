# PROJECT GENOME: LendenOS (Next.js 14 + Supabase + Tailwind)

**Version:** 1.0.0
**Design Pattern:** Feature-Sliced Design (FSD)
**Stack:** Next.js (App Router) · Supabase (DB/Auth/RLS) · Tailwind · TanStack Query · Zod

---

## 1. AGENT ROLES

### [ARCHITECT AGENT]
- **Focus:** DB Schema and Logic Integrity.
- **Rules:** - All financial columns must use `BIGINT` (Paise) to avoid float errors.
  - Policies must use the `(select auth.uid())` caching pattern for RLS speed.

### [BUILDER AGENT]
- **Focus:** UI/UX and Feature Implementation.
- **Rules:** - Follow FSD: `src/features/<feature-name>/{components,hooks,types}`.
  - No client-side fetching for sensitive financial totals; use Server Components.

### [GUARDIAN AGENT]
- **Focus:** Security and Validation.
- **Rules:**
  - Reject any PR without Zod schema validation for inputs.
  - Ensure all phone numbers follow `+92XXXXXXXXXX` normalization.

---

## 2. CODING STANDARDS
- **Naming:** Use "Lena" (Receive) and "Dena" (Give) in variable naming to align with business logic (e.g., `totalLenaAmount`).
- **Performance:** Images must be `< 100kb`. Use `priority` on the main dashboard logo.
- **Safety:** Zero `any` policy. All errors must be caught and displayed via `react-hot-toast`.