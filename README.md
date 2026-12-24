# 🚦 TrafficBot Pro

**Automated city traffic alerts delivered to Microsoft Teams using GitHub Actions.**

TrafficBot Pro fetches real-time traffic news from trusted sources, filters and summarizes it, adds severity indicators, includes a live Google Maps link for your city, and posts everything directly to your Microsoft Teams channel — fully automated on schedule.

Perfect for teams, offices, commuters, and IT operations groups who rely on regular traffic visibility.

---

## ✨ Features

* 🌍 **Multi-city support** (choose ANY city)
* 🤖 **AI-style quick summaries** based on keyword rules
* 🔴🟡🟢 **Severity markers** for each news headline
* 🗺️ **Google Maps live traffic** (auto-centered to chosen city)
* 🔁 **Rotating fun facts** to keep updates fresh
* ⏱️ **Fully automated** using GitHub Actions schedule
* 💸 **Zero server cost** (runs completely on GitHub Actions)
* 🔌 **Easy plug-and-play setup** with only 1 secret required
* 📩 **Microsoft Teams webhook support**

---

## 🚀 Example Workflow

Create `.github/workflows/trafficbot.yml`:

```yml
name: TrafficBot Pro

on:
  schedule:
    - cron: "0 3 * * *"   # 8:30 AM IST
  workflow_dispatch:

jobs:
  traffic:
    runs-on: ubuntu-latest
    steps:
      - name: Run TrafficBot Pro
        uses: Ramesh0708/trafficbot-pro@main
        with:
          city: "Pune"   # Change to any city (e.g., Mumbai, Bangalore, New York)
          teams_webhook_url: ${{ secrets.TEAMS_WEBHOOK_URL }}
```

After the next release, pin to that published tag. See [Releases](#releases).

---

## 🔧 Inputs

| Input Name | Required | Default | Description |
| ---------- | -------- | ------- | ----------- |
| `city` | No | `Pune` | City name for traffic updates (e.g., Pune, Mumbai, Delhi, London) |
| `teams_webhook_url` | Yes | — | Microsoft Teams Incoming Webhook URL |
| `enable_creator_spotlight` | No | `no` | Promote the configured YouTube channel (`yes`/`no`) |
| `youtube_link` | No | `https://youtube.com/@rawbyshivam` | YouTube channel URL used when creator spotlight is enabled |

---

## 💬 Output Example (Microsoft Teams)

```
🚦 TrafficBot Pro • 28 Nov 2025 • 10:42 AM
🌇 Evening traffic update — plan ahead!

• 🔴 Navale Bridge accident… (link)
• 🟢 Pune announces new one-way routes… (link)
• 🟡 Metro construction causing slowdowns… (link)

🔍 Summary: Roadworks causing slowdowns in multiple areas.

🗺️ Live Map: Baner Traffic Map  
🎉 Fun Fact: Hinjewadi Phase 3 sees surge every Monday morning.
```

---

## 🧩 How It Works

1. Collects traffic news via RSS from top publishers
2. Filters out old or duplicate articles
3. Adds severity markers
4. Generates a one-line smart summary
5. Appends a city-specific Google Maps traffic link
6. Sends everything to Microsoft Teams using your webhook
7. Prints the composed message in the Actions log

---

## 🖼️ Branding

TrafficBot Pro uses GitHub Marketplace built-in branding:

```yml
branding:
  icon: traffic-light
  color: red
```

---

## 🔐 Setup Required

1. Go to your repository
2. Open **Settings → Secrets → Actions**
3. Add new secret:

   * `TEAMS_WEBHOOK_URL` = *Your Teams incoming webhook*

That’s it! Your bot is fully automated.

---

## Releases

The latest published GitHub release is [`v1.0.0`](https://github.com/Ramesh0708/trafficbot-pro/releases/tag/v1.0.0). Current `main` contains the Action implementation and inputs documented above.

Until a new release is cut, pin workflows to `main` or a commit SHA from this repository. After the next release, pin to that tag.

---

## 📝 License

This project is licensed under the [MIT License](LICENSE).

---

## ⭐ Support the Project

If you find TrafficBot Pro useful:

* ⭐ Star the repository
* 🐙 Share it with your team
* 💬 Provide feedback to improve it
* 🔄 Contribute pull requests — see [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 🎥 Creator Spotlight (Optional)

Support Pune-based YouTube creator:
**[https://youtube.com/@rawbyshivam](https://youtube.com/@rawbyshivam)**

---
