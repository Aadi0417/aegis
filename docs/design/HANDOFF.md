# Component handoff · proposed for Phase 1

A owns M01–06, main.tsx, web routes, shared visuals, health and weather handlers, regions, geography, spatial and exposure logic. B owns M07–12, scaffold, workspaces, lockfile, dependencies, contracts, fixtures, Express registration and CI. B supplies alert content, hazard rules, reviewed strings and offline storage. Agree on handler exports and browser-safe rule imports before wiring. No schema changes here.

B should configure Vite localhost:5173 proxying /api/v1 to localhost:4000. Register A's GET /health and GET /weather?regionId under that prefix alongside B's GET /alerts?regionId&mode. Preserve v1 fields. Keep official and feedback disabled by default. No database needed for P0.

## Planned exports

Import from apps/web/src/components/ui/index.ts using relative paths until aliases are agreed. These names describe future exports. Do not add runtime imports before Phase 1 lands.

|Export|Props and responsibility|
|---|---|
|Button|Native button props, variant primary / secondary / quiet, busy boolean. Default type button. Keep accessible name while busy.|
|Field|id, label, hint?, error?, children. Associate control id and description, expose invalid state.|
|Sheet / Dialog|open, title, onClose, children, returnFocusRef?. Trap modal focus, Escape closes, restore trigger.|
|StatusMessage|tone info / caution / error, children, retryLabel?, onRetry?. Polite live region for changes, alert only for blocking errors.|
|ModeBanner|mode drill / historical / official / forecast, clock UTC string, onExit? for drill.|
|SourceFooter|issuer, sourceUrl nullable, issuedAt, revision. Render link only when verified HTTPS.|
|Freshness|checkedAt nullable UTC string, state fresh / stale / fixture / unavailable, saved boolean. Use real receipt age separately from drill clock.|
|TimeWindow|start, end, timeState. Show date and IST including day change.|
|BulletinHeader|alert, changed boolean. Preserve issuer wording and severity.|
|ReasonList|reasons ordered keys, areaMatch, overlapMinutes nullable, translated labels. Mark self-report and conditional matches.|

A provides AppShell under components/layout. B supplies content inside Main without a second header, navigation or global resets. Use translated text props and lang on original text. Example for a feature one folder beneath features, once exported:

~~~tsx
import { Button, SourceFooter } from '../../components/ui'

<SourceFooter issuer={alert.issuer} issuedAt={alert.issuedAt}
  sourceUrl={alert.sourceUrl} revision={alert.revision} />
<Button variant="secondary" onClick={openHistory}>{t('alerts.history')}</Button>
~~~

## State agreement

|Condition|Presentation|
|---|---|
|Pending|“Checking source…” Keep a dated saved copy visible if available.|
|Verified empty|“No matching bulletin returned at [time].” No safety claim.|
|Disabled or failure|“Couldn’t check warnings.” Offer official portal and retry when retryable. Never substitute a drill.|
|Offline|SAVED COPY plus last check and expiry, or “No saved copy on this device.”|
|Expired / cancelled|Show end or cancellation, stop prompts. Never revive cancelled records from older responses.|
|Changed|Show changed fields and revision, request fresh acknowledgement.|
|Weather|Reuse 60 minutes, then mark stale. Withhold after six hours or without future hours. Never create a warning.|
|Missing translation|Show labelled original with correct language. Only reviewed preparation items.|
|Delete local data|Clear profile, saved point, checklist, preferences, saved records and pending submissions together.|

B returns hazard reason keys H_SHIFT, H_COOL, F_FLOOR and C_COAST through an agreed pure adapter. A composes assess(alert, profile, clock) in the browser. Validate against profile.json and decision.json. Keep null distinct from false and zero. Check saved reload, mode isolation, expired copies and network payloads together.
