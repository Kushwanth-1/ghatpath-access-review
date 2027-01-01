# Task 2: Quarterly User Access Review

Review date: 30 November 2026

## Accounts to switch off

| Person | System | Problem | What to do |
|---|---|---|---|
| Aarti Deshpande (GCL-0181) | directory | Left the company on 2026-11-14, account still on. Used after that: 21 Nov 2026 22:11:07 IST | Escalate to the security lead today. Disable all accounts, keep all logs, do not contact the person |
| Aarti Deshpande (GCL-0181) | vpn | Left the company on 2026-11-14, account still on. Used after that: 15 Nov 2026 00:35:33; 21 Nov 2026 22:10:12 IST | Escalate to the security lead today. Disable all accounts, keep all logs, do not contact the person |
| Ashwini Ghorpade (GCL-0138) | booking_console | Left the company on 2026-10-31, account still on. Used after that: 02 Nov 2026 10:12:00 IST | Escalate to the security lead today. Disable all accounts, keep all logs, do not contact the person |
| Harshad Shaikh (GCL-0182) | directory | Left the company on 2026-10-16, account still on | Disable within 1 working day |
| Harshad Shaikh (GCL-0182) | finance | Left the company on 2026-10-16, account still on | Disable within 1 working day |
| Harshad Shaikh (GCL-0182) | vpn | Left the company on 2026-10-16, account still on | Disable within 1 working day |
| Kailas Sawant (CTR-12) | vpn | Contract ended on 2026-11-15, account still on | Disable within 1 working day and tell the sponsor |
| Madhuri Gavade (GCL-0037) | vpn | Left the company on 2026-09-30, account still on | Disable within 1 working day |
| Nikhil Ghorpade (GCL-0028) | booking_console | Left the company on 2026-08-14, account still on | Disable within 1 working day |
| Pallavi Hiremath (GCL-0049) | booking_console | Left the company on 2026-10-30, account still on | Disable within 1 working day |
| Seema Pujari (CTR-04) | directory | Contract ended on 2026-10-31, account still on | Disable within 1 working day and tell the sponsor |
| Seema Pujari (CTR-04) | booking_console | Contract ended on 2026-10-31, account still on | Disable within 1 working day and tell the sponsor |

## Message to the IT team

Hi team,

I have finished the quarterly access review for 30 November 2026.
12 accounts that should be off are still on.

The most urgent case is Aarti Deshpande. Their last day was 14 November,
but their VPN account was used on 15 November at 00:35 and on
21 November at 22:10 IST. Their directory account was also used on
21 November at 22:11 IST. The two VPN sessions show 389.6 MB and
612.9 MB of data out, compared with about 2.3 MB in each earlier
session. They also came from a different IP address, 192.0.2.201.

This matters because company or customer data may have left through an
account that should have been closed. We do not know who used it, so it
needs to be investigated today.

Ashwini Ghorpade  also needs action today. Their last day was 31 October, but
their Booking Console account was used on 2 November at 10:12 IST.

Please tell the security lead today, disable all accounts for both
people and keep all the logs. Please do not contact them.

The other accounts can be disabled within one working day. For
contractors, please also tell their sponsor.

Thank you for your help. I'm happy to go through any of it with you.

Kalla Kushwanth

## Also noticed

These accounts are switched on, but I could not match them to any person. They need an owner, or should be disabled within 1 working day:

- directory: test.booking
- booking_console: training01@ghatpath.example
- finance: GCL0999
- vpn: r.kulkarni
