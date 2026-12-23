# Contributing to TrafficBot Pro

Thanks for helping improve this GitHub Action. Keep changes focused, and do not commit webhook URLs, tokens, or other secrets.

## Local testing

1. Clone the repository and create a virtual environment.
2. Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

3. Run the script without a webhook to print the Teams message locally:

```bash
CITY="Pune" python trafficbot_pro.py
```

4. To post to Microsoft Teams, set `TEAMS_WEBHOOK_URL` in your shell only. Never put the real URL in workflow files, issues, or pull requests.

```bash
CITY="Pune" TEAMS_WEBHOOK_URL="$TEAMS_WEBHOOK_URL" python trafficbot_pro.py
```

5. If you change inputs or runtime behavior, also exercise the composite Action from a workflow in a test repository:

```yml
- uses: ./
  with:
    city: "Pune"
    teams_webhook_url: ${{ secrets.TEAMS_WEBHOOK_URL }}
```

`action.yml` is the source of truth for input names. Keep `README.md` examples aligned with it.

## Workflow conventions

- This repository ships a composite Action (`action.yml`) plus `trafficbot_pro.py`.
- Consumer workflows belong in the calling repository, typically as `.github/workflows/trafficbot.yml`.
- Pin third-party Actions to a released version, and pin TrafficBot Pro to a published tag once one matches the inputs you use.
- Store the Teams webhook as a GitHub Actions secret such as `TEAMS_WEBHOOK_URL`.
- Use `workflow_dispatch` when you need a manual test run in addition to `schedule`.

## Pull request expectations

- Open pull requests against `main`.
- Describe the problem, the change, and how you tested it.
- Update `README.md` when inputs, outputs, setup steps, or version pins change.
- Keep pull requests small. Avoid unrelated refactors.
- Do not change Action behavior unless you are fixing a clear bug or the pull request is explicitly for that behavior.
- Confirm local script output still looks right for at least one city.

## Reporting bugs

Use the bug report issue template. Include the Action ref, workflow snippet with secrets removed, city, runner OS, and relevant Actions logs.
