# Task-2-Analyze-a-Phishing-Email-Sample.
| Aspect                 | Finding                                    | Verdict                          |
| ---------------------- | ------------------------------------------ | -------------------------------- |
| **Domain**             | `email-records.com`                        | Non-Microsoft domain             |
| **Registrar**          | GoDaddy.com                                | Should be MarkMonitor (mismatch) |
| **Registrant**         | Domains By Proxy, LLC (hidden)             | Suspicious                       |
| **IP Location**        | Atlanta, Georgia – Qx.net (shared hosting) | Not Microsoft                    |
| **Name Servers**       | Intelliwire.net/.com                       | Not Microsoft                    |
| **DNSSEC**             | Unsigned                                   | Less secure                      |
| **Website Presence**   | None                                       | Suspicious (phishing infra)      |
| **Overall Assessment** | Domain impersonating Microsoft             | 🚨 **High-risk phishing source** |
