# Password Strength Evaluation Report

## Overview
A set of 9 passwords was evaluated using the **NordPass Secure Password Checker** to determine how character variety and length affect password strength.

## Test Results

| Password | Category | Length | Strength | Notes |
|----------|----------|--------|----------|-------|
| `ASDFGHJKL` | Uppercase only | 9 | Weak | Lacks variety, short length |
| `asdfghjkl` | Lowercase only | 9 | Weak | Same weakness as uppercase-only |
| `!@#$%^&*+=-_` | Symbols only | 12 | Weak | Despite length, no variety |
| `1596324780` | Numbers only | 10 | Weak | Numeric-only sequences are predictable |
| `AsDfGhJkL` | Uppercase + Lowercase | 9 | Weak | Short, no numbers or symbols |
| `a1s5d9f6g3h2j4k7l8` | Lowercase + Numbers | 18 | Moderate | Good length but lacks symbols and uppercase |
| `A1S5D9F6G3H2J4K7L8` | Uppercase + Numbers | 18 | Moderate | Similar to lowercase+numbers, lacks symbols |
| `A1s5D9f6G3h2J4k7L8` | Uppercase + Lowercase + Numbers | 18 | Strong | Good mix and length |
| `!A1@s5#D9$f6%G3^h2&` | Uppercase + Lowercase + Numbers + Symbols | 19 | Strong | Excellent length, variety, and complexity |

## Observations
- Complexity improves security rating, but **length alone isn’t enough**.
- The strongest passwords combined **length, variety, and randomness**.
- Passwords with one or two character types are vulnerable to modern cracking tools.

## Recommendations
- Use **long, complex** passwords that combine multiple character types.
- Prefer **passphrases** or randomly generated strings for maximum security.
- Store passwords in a **password manager** to avoid reuse.
- Use **MFA** for critical accounts to add another layer of protection.

## Attack Risk Summary
- **Weak**: Easily guessed by dictionary or brute force within minutes to hours.
- **Moderate**: Requires longer brute force attacks but is still feasible with enough resources.
- **Strong**: Impossible to crack with current technology when combined with good account security.
