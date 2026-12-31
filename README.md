# 2027-purge
A repository that purges micropedia main page.
name: Purge Main Page
on:
  schedule:
    - cron: "*/10 * * * *"
  workflow_dispatch:
jobs:
  purge:
    runs-on: ubuntu-latest
    steps:
      - run: |
          curl -s -X POST "https://micropedia.miraheze.org/w/api.php" \
            -A "Wiki2027Purge/1.0 (contact: eric.matei.galusca@icloud.com)" \
            -d "action=purge" \
            -d "titles=Main_Page" \
            -d "format=json"
