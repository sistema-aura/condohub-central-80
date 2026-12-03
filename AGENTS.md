<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Assembleias Telegram avisos
- Keep only one pg_cron job (`telegram-avisos-diario`, scheduled at `30 9,10 * * *` and gated in SQL to Lisbon hour 10) calling `/api/public/telegram/avisos` with `x-avisos-token` checked via `public.check_avisos_token(text)` so all daily alerts (assemblies, agenda, inspections, declarations, contracts) run once a day at 10:30 Lisbon without minute-by-minute reminder polling.
- The bot chat is stored in `public.telegram_config`; users link it from the Assembleias page (bot @CDinamico_avisosbot). Switch the cron URL to the published stable URL when the app goes live.

## Declaration documents
- Generate declarations in the browser by filling text runs in the supplied `public/modelo-declaracao.docx`, rather than reconstructing its layout; this preserves the original logo, header, table, footer and Word formatting.
- Store monthly charge fields on each declaration and calculate the debt-free date as the last calendar day of the current month in Lisbon; this keeps a generated declaration tied to its own values and local calendar.
- Persist recognition tracking separately from completion and hide it without clearing it when recognition is disabled; this preserves each declaration's processing history and monthly accounting.

## Assembly minutes
- Keep assembly status derivation in the shared assembly helper and editing in its dedicated right-side sheet; calendar and form must agree on completion.
- Gate minutes controls on the invitation-sent form state without clearing hidden values; hiding a section must never erase historical minutes.
- Store delivery records per fraction on each assembly and reusable fraction identifiers on the building; prior minutes retain their own delivery history.
- Store optional minutes PDFs in the existing private document bucket and open them through signed URLs; never expose permanent public document links.

## Access control
- Gate team tables (`checks`, `vistorias`, `despesas_admin`, `propostas`, `tarefas`) in RLS via `public.has_role(auth.uid(), 'admin' | 'staff')` backed by `public.user_roles`, and assign `staff` on admin user creation; never rely on bare `USING (true)` for `authenticated`.
