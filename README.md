# OverTheWire Bandit Solutions

Command-by-command walkthroughs and notes for the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame, covering **Levels 0 through 32**.

> **Note:** No level passwords are included in this repository. Each file contains only the SSH connection command, problem context, and the sequence of commands used to solve the level.

## Connecting to Bandit

Connect to any level using SSH on port `2220` (replacing `<level>` with the level number):

```bash
ssh -p 2220 bandit<level>@bandit.labs.overthewire.org
```

For Level 0, the initial password is `bandit0`.

## Repository Structure

Each file is named `level(X-Y).txt`, representing the walkthrough to get from **Level X** to **Level Y**.

<details>
<summary>All 32 level walkthroughs (Level 0 → Level 32)</summary>

| Transition | File |
| :--- | :--- |
| Level 0 → 1 | [level(0-1).txt](level(0-1).txt) |
| Level 1 → 2 | [level(1-2).txt](level(1-2).txt) |
| Level 2 → 3 | [level(2-3).txt](level(2-3).txt) |
| Level 3 → 4 | [level(3-4).txt](level(3-4).txt) |
| Level 4 → 5 | [level(4-5).txt](level(4-5).txt) |
| Level 5 → 6 | [level(5-6).txt](level(5-6).txt) |
| Level 6 → 7 | [level(6-7).txt](level(6-7).txt) |
| Level 7 → 8 | [level(7-8).txt](level(7-8).txt) |
| Level 8 → 9 | [level(8-9).txt](level(8-9).txt) |
| Level 9 → 10 | [level(9-10).txt](level(9-10).txt) |
| Level 10 → 11 | [level(10-11).txt](level(10-11).txt) |
| Level 11 → 12 | [level(11-12).txt](level(11-12).txt) |
| Level 12 → 13 | [level(12-13).txt](level(12-13).txt) |
| Level 13 → 14 | [level(13-14).txt](level(13-14).txt) |
| Level 14 → 15 | [level(14-15).txt](level(14-15).txt) |
| Level 15 → 16 | [level(15-16).txt](level(15-16).txt) |
| Level 16 → 17 | [level(16-17).txt](level(16-17).txt) |
| Level 17 → 18 | [level(17-18).txt](level(17-18).txt) |
| Level 18 → 19 | [level(18-19).txt](level(18-19).txt) |
| Level 19 → 20 | [level(19-20).txt](level(19-20).txt) |
| Level 20 → 21 | [level(20-21).txt](level(20-21).txt) |
| Level 21 → 22 | [level(21-22).txt](level(21-22).txt) |
| Level 22 → 23 | [level(22-23).txt](level(22-23).txt) |
| Level 23 → 24 | [level(23-24).txt](level(23-24).txt) |
| Level 24 → 25 | [level(24-25).txt](level(24-25).txt) |
| Level 25 → 26 | [level(25-26).txt](level(25-26).txt) |
| Level 26 → 27 | [level(26-27).txt](level(26-27).txt) |
| Level 27 → 28 | [level(27-28).txt](level(27-28).txt) |
| Level 28 → 29 | [level(28-29).txt](level(28-29).txt) |
| Level 29 → 30 | [level(29-30).txt](level(29-30).txt) |
| Level 30 → 31 | [level(30-31).txt](level(30-31).txt) |
| Level 31 → 32 | [level(31-32).txt](level(31-32).txt) |

</details>

## Topics Covered

- File navigation, hidden files, special characters in filenames, and permissions
- Searching and filtering (`find`, `grep`, `sort`, `uniq`, `strings`)
- Encoding, compression, and archives (`base64`, `tr` / ROT13, `xxd`, `gzip`, `bzip2`, `tar`)
- Networking and SSL/TLS (`nc`, `telnet`, `openssl s_client`, `nmap`)
- Privilege escalation, SUID binaries, and cron jobs
- Git workflows (cloning, branches, tags, commits, and pushing)
