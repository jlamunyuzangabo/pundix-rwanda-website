# Pundix Rwanda Limited — local website

A plain-local, single-page corporate website for Pundix Rwanda Limited.

## Preview locally (no publishing or domain required)

```bash
cd /home/ubuntu/pundix-rwanda-site
python3 -m http.server 4173 --bind 0.0.0.0
```

Open `http://localhost:4173` in a browser. This is the recommended preview path because it needs no package installation.

An optional Vite workflow is also included:

```bash
pnpm install --ignore-scripts
pnpm exec vite --host 0.0.0.0
```

No publishing, domain purchase, backend, or external account is required.

## Brand notes

- Supplied Pundix logo is preserved at `assets/pundix-logo.png` and used directly in the page.
- Palette: Pundix Gold `#E5A91A`, Structural Black `#111111`, Warm White `#F7F5F0`, Cool Gray `#6F7478`.
- Typography: Barlow Condensed for display type and Manrope for body/interface copy.
- Temporary image references are stored locally in `assets/` and are intentionally labeled as illustrative placeholders to be replaced with Pundix-owned photography before launch.
- Contact details are editable placeholders and are not fabricated.
