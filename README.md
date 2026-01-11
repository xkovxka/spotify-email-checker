<div align="center">

# Spotify Email Checker

<img src="https://cdn.brandfetch.io/id20mQyGeY/theme/dark/symbol.svg?c=1bxid64Mup7aczewSAYMX&t=1737597212873" width="120" />
<br>
<br>

<b>
A simple tool for checking Spotify email status.
</b>

</div>

---

## Features

* Fast and lightweight
* Uses only Python standard library
* Integrates with Spotify’s public validation API

---

## Installation

```bash
git clone https://github.com/cobical/spotify-email-checker.git
cd spotify-email-checker
```

---

## Usage

```bash
python spotify_simple_check.py email@example.com
```

or

```bash
python spotify_simple_check.py
```

(you’ll be prompted to enter an email)

---

## Output

* ✓ Email is **not registered**
* ✗ Email is **already registered**
* ✗ An error occurred

---

## How It Works

The script sends a request to Spotify’s official validation endpoint:

```
https://spclient.wg.spotify.com/signup/public/v1/account?validate=1&email={email}
```

---

## Notes

* May be affected by **rate limiting**
* Depends on **Spotify API availability**
* No data is stored or logged

---

## **For educational purposes only**
If you find this useful, consider giving the repository a star
