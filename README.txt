NANDISHA Tarlagatti - animated GitHub profile
=============================================

This repository contains the public profile README for Nandisha-code. It is a
data-driven, terminal-inspired profile with self-hosted animated SVG artwork.

FILES
-----
README.md                              Finished GitHub profile overview
profile-README-template.md             Publishing and refresh notes
data/contributions.json                Contribution data and profile source data
wordmark.svg                           Animated NANDISHA 3D ASCII wordmark
contrib-heatmap.svg                    Animated contribution calendar
scripts/generate_streak_svg.py         Generates the contribution calendar
scripts/fetch_contributions.py         Scrapes public GitHub contribution data
.github/workflows/update-profile-art.yml  Daily refresh workflow

PROFILE DATA
------------
The current profile data describes Nandisha Tarlagatti, a Software Developer
based in Bengaluru, India, specializing in full-stack development and AI/ML.
The tracked contribution range contains 161 contributions, including 99 in the
last year, across 49 active days.

LOCAL REFRESH
-------------
PowerShell:

  $env:GH_PROFILE_USER = "Nandisha-code"
  $env:PROFILE_FULL_NAME = "Nandisha Tarlagatti"
  $env:WORDMARK_TEXT = "NANDISHA"
  python scripts/make_wordmark_svg.py --mode rock --out wordmark.svg
  python scripts/generate_streak_svg.py Nandisha-code contrib-heatmap.svg

The contribution generator falls back to data/contributions.json if network
access is unavailable. The workflow fetches fresh public data once per day and
commits changed JSON/SVG files back to the repository.

PORTRAIT (OPTIONAL)
-------------------
If a source photo is added later, install requirements-local.txt, run
prep_photo.py, and then make_ascii_svg.py. The current profile intentionally
uses the wordmark and contribution animation as its visual identity because no
source portrait is included in the repository.
