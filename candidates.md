# Kandidat commit message (maks 200 karakter, satu kalimat, suara git commit)

1. hotfix: Friday-me deployed at 5pm and went home; Monday-me is on call and the database is gone
2. fix: revert Friday's 'small change, no tests needed' — it took prod down before Monday standup
3. hotfix: someone merged the PR labelled DO NOT MERGE at 4:59pm Friday; prod noticed at 9am Monday
4. fix: the 'temporary' Friday hotfix that was never temporary took prod down the moment Monday traffic arrived
5. revert: Friday's 5pm deploy renamed prod to prod_backup_final_v2 and Monday believed it
6. hotfix: prod broke because the only person who knew the deploy password was on a flight until Tuesday
7. fix: Monday's outage was Friday's 'quick' deploy, which nobody reviewed because everyone had already left
8. hotfix: the weekend cron job that only runs Sundays ran Monday too and ate the queue

Pilihan utama: #3 — ironi tajam (label DO NOT MERGE tetap di-merge), timestamp spesifik, plausibel, sampai ke lelucon dengan cepat. Hindari klise "it worked on my machine" (kriteria 5: bukan retelling excuse tertua).
