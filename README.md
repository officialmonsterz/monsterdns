# Monsterdns
High-performance domain fuzzing and reconnaissance framework for detecting phishing infrastructure, homograph attacks, expired domains, and impersonation campaigns.
t.me/officialmonsterz
# MonsterDNS

Advanced domain permutation and typo-squatting detection engine for phishing analysis, brand protection, expired domain intelligence, DNS reconnaissance, and threat hunting.

---

## Features

- Domain permutation generation
- Typosquatting detection
- Homoglyph attack detection
- Cyrillic impersonation detection
- DNS resolution
- WHOIS lookup
- GeoIP lookup
- HTTP/SMTP banner grabbing
- MX spying detection
- Screenshot capture
- Website similarity detection
- Fuzzy hashing (SSDEEP/TLSH)
- Perceptual hashing (pHash)
- Expired domain detection
- Drop-domain hunting
- Multi-threaded scanning
- Dictionary-based permutations
- TLD swapping
- DNS-over-HTTPS support
- JSON / CSV / CLI output formats

---

## Supported Fuzzing Algorithms

- addition
- bitsquatting
- cyrillic
- homoglyph
- hyphenation
- insertion
- omission
- plural
- repetition
- replacement
- subdomain
- transposition
- vowel-swap
- dictionary
- bitflip_extended
- leetspeak
- tld_expiry
- tld-swap

---

## Installation

### Clone Repository

```bash
git clone https://github.com/officialmonsterz/dealdns.git
cd dealdns

Install Dependencies
Basic
pip install dnspython pillow selenium geoip2 ssdeep py-tlsh idna
Optional Dependencies
Chrome Driver

Install:

Google Chrome
ChromeDriver

Required for:

screenshots
pHash
rendering
Usage
Basic Scan
python3 dealdns.py google.com
JSON Output
python3 dealdns.py google.com -f json
CSV Output
python3 dealdns.py google.com -f csv
Show Only Registered Domains
python3 dealdns.py google.com --registered
Show Only Available Domains
python3 dealdns.py google.com --unregistered
GeoIP Detection
python3 dealdns.py google.com --geoip
WHOIS Lookup
python3 dealdns.py google.com --whois
HTTP/SMTP Banner Detection
python3 dealdns.py google.com --banners
MX Interception Detection
python3 dealdns.py google.com --mxcheck
Expired Domain Detection
python3 dealdns.py google.com --expired
Website Similarity Detection
python3 dealdns.py google.com --lsh ssdeep
Screenshot Capture
python3 dealdns.py google.com --phash --screenshots shots/
Custom Thread Count
python3 dealdns.py google.com --threads 100
Output Formats
cli
csv
json
list
Example
python3 dealdns.py paypal.com --geoip --whois --banners
Use Cases
Brand protection
Threat intelligence
Phishing infrastructure detection
Corporate security monitoring
Red team reconnaissance
Threat hunting
DNS intelligence gathering
Security research
Disclaimer

This tool is intended for:

defensive security
research
authorized testing
educational purposes

Users are responsible for complying with applicable laws and regulations.

License

Apache License 2.0

Author

GitHub:
https://github.com/officialmonsterz
t.me/officialmonsterz


