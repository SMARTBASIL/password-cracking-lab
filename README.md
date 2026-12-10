# Password Cracking Lab — Week 3 Project (Networkwalks Cybersecurity & Ethical Hacking)

This repo documents my completion of the Week 3 password-cracking lab tasks from
[Networkwalks Academy](https://www.networkwalks.com), where the goal was to recover the
password of a locked PDF file (`My Locked PDF1.pdf`) using two different methods.

> ⚠️ **Educational purposes only.** This lab uses a deliberately weak, instructor-provided
> password (`password1`) on a file created specifically for training. Password cracking
> techniques should only ever be used on systems/files you own or are explicitly authorized
> to test.

## Lab Modules

| Module | Tool(s) Used | Approach |
|---|---|---|
| [Module 1](./module1-john-the-ripper) | John the Ripper (JTR) + Johnny GUI | Local desktop tool, dictionary/brute-force attack |
| [Module 2](./module2-networkwalks-tools) | Networkwalks Hash Calculator + Password Cracker (web tools) | Browser-based, no install required |

## Result

Both methods independently recovered the same password:

```
password1
```

Opening the PDF with this password reveals the lab's completion flag:

```
nw{networkwalks_flag1_jtr_270521_1}
```

![Flag captured](./screenshots/flag-captured.png)

## Key Takeaway

A short, dictionary-based password like `password1` can be cracked in seconds regardless
of whether the attacker uses a professional offline tool (John the Ripper) or a free
browser-based tool — reinforcing why strong, unique, non-dictionary passwords matter.

## Background Reading

- [John the Ripper — official site](https://www.openwall.com/john/)
- [Johnny GUI for JTR](https://openwall.info/wiki/john/johnny)
- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)
