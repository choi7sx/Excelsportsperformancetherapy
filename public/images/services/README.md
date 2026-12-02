# Service page photos

Practice photos taken by Dr. Ethan Coghill at the Old Hickory practice and supplied December 2, 2026. Image paths and alt text are configured in `src/data/service-guides.ts`.

- Hero photos (`chiropractic.webp`, `injury-rehab.webp`, `personal-training.webp`) are cropped to 960 × 1100. After replacing one, run `npm run optimize:images` to regenerate its 480- and 720-pixel-wide variants.
- Photo rows (`chiropractic-*.webp` in “What your care can include” and `training-*.webp` in “What sessions look like”) are 720 × 960. On phones, a row of three stacks as landscape crops; adjust each crop with that photo's `position` value in `service-guides.ts`.

Patients appear in these photos. Alt text describes them generically, without names.
